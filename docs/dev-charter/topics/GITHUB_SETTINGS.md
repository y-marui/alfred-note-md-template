---
description: "GitHub リポジトリ設定の確認ガイド（full 版）。Wiki・Projects、main の Ruleset、PR マージ設定（ヘッド自動削除・auto-merge）、Actions の権限と許可アクション、CODEOWNERS によるレビュー指定、Issue・PR の自動アサイン、Dependabot・Secret Scanning、Sponsors（FUNDING.yml）を、gh コマンドや設定ファイルつきで定める。リポジトリの新規作成時や設定の見直し時に読む"
---

# GitHub Repository Settings

GitHub リポジトリ設定の確認ガイド。テンプレートからプロジェクトを作成したとき、または新規リポジトリをセットアップする際に使用する。

## AI-Driven Configuration

各セクションには `gh` コマンドまたは設定ファイルを記載している。AI がセットアップ・更新作業を行う場合は以下の方針で適用する。

- `gh` コマンドが使える場合（CLI 環境）：記載のコマンドを実行する
- `gh` が使えない場合（GitHub Copilot・ブラウザ操作など）：「確認場所」の UI パスから手動で設定する
- どちらの場合も、**設定を適用すること自体は必須**。コマンドが使えないことを理由にスキップしない

## Repository Features

**確認場所:** GitHub リポジトリ → Settings → General → Features

### Wikis

**設定値: ON（必ず有効にする）**

```bash
gh api -X PATCH repos/{owner}/{repo} -F has_wiki=true
```

### Projects

**設定値: ON（必ず有効にする）**

```bash
gh api -X PATCH repos/{owner}/{repo} -F has_projects=true
```

> Issues・Discussions は本ドキュメントで統一値を定めない（プロジェクトごとに要否が異なるため）。Sponsorships は [Sponsors (FUNDING.yml)](#sponsors-fundingyml) で統一値を定めている。

## Branch Protection (Ruleset)

[topics/CI_POLICY.md](CI_POLICY.md) で定義した Ruleset が正しく設定されているか確認する。

**確認場所:** GitHub リポジトリ → Settings → Rules → Rulesets

### Existing Ruleset Check

既存の設定状態に応じて対応が異なる：

| 状態 | 対応 |
|---|---|
| `main-protection` が存在する | 下記チェックリストで内容を確認する |
| 別名（`main`・`branch-protection` 等）の Ruleset が存在する | `main-protection` に改名し、内容を確認する |
| Classic branch protection が設定されている | 削除して `main-protection` Ruleset を新規作成する（Classic は機能が限定的） |
| 何も設定されていない | `main-protection` Ruleset を新規作成する |

> **Classic branch protection について:** GitHub の旧来の "Branch protection rules"（Settings → Branches）は機能が限定的で、Ruleset への移行が推奨される。Classic と Ruleset が両方設定されている場合は Classic を削除して Ruleset に一本化する。

### Content Checklist

設定値・ルール一覧は [CI_POLICY.md](CI_POLICY.md) の「Branch Protection Ruleset」セクションを参照。

確認ポイント：

- `Enforcement` が `Active` になっているか（`Evaluate` / `Disabled` は機能しない）
- Status check のソースが `GitHub Actions` に設定されているか（`Any source` にしない）

## Pull Request Merging

**確認場所:** GitHub リポジトリ → Settings → General → Pull Requests

### Automatically Delete Head Branches

**設定値: ON（必ず有効にする）**

PR マージ後にリモートブランチを自動削除する。マージ済みブランチが蓄積してリポジトリが汚れるのを防ぐ。

```bash
gh api -X PATCH repos/{owner}/{repo} -f delete_branch_on_merge=true
```

> 誤って削除した場合は、マージ直後に限り GitHub の "Restore branch" ボタンから復元できる。

> **注意:** Classic branch protection（Settings → Branches）が残っている場合は削除すること。Classic BP はデフォルトでブランチ削除を禁止するため、自動削除が機能しない。Ruleset への移行手順は上記「[Branch Protection (Ruleset)](#branch-protection-ruleset)」セクションを参照。

### Allow Auto-merge

**設定値: ON（必ず有効にする）**

PR がすべてのステータスチェックを通過したとき自動マージできる機能を有効にする。Dependabot PR などの bot が作成する PR を自動処理する際に有用。

```bash
gh api -X PATCH repos/{owner}/{repo} -F allow_auto_merge=true
```

> この設定を ON にしても各 PR が自動でマージされるわけではない。PR ごとに "Enable auto-merge" を選択した場合のみ自動マージが走る。

> **注意:** Private リポジトリのうち、個人アカウントの通常の private リポジトリより
> 制限が強い環境（例：private Organization が所有する private リポジトリの fork）
> では、この設定が API 経由で `true` にならないことがある（エラーは返らず黙って
> `false` のまま）。[main-protection Ruleset](#branch-protection-ruleset)と同様の
> 制限で、fork 元が Free プランの Organization の private リポジトリである場合に、
> 個人アカウントが GitHub Pro でも fork が制限を引き継ぐと見られる（Ruleset の API は
> 403 `Upgrade to GitHub Pro`、Wikis も反映されない。fork 関係と挙動の一致は確認済みで、
> 因果は未確認）。該当する場合は無理に追わず、既知の制限として記録だけして先送りしてよい。

## Actions: Workflow permissions

**確認場所:** GitHub リポジトリ → Settings → Actions → General → Workflow permissions

### Workflow Permissions

**設定値:** `Read repository contents and packages permissions`（デフォルト）のまま使う。

リポジトリレベルの権限は Read only のままにしておき、書き込みが必要なワークフローでは workflow ファイル内で `permissions` を個別に指定する。

```yaml
# 例: update-version.yml でコミット・プッシュする場合
permissions:
  contents: write
```

個別指定はリポジトリのデフォルト設定より優先されるため、グローバルを変更する必要はない。

### Allow GitHub Actions to create and approve pull requests

**設定値:** dev-charter を導入するリポジトリでは **ON にする**。

`check-charter.yml` は `gh pr create` でプルリクエストを作成するため、このチェックボックスが OFF のままだとワークフローが失敗する。

```bash
gh api -X PUT repos/{owner}/{repo}/actions/permissions/workflow \
  -F can_approve_pull_request_reviews=true
```

> このチェックボックスはリポジトリ作成時にデフォルトで OFF。`check-charter.yml` を導入する際は必ず ON になっているか確認すること。

## Actions: Allowed Actions and Reusable Workflows

Actions の許可範囲と許可リストの書き方。本文は [GITHUB_ALLOWED_ACTIONS.md](GITHUB_ALLOWED_ACTIONS.md) に分離した。

## PR Review Assignment (CODEOWNERS)

GitHub Dashboard の "Needs your review" を機能させるために CODEOWNERS を設定する。

**ファイルパス:** `.github/CODEOWNERS`

```
* @your-github-username
```

`*` はリポジトリ全体を対象にする。Bot PR（Dependabot など）・他者の PR・自分の PR のすべてで、オーナーがコードレビュアーとして自動追加される。

### Code Owner Review Requirement

**レビュアー自動追加**（Dashboard 表示）は CODEOWNERS ファイルがあれば Ruleset 設定に関係なく動作する。

Ruleset の "Require a review from Code Owners"（`require_code_owner_review`）は別機能で、**マージ時に code owner の承認を必須にするか**を制御する。

| 設定 | 効果 |
|---|---|
| OFF（推奨：個人開発） | PR 作成時にレビュアー自動追加のみ。マージは承認なしでも可 |
| ON | code owner の承認がないとマージ不可。自分が唯一の code owner の場合、自分の PR は自己承認できないため詰まる |

個人開発リポジトリでは **OFF のまま**使う。

## Issue / PR Auto-assign

Issue・PR の自動アサインのワークフローと設定。本文は [GITHUB_AUTO_ASSIGN.md](GITHUB_AUTO_ASSIGN.md) に分離した。

## Security & Analysis

Dependabot alerts・security updates・Secret scanning・Private vulnerability reporting の設定。本文は [GITHUB_SECURITY_ANALYSIS.md](GITHUB_SECURITY_ANALYSIS.md) に分離した。

## Sponsors (FUNDING.yml)

Sponsors と FUNDING.yml の統一値（テンプレートリポジトリ・プロジェクトリポジトリ）。本文は [GITHUB_SPONSORS.md](GITHUB_SPONSORS.md) に分離した。

## Exemptions from the Baseline

本ドキュメントの設定は、現在も更新・PR が発生するリポジトリに適用する。次のリポジトリは意図的に適用対象外とする。

- レガシー・メンテナンス終了の個人リポジトリ（更新も PR も発生しないため、設定を維持する意味がない）
- `CI` ジョブを報告するワークフロー（`ci.yml`）を持たないリポジトリ（プロフィールリポジトリ、ステータスダッシュボード、公開サイトなど）は `main-protection` Ruleset の対象外とする。標準の必須チェック（`CI`・`Dev Charter`）が報告されず、すべての PR・push をブロックするため。`dev-charter-check.yml` だけを持つリポジトリも同様に対象外で、この場合 `Dev Charter` チェックは動くが必須チェックにはならない（`Dev Charter` だけを必須にする変則の Ruleset は作らない）。`CI` を足す場合は、`ci.yml` と `main-protection` を一緒に導入して標準の型に戻す
- 制限が強い環境（Free プランの Organization の private リポジトリを fork した private リポジトリなど）で Ruleset・Wikis・auto-merge が使えないリポジトリは、使えない項目を既知の制限として記録し、API や UI で何度も試さない
