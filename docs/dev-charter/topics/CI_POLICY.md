---
description: "GitHub Actions の CI 設計の規約（full 版）。ワークフロー・job の命名、全 job を集約する gate job の書き方、同時実行の取り消し、draft PR の扱い、成果物の保持、Dependabot、main・epic ブランチの Ruleset と必須ステータスチェックを定める。経路フィルタとランナー課金は分離ファイルを参照する。CI を新設・変更するときや Ruleset を設定するときに読む"
---

# CI Policy

> **TODO（暫定メモ、2026-08-19）:** `swift-closed-template` の `ci.yml` の `on:` に
> `develop` ブランチへの参照が残っているが、`develop` ブランチ運用は既にやめており
> （現存せず、`DEVELOPING.md` 等にも記載なし）、設定だけが取り残されている。
> `swift-closed-template` とそこから派生した各 swift-* リポジトリの `ci.yml` から
> 削除する。この CI ポリシー更新とは別作業として扱う。

## Naming Convention

| 対象 | 規則 | 例 |
|---|---|---|
| ワークフローファイル名 | 機能を表す小文字 + ハイフン | `ci.yml`, `charter-check.yml` |
| ワークフロー `name` | タイトルケース、短く端的に | `CI`, `Dev Charter` |
| job ID | 小文字スネークケース | `lint`, `test`, `build` |
| job `name` | タイトルケース。追加説明が必要な場合は括弧付きで補足 | `Lint`, `Test`, `Test (pytest)`, `Build`, `Security scan (pre-commit)` |

### Standard Job Names

| job ID | `name` | 用途 |
|---|---|---|
| `security` | `Security scan (pre-commit)` | pre-commit によるシークレット検知・静的解析 |
| `lint` | `Lint` | コードスタイル・フォーマット検査 |
| `test` | `Test` / `Test (pytest)` など | ユニットテスト・インテグレーションテスト |
| `build`（任意） | `Build` | ビルド成果物の生成、またはインストール可能性の検証 |
| `gate` | ワークフロー自身の `name`（例：`CI`、`Dev Charter`） | 全 job の集約ゲート（後述）。必ず存在する |

Swift/Xcode のように高額ランナー（macOS）を使うスタックでは、`test` と `build` を 1 つの job
（`Build & Test`）にまとめてよい（[Runner Billing](#runner-billing) 参照）。

`gate` は全 job の集約点として必ず最後に配置し、その `name` はワークフロー自身の `name`
（トップレベルの `name:`）と同じ文字列にする。Branch Protection（Ruleset）の必須ステータス
チェックには常にこの値（例：`ci.yml` なら `CI`）を登録する（`Build` ではない）。job 名に
`build` を使うのは、実際にビルド成果物を作る job（任意・実体のあるビルドがない場合は省略）だけ。

1リポジトリに複数のワークフローファイルがある場合（`ci.yml` と `dev-charter-check.yml` の
併用など）、各ワークフローの `name:` は互いに異なる値にする。`gate` の `name` をワークフロー
自身の `name` と一致させる規則により、複数の `gate` が同じチェック名を報告して Ruleset 上で
衝突する事態を自然に避けられる。

## Job Design

**CIのjob構成とRuleset設定を分離し、Ruleset管理を最小化する。**

- 集約ゲート `gate` job を必ず最後に配置し、`needs` で全依存を定義する
- 実体のあるビルド作業がある場合は `build` job を用意し、`gate` の `needs` に含める
- 単一job（lint/test 相当すら分けない極小プロジェクト）でも `gate` は省略しない。
  ビルド・検証の実処理をそのまま `gate` の中で行ってよい
  - **`*-template` リポジトリ（`git subtree pull` の取り込み元ではなく、GitHub の
    テンプレート機能や単純コピーで他プロジェクトの出発点として使われるリポジトリ）には
    この単一job省略を適用しない。** 単一jobが許されるのは、それ自体が完結した
    純粋に極小な**スタンドアロン**プロジェクトの場合のみ。`*-template`
    リポジトリはそこから実プロジェクトが構築される前提のため、最初から
    `security`/`lint`/`test`/`build`/`gate` の完全な構成にしておく方が良い出発点になる
    （単一jobのまま複製されると、後から分割する手間を新プロジェクト側に残してしまう）
- Ruleset設定：ワークフロー自身の `name`（`gate` job の `name` と一致）のみ指定（全リポジトリ共通）

この方針により、job を増減しても Ruleset の変更が不要になる（`gate` の `name` はワークフロー
自身の `name` に固定されており、job 構成の変更とは独立しているため）。

### `gate` Is a Gate, Not Just a `needs` Aggregation

> **注意（過去の誤り）:** 以前このドキュメントは、集約 job（当時は `build` という名前
> だった）について「いずれかの job が失敗すると skip され、マージ不可になる」と説明して
> いたが、これは誤り。GitHub の Ruleset / Branch Protection の `required_status_checks` は、
> 必須チェックが **`skipped` で完了した場合はブロックしない**（`failure` の場合のみ
> ブロックする）。集約 job が `needs: [security, lint, test]` のみで暗黙の `if: success()`
> に依存していると、依存 job が失敗したときに集約 job 自体は `skipped` として完了し、
> Ruleset 上は「必須チェックを満たした」と扱われて **失敗したままマージできてしまう**。
> 2026-08 に実際の運用で発覚した。

正しい実装は、`gate` を **常に実行するゲート job**（`if: always()`）にし、`needs.*.result`
を明示的に検査して `failure`/`cancelled` があれば自身を `failure` として終了させる。

```yaml
gate:
  name: CI   # ワークフロー自身の name: と同じ値にする
  needs: [security, lint, test]   # build 等があれば追加
  if: always()
  runs-on: ubuntu-latest   # ゲートは判定のみなので常に最安ランナーでよい
  steps:
    - name: Verify required jobs succeeded
      run: |
        for result in "${{ needs.security.result }}" "${{ needs.lint.result }}" "${{ needs.test.result }}"; do
          if [ "$result" != "success" ]; then
            echo "::error::a required job did not succeed (got: $result)"
            exit 1
          fi
        done
```

ビルド成果物の生成やインストール可能性の検証など、実体のあるビルド作業がある場合は、
それを `build` job に書き、`gate` の `needs` に追加する。`gate` 自体は判定専用に保ち、
`build`・`lint`・`test` と同じ高コストなランナー（`macos-latest` 等）で起動させない
（[Cost Optimization](#cost-optimization-path-filtering) 参照）。

```yaml
build:
  name: Build
  needs: [security, lint, test]
  runs-on: macos-latest
  steps:
    - uses: actions/checkout@v7
    - run: pip install -e .
    - run: python -c "import mypackage"

gate:
  name: CI
  needs: [security, lint, test, build]
  if: always()
  runs-on: ubuntu-latest
  steps:
    - name: Verify required jobs succeeded
      run: |
        for result in "${{ needs.security.result }}" "${{ needs.lint.result }}" "${{ needs.test.result }}" "${{ needs.build.result }}"; do
          if [ "$result" != "success" ]; then
            echo "::error::a required job did not succeed (got: $result)"
            exit 1
          fi
        done
```

**単一job（極小プロジェクト）：** ビルド・検証の実処理を `gate`（`name` はワークフロー自身の
`name` と同じ値、例：`CI`）の中に直接書く。job を分ける必要がないだけで、Ruleset に登録する
名前はワークフローの `name` のまま変わらない。**`*-template` リポジトリには適用しない**
（[Job Design](#job-design)参照）。

### Cost Optimization (Path Filtering)

ドキュメントのみの変更で高コストな job を走らせない経路フィルタの設計。本文は [CI_PATH_FILTERING.md](CI_PATH_FILTERING.md) に分離した。

### Runner Billing

private リポジトリでの GitHub-hosted runner の課金とランナー選定の指針。本文は [CI_RUNNER_BILLING.md](CI_RUNNER_BILLING.md) に分離した。

### Concurrency (Cancel Superseded Runs)

同じブランチ/PRに素早く連続でpushすると、古いrunが完走するまで新しいrunと並行して
走り続け、Actions分・実時間を無駄に消費する（`macos-latest`・`windows-latest`は
`ubuntu-latest`より分あたりのコストが高いため特に影響が大きい）。ワークフローの
トップレベルに以下を追加し、同一ワークフロー・同一refで新しいrunが始まったら
古いrunを自動キャンセルする：

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

キャンセルされたrunは `cancelled` として終了するが、Ruleset の必須ステータスチェックは
常に最新commitのrunの結果だけを見るため、マージ可否の判定には影響しない。デメリットが
ないため、全ワークフローファイル（`ci.yml`・`dev-charter-check.yml` 等）に一律で追加する。

### Draft PRs

draft PR での job のスキップと gate の扱い。本文は [CI_DRAFT_PRS.md](CI_DRAFT_PRS.md) に分離した。

### Artifact Retention

| 対象 | 保持期間（目安） |
|---|---|
| PR | 短期（例：7日） |
| main | 長期（例：30日） |

## Dependabot

Dependabot の version updates の設計（対象エコシステム・既定値・対象外・検証）。本文は [CI_DEPENDABOT.md](CI_DEPENDABOT.md) に分離した。

## Branch Protection (Ruleset)

main ブランチの Ruleset と必須ステータスチェックの設計。本文は [CI_BRANCH_PROTECTION.md](CI_BRANCH_PROTECTION.md) に分離した。
