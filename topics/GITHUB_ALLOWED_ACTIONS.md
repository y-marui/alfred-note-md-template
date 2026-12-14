---
description: "GitHub Repository Settings（full 版）の Allowed Actions and Reusable Workflows 節を分離したファイル。Actions の許可範囲（GitHub 製・指定した action だけを許可）と許可リストの書き方、reusable workflow の許可を定める。GITHUB_SETTINGS.md の分割ファイルで、Actions の許可設定を適用するときに読む"
read_when: "採用先リポジトリの Settings → Actions で許可する action と reusable workflow を設定するとき"
---

# Actions: Allowed Actions and Reusable Workflows

> GitHub Repository Settings（[GITHUB_SETTINGS.md](GITHUB_SETTINGS.md)）の「Actions: Allowed Actions and Reusable Workflows」節を分離したファイル（full 版）。

**確認場所:** GitHub リポジトリ → Settings → Actions → General → Actions permissions

**設定値:** `Allow y-marui, and select non-y-marui, actions and reusable workflows`
（API では `allowed_actions: "selected"`）にする。デフォルトの `Allow all actions and
reusable workflows` のままにせず、そのリポジトリの `.github/workflows/*.yml` が実際に
使う非 `actions/*` の Action・reusable workflow だけを明示許可する。

`actions/*`（GitHub 公式所有）は `github_owned_allowed: true` で自動的に許可されるため
個別指定は不要。`y-marui/*` の Action・reusable workflow（同一オーナーの別リポジトリ）は
`github_owned_allowed`ではカバーされないため、`patterns_allowed` へ明示的に列挙する。

```bash
gh api --method PUT repos/{owner}/{repo}/actions/permissions \
  -F enabled=true -f allowed_actions=selected

gh api --method PUT repos/{owner}/{repo}/actions/permissions/selected-actions \
  --input - <<'EOF'
{
  "github_owned_allowed": true,
  "verified_allowed": false,
  "patterns_allowed": [
    "dorny/paths-filter@v4*",
    "pre-commit/action@v3*",
    "astral-sh/setup-uv@v10*",
    "y-marui/dev-charter/.github/workflows/check-charter.yml@main"
  ]
}
EOF
```

`patterns_allowed` の内容はリポジトリごとに異なる。全ワークフローファイルの `uses:` 行から
`actions/*` 以外（`dorny/paths-filter`・`pre-commit/action`・`astral-sh/setup-uv`・
`softprops/action-gh-release`・`y-marui/dev-charter` の reusable workflow など、実際に
使っているものだけ）を集めて列挙する。

許可リストは、ワークフローの `uses:` に書かれた参照（`@` 以降）を文字列として照合する。
`@v10.0.1` のような完全一致で登録すると、Dependabot 等がバージョンを上げた時点で
ワークフローが `startup_failure` になるため、タグ参照のアクションは**メジャーバージョンの
ワイルドカード**（`@v10*`）で登録する。`@` 以降のない `owner/repo` は書式として無効。
`y-marui/dev-charter/...` の reusable workflow は `@main` のままにする。

SHA 固定で参照するアクション（例: セキュリティ上の理由で固定したもの）は、`@v4*` では
タグ参照ではないため一致しない。固定を維持するなら、そのアクションに限り `owner/repo@*`
で登録する（SHA 更新のたびに許可リストを直さずに済む）。

> **重要な運用上の注意:** ワークフローに新しい非 `actions/*` Action を追加したら、**push
> する前に** `patterns_allowed` へそのAction（`owner/repo@ref` の形）を追加すること。許可
> リストの更新より先に push すると、そのワークフロー実行全体が `startup_failure`（ジョブの
> エラーではなく「ワークフローファイルの問題」とだけ報告され、原因が分かりにくい）になる。
> 既存の失敗した実行は再実行（rerun）できないため、許可リストを直してから空コミット等で
> 改めて push し直すか、`workflow_dispatch` を持つワークフローなら `gh workflow run <名前> --ref main`
> で起動し直す。
