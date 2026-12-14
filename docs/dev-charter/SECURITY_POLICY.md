---
description: "開発者側のセキュリティ対策の規約。二層構成（個人のグローバル git フックと、リポジトリごとの pre-commit・CI）、シークレット管理と AI 利用時の注意、各設定ファイルとスクリプトの役割を定める（導入手順は SECURITY_HOOK_SETUP.md に分割）。シークレット・フック・pre-commit を設定するときに読む"
---

# Security Policy

> このファイルはシークレット管理・git フック・pre-commit など、開発者側の予防策を定める。
> リポジトリ自身の脆弱性報告の受付（`SECURITY.md`）は別の話で、
> [topics/GITHUB_CONTRIBUTING.md](https://github.com/y-marui/dev-charter/blob/full/topics/GITHUB_CONTRIBUTING.md) の「SECURITY.md」を参照する。

## Two-Layer Security Architecture

このプロジェクトのセキュリティは以下の二層で構成される。

### Layer 1: Personal Global Git Hooks (dotfiles, personal only)

`~/.gitconfig` に `core.hooksPath = ~/.config/git/hooks` を設定することで、
開発者個人のマシン上の**全リポジトリに自動適用**される安全網。
チームメンバー全員が持つ前提ではない。

`~/.config/git/hooks/pre-commit` が行うチェック：

| # | チェック内容 | 失敗時の動作 |
|---|---|---|
| 1 | 他人管理リポジトリはスキップ（`hooks.skip-policy-check = true`） | 全チェックをスキップ |
| 2 | `user.name` / `user.email` が `anonymous` のまま | コミットをブロック |
| 3 | `.env` ファイルがステージされている（`.env.example` 等は許可） | コミットをブロック |
| 4 | SSH 秘密鍵ヘッダー（PEM 形式の秘密鍵ブロック）を検知 | コミットをブロック |
| 5 | `.pre-commit-config.yaml` が存在しない | コミットをブロック |
| 6 | `.pre-commit-config.yaml` に必須セキュリティフックが揃っていない | コミットをブロック |
| 7 | `pre-commit install` が未実行（`.git/hooks/pre-commit` に pre-commit が含まれない）かつ `core.hooksPath` が未設定 | コミットをブロック |

他人管理リポジトリでスキップする場合：

```sh
git config hooks.skip-policy-check true
```

### Layer 2: Per-Repo Pre-commit Hooks (team-enforced, runs in CI)

`.pre-commit-config.yaml` をリポジトリにコミットし `pre-commit install` することで有効になる。
**チームとしての実際の強制手段**であり、CI でも必ず動作させる。

---

## Automated Enforcement Policy

以下はフックによって**自動的にブロック**される。

| 違反 | 強制層 | 理由 |
|---|---|---|
| `anonymous` のままコミット | 層1 | コミット帰属の担保 |
| `.env` ファイルのコミット | 層1 + 層2 | リポジトリ履歴への漏洩防止 |
| SSH 秘密鍵・クラウドトークンのコミット | 層1 + 層2（gitleaks） | 認証情報の漏洩防止 |
| ローカル絶対パスのハードコード | 層2 | 環境依存コードの防止 |
| 500 KB を超えるファイル | 層2 | リポジトリの肥大化防止 |
| Markdown の H2〜H6 に日本語を使用 | 層2 | セクションヘッダ言語の統一 |
| ローカル `../dev-charter` チェックアウトより古い dev-charter のままコミット | 層2 | dev-charter 追従漏れの防止 |
| `.github/workflows/dev-charter-check.yml` が README の CI テンプレートと不一致のままコミット | 層2 | 採用先 CI 設定の追従漏れの防止 |
| `docs/dev-charter/` 配下の直接編集（`git subtree pull` 以外の変更） | 層2（ローカルのみ。CI の `pre-commit run --all-files` はステージ済み差分が空になるため未対応） | INSTALL_CHECKLIST.md の遵守 |
| `<name>-jp.<ext>` / `<name>.<ext>` ペアの片側のみ更新 | 層2（ローカルのみ。理由は上記と同様） | LANGUAGE_POLICY.md の日英同時更新ルールの遵守 |
| `LICENSE` ファイルの欠如 | 層2 | LEGAL_POLICY.md の遵守（ライセンスなし公開の防止） |
| `.env.example`/`.env.sample`/`.env.template` があるのに `.gitignore` が `.env` を無視していない | 層2 | `.env` 誤コミットの一次防御 |
| コミットメッセージが Conventional Commits 形式でない | 層2（commit-msg ステージ。`core.hooksPath` 使用時は個人の dotfiles 側の追加対応が無い限り機能しない） | PROJECT_LIFECYCLE.md の遵守 |
| 日英ペアドキュメントの冒頭宣言・末尾フッターの欠如 | 層2 | LANGUAGE_POLICY.md の遵守 |
| `AI_CONTEXT.md` があるのに `CLAUDE.md`/`AGENTS.md`/`.github/copilot-instructions.md` がそれを参照していない | 層2 | AI_TOOL_SETUP.md の遵守 |
| `pyproject.toml` があるのに `requirements.txt` が存在する、または `uv.lock` が無い | 層2 | topics/python/PYTHON_DEV_ENV.md の遵守 |
| `LICENSE`/`.github/FUNDING.yml`/`README` にプレースホルダ（`[YEAR]` 等）が残っている | 層2（テンプレートリポジトリ自体は対象外） | topics/PROJECT_README_GUIDELINES.md の遵守 |
| デフォルトブランチ（`main`/`master`）へ直接コミット | 層2（CI 上ではスキップ。detached HEAD/PR ref でブランチ名を持たないため） | サーバ側 Ruleset は push のみ止めるため、コミット時点で検知する（topics/CI_POLICY.md「Branch Protection (Ruleset)」参照） |

`.env` の正しい扱い方：`.env` は絶対にコミットしない。ダミー値のみを含む `.env.example` をコミットする。

```sh
# .env.example  — コミットしてよい（実際の値は含めない）
DATABASE_URL=postgres://user:password@localhost:5432/mydb
API_KEY=your-api-key-here
```

---

## Manual Compliance Policy

自動化できないため、開発者が自ら守ること。

### Secret Management

- API キー・パスワード・トークンを絶対にコードに書かない。環境変数または Secret Manager（AWS Secrets Manager、HashiCorp Vault 等）を使う。
- 誤ってコミットしたシークレットは、履歴から削除した上で即座にローテーションする。

### AI Collaboration

- **シークレットを含むファイルやコードを AI に渡さない**（プロンプト・コンテキストファイル・スクリーンショット含む）。
- **AI が生成したコードは必ずレビューしてからコミットする**。SQLインジェクション・ハードコードされた認証情報・安全でない逆シリアライズ等を含む可能性がある。
- **AI との会話ログをリポジトリにコミットしない**。

### Code Review

- `main` に到達するコミットは [AI_COLLABORATION_RULES.md](AI_COLLABORATION_RULES.md) のレビュー経路に従って独立した確認を受ける。複数人開発では別の開発者の承認を必須とし、個人開発では実装担当と異なる AI によるレビューとオーナーの最終確認で代替できる。
- 認証・認可・暗号化・データアクセスに関わる変更はセキュリティレビューを必須とする。

## Setup Steps

pre-commit 設定と検証スクリプトを採用先へ導入する手順（lite 版での代替、新規導入、既存設定への統合、CI での実行例）は
[SECURITY_HOOK_SETUP.md](SECURITY_HOOK_SETUP.md) を参照する。

---

## Configuration Files

| ファイル | 用途 |
|---|---|
| `.pre-commit-config.yaml` | pre-commit フック定義（セキュリティ＋品質） |
| `.gitleaks.toml` | gitleaks カスタムルール設定 |
| `scripts/check-markdown-heading-language.sh` | Markdown セクションヘッダの言語検証 |
| `scripts/check-local-charter-version.sh` | ローカルの `../dev-charter` チェックアウトとの VERSION 差分をチェック（sibling が新しい場合も古い場合も警告のみ。ブロックしない） |
| `scripts/check-charter-ci-template.sh` | `.github/workflows/dev-charter-check.yml` を README-jp.md の CI テンプレートと比較（不一致ならブロック） |
| `scripts/check-charter-subtree-edit.sh` | `docs/dev-charter/` 配下がステージされていればブロック。ただし `MERGE_HEAD` が `git-subtree-dir` トレーラーを持つ場合（`git subtree add`/`pull`/`merge` が競合し手動コミットで完了させる場合）は誤検知しないよう除外する。別の subtree も守る場合は `CHARTER_PREFIX` を変えてもう1回呼び、`SUBTREE_UPSTREAM`・`SUBTREE_UPDATE_HINT` で案内文だけ差し替えられる |
| `scripts/check-update-checklist.sh` | `docs/dev-charter/` のみを変更する差分（`origin/<default>` との差分全体）に、`Update-Checklist: done` trailer の commit も `docs/dev-charter/` 以外の変更も無ければブロック（pre-push ステージ。`pre-commit install --hook-type pre-push` が必要。commit 時は `git subtree pull` を止めないため検査しない。CI は `check-charter.yml` が同じ判定を行う） |
| `scripts/check-language-pair-sync.sh` | `<name>-jp.<ext>` / `<name>.<ext>` ペアが片側のみステージされていればブロック。ただし変更が冒頭の正本/参照宣言と末尾の編集ルールフッターだけの場合は除く（`LANGUAGE_POLICY.md` の Editing Rules 参照） |
| `scripts/check-license-exists.sh` | リポジトリルートに `LICENSE*` が無ければブロック |
| `scripts/check-dotenv-gitignore.sh` | `.env.example` 等があるのに `.gitignore` が `.env` を無視していなければブロック |
| `scripts/check-conventional-commit.sh` | コミットメッセージが Conventional Commits 形式でなければブロック（commit-msg ステージ、merge/squash コミットは対象外） |
| `scripts/check-language-pair-footer.sh` | 日英ペアドキュメントの冒頭宣言・末尾フッターの有無をキーワードベースで検証（ペアが両方存在する場合のみ） |
| `scripts/check-ai-context-reference.sh` | `AI_CONTEXT.md` があるのに CLAUDE.md 等がそれを参照していなければブロック |
| `scripts/check-charter-doc-links.sh` | 自分の Markdown が参照する `docs/dev-charter/...` パスが実在しなければブロック（`git subtree pull` 前に参照だけ先行更新するとリンク切れになるケースを検出） |
| `scripts/check-python-package-management.sh` | `pyproject.toml` があるのに `requirements.txt` が存在する、または `uv.lock` が無ければブロック |
| `scripts/check-readme-placeholders.sh` | `LICENSE`/`.github/FUNDING.yml`/`README` のプレースホルダ残留を検知（テンプレートリポジトリは対象外） |
| `scripts/check-not-on-default-branch.sh` | デフォルトブランチ（`main`/`master`、または `origin/HEAD` が指す既定ブランチ）への直接コミットをブロック（CI ではスキップ） |
| `scripts/new-branch.sh` | `check-not-on-default-branch.sh` にブロックされた際に使う補助スクリプト。ブランチを作成してそちらに移動する（ステージ済み・未ステージの変更は引き継がれる） |
| `scripts/check-hook-scripts.sh` | `.pre-commit-config.yaml` の `entry` が指すスクリプトが実在し実行可能か、`check-not-on-default-branch.sh` と `new-branch.sh` のように対で導入する補助スクリプトが揃っているかを検証（欠けていればブロック） |
| `SECURITY_POLICY.md` | このドキュメント |

---

*[dev-charter](README-jp.md) の一部。関連: [PRINCIPLES.md](PRINCIPLES.md)、[AI_COLLABORATION_RULES.md](AI_COLLABORATION_RULES.md)*
