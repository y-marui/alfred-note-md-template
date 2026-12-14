---
description: "CI でドキュメントや設定だけの変更に高コストな job（lint・test・build）を走らせないための経路フィルタの設計。ワークフロー単位の paths-ignore を使わない理由、dorny/paths-filter と job の if を使った書き方、dev-charter 配布ファイルの扱いを示す。CI_POLICY.md の分割ファイルで、CI の paths-filter や高額ランナーの課金を抑えたいときに読む"
---

# Cost Optimization (Path Filtering)

> CI Policy（[CI_POLICY.md](CI_POLICY.md)）の「Cost Optimization (Path Filtering)」節を分離したファイル。

`docs/**` や `*.md` のみの変更（例：`git subtree pull` による dev-charter 更新、README
の修正）では、`lint`/`test`/`build` のような高コストな job（特に `macos-latest`
等の高額ランナー）を実行する必要がない。

**ワークフロー単位の `paths-ignore` は使わない。** ワークフロー自体がトリガーされないと
必須ステータスチェックが一切報告されず、PR が `Expected — Waiting for status to be
reported` のまま永久にブロックされる（`gate` の `name`（ワークフロー自身の `name`）が
Ruleset の必須チェックである場合）。

代わりに [dorny/paths-filter](https://github.com/dorny/paths-filter) で変更内容を判定し、
**job-level の `if:`** で `lint`/`test`/`build` をスキップする。`security`
（pre-commit）は ubuntu-latest で安価な上、pre-commit 自身の `files:`/`types:` で
変更ファイルに応じて各フックが自動的にスキップされるため、job 単位でのフィルタは不要。

```yaml
on:
  push:
    branches: [main]
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]

jobs:
  changes:
    name: Detect changes
    if: github.event_name != 'pull_request' || github.event.pull_request.draft == false
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: read
    outputs:
      code: ${{ steps.filter.outputs.code }}
    steps:
      - uses: actions/checkout@v7
      - uses: dorny/paths-filter@v4
        id: filter
        with:
          predicate-quantifier: 'some-with-excludes'
          filters: |
            code:
              - '**'
              - '!**/*.md'
              - '!docs/**'
              - '!LICENSE'
              - '!.gitignore'
              - '!.github/FUNDING.yml'
              - '!.github/CODEOWNERS'
              - '!.github/ISSUE_TEMPLATE/**'
              - '!.github/*_TEMPLATE.md'
              - '!.github/pull_request_template.md'
              - '!.github/copilot-instructions.md'
              - '!.github/workflows/dev-charter-check.yml'
              - '!.github/workflows/auto-assign-self.yml'
              # dev-charter 配布ファイル（git subtree 更新 PR が持ち込む）
              - '!.pre-commit-config.yaml'
              - '!scripts/{check-ai-context-reference,check-charter-ci-template,check-charter-doc-links,check-charter-subtree-edit,check-conventional-commit,check-dotenv-gitignore,check-hook-scripts,check-language-pair-footer,check-language-pair-sync,check-license-exists,check-local-charter-version,check-markdown-heading-language,check-not-on-default-branch,check-powershell-lint,check-python-package-management,check-readme-placeholders,check-update-checklist,check-version-date,new-branch}.{sh,ps1}'
              - '!scripts/PSScriptAnalyzerSettings.psd1'

  security:
    name: Security scan (pre-commit)
    if: github.event_name != 'pull_request' || github.event.pull_request.draft == false
    runs-on: ubuntu-latest
    # パスでのフィルタなし。pre-commit 自身が変更ファイルに応じて自動スキップする
    # ...

  lint:
    name: Lint
    needs: changes
    if: needs.changes.outputs.code == 'true'
    # ...

  test:
    name: Test
    needs: changes
    if: needs.changes.outputs.code == 'true'
    # ...

  build:
    name: Build
    needs: [changes, security, lint, test]
    if: needs.changes.outputs.code == 'true'
    # ...

  gate:
    name: CI
    needs: [changes, security, lint, test, build]
    # draft でも実行する（スキップしない）: skipped の必須チェックは合格と同じに
    # 扱われるため、draft 時の skipped が最新の判定として残ると、実際のテスト前に
    # マージ可能に見えてしまう（CI_POLICY.md の Draft PRs 節参照）。draft では意図的に失敗させる
    if: always()
    runs-on: ubuntu-latest
    steps:
      - name: Fail on draft PRs
        if: github.event_name == 'pull_request' && github.event.pull_request.draft
        run: |
          echo "::error::draft PR: tests were not run. Mark the PR ready for review."
          exit 1
      - name: Verify required jobs succeeded
        run: |
          if [ "${{ needs.security.result }}" != "success" ]; then
            echo "::error::security did not succeed (got: ${{ needs.security.result }})"
            exit 1
          fi
          if [ "${{ needs.changes.outputs.code }}" != "true" ]; then
            echo "docs/config-only change; nothing further to verify"
            exit 0
          fi
          for result in "${{ needs.lint.result }}" "${{ needs.test.result }}" "${{ needs.build.result }}"; do
            if [ "$result" != "success" ]; then
              echo "::error::a required job did not succeed (got: $result)"
              exit 1
            fi
          done
```

dev-charter 配布ファイル（`.pre-commit-config.yaml`、dev-charter の `src/scripts/` が配布する
スクリプト、`scripts/PSScriptAnalyzerSettings.psd1`）だけの更新は、アプリのコードに影響しない
ため code 扱いにしない。採用先独自のスクリプトを巻き込まないよう、`scripts/check-*` の
ワイルドカードではなく、配布されるスクリプトの名前を列挙する。dev-charter が新しいスクリプトを
配布したときは、この一覧に追加するまで code 扱いになる（CI が走る側＝安全側に倒れる）。`git subtree pull` による更新 PR（`update-charter`）でこれらのファイルが `code` を
`true` にしてしまい、高額ランナーが毎回走る原因になる。`ci.yml` 自体や `Makefile` の変更は
CI の挙動を変えうるため、code 扱いのままにする（更新 PR に `ci.yml` が含まれる場合は 1 回だけ
走る）。
