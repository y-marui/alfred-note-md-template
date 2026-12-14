---
description: "CI Policy（full 版）の Branch Protection (Ruleset) 節を分離したファイル。main の Ruleset の設定値、epic ブランチ用 Ruleset、Bypass Actor（リポジトリ管理者）、必須ステータスチェックの設定を定める。Ruleset を新設・変更するときに読む"
read_when: "採用先に GitHub の Ruleset と必須ステータスチェックを設定・変更するとき"
---

# Branch Protection (Ruleset)

> CI Policy（[CI_POLICY.md](CI_POLICY.md)）の「Branch Protection (Ruleset)」節を分離したファイル（full 版）。

> **lite 採用先への注意:** このセクションは `full`（PR必須運用）向けの既定値。
> lite 採用先（`main` への直接pushを許可する運用）は
> [CI_BRANCH_PROTECTION.md](https://github.com/y-marui/dev-charter/blob/lite/topics/CI_BRANCH_PROTECTION.md)（lite）
> の「Branch Protection (Ruleset)」に専用の設定があるので、そちらに従うこと
> （以降このセクションを読み替える必要はない）。

この Ruleset はサーバ側で **push** のみを止める。デフォルトブランチにローカルで
コミットを重ねてしまうこと自体は防げないため、`full` 版では
`check-not-on-default-branch` フック（`SECURITY_POLICY.md` 参照）がコミット
時点で同じ制約を機械的に強制する。両者は代替ではなく補完関係にある。

`main` ブランチに以下のRulesetを適用する（`full` 版共通。lite は上記の注意を参照）：

```
Name: main-protection
Target: main
Enforcement: Active

Rules:
☑ Require a pull request before merging
  └ Required approvals: 0（個人開発）/ 1以上（複数人）
☑ Require status checks to pass before merging
  └ Status checks: CI (GitHub Actions)
  └ Status checks: Dev Charter (GitHub Actions)
☑ Require conversation resolution before merging
☑ Block force pushes
☑ Restrict deletions
```

`Dev Charter` は `.github/workflows/dev-charter-check.yml`（[Version Check
(CI)](../README.md#version-check-ci) 参照）の `gate` job の `name`（ワークフロー自身の
`name: Dev Charter` と一致させたもの。[§ Naming Convention](CI_POLICY.md#naming-convention)参照）。
同ワークフローの `check` job は `.github/workflows/dev-charter-check.yml` が呼び出す
再利用ワークフロー（`check-charter.yml`）で、Dependabot PR・draft PR では job-level の
`if:` でスキップされる（`gate` は draft では実行して失敗させる。Dependabot PR では
`skipped` を成功扱いする）。`ci.yml` とは別ワークフローファイルのため `gate` の `needs` には
含められない（`needs` は同一ワークフローファイル内でしか機能しない）ので、Ruleset には
別エントリとして登録する。`ci.yml` 側の `gate`（`name: CI`）と名前が異なるため、複数
ワークフローの `gate` を同一 Ruleset に登録しても衝突しない。

**`Check / check` を直接 Ruleset に登録してはいけない。** `check` は `uses:` で再利用
ワークフローを呼ぶ job のため、GitHub は再利用ワークフロー側の job が実際に開始されて
初めて `Check / check` という複合チェック名を生成する。job-level の `if:` が false（全
Dependabot PR）になると再利用ワークフローが一度も呼ばれず、`Check / check` というコンテ
キスト自体が `skipped` としてすら報告されない。Ruleset は `Check / check` が報告される
のを待ち続け、該当 PR は `Expected — Waiting for status to be reported` のまま永久に
ブロックされる（`gate` の `needs` を欠いた集約 job が `skipped` を `success` 扱いされる
[§ `gate` Is a Gate, Not Just a `needs` Aggregation](CI_POLICY.md#gate-is-a-gate-not-just-a-needs-aggregation)
とは逆に、こちらは「単独 job をそのまま Ruleset に登録すると `skipped` が一切報告されない」
という別種の罠）。`gate` job（普通の job のため `check` の実行有無に関わらず必ず自身の
チェック名を報告する）を挟み、`needs.check.result` を検査して `skipped` は成功扱い、
`failure`/`cancelled` のみ失敗させることで回避する（実装は [Version Check
(CI)](../README.md#version-check-ci) のテンプレート参照。2026-08 に実際に発覚・修正、
詳細は [Issue #81](https://github.com/y-marui/dev-charter/issues/81)）。

`check` job（`check-charter.yml`）自体は「dev-charter が最新でない」場合も **意図的に
失敗する**（`update-charter` の draft PR を自動作成した上で `exit 1`）。schedule トリガー
が無くなり `pull_request`/`push` イベント駆動のみになったため、成功で終わらせてしまうと
更新 PR が誰にも気づかれないまま放置され、無関係な PR がどんどんマージされてしまう。失敗
させることで「今動いている PR/push」の場で必ず対応を迫る。`gate` はこの `failure` を
そのまま自身の失敗として伝播するため、Ruleset 上のブロック効果は維持される。

それ以外の失敗条件（リモート `VERSION` の取得失敗・ローカル `VERSION` の欠落・push や
PR 作成時のエラー・GitHub Actions の課金ブロックなど）ももちろん失敗する。

## Epic Branch Ruleset

複数ステップ・sub-issue を持つ大規模な改修用の `epic/<name>` ブランチ（[PROJECT_LIFECYCLE.md](../PROJECT_LIFECYCLE.md) の Branch Strategy 参照）にも、パターンマッチで `main-protection` と同じRulesetを適用する：

```
Name: epic-protection
Target: epic/*
Enforcement: Active

Rules:
☑ Require a pull request before merging
  └ Required approvals: 0（個人開発）/ 1以上（複数人）
☑ Require status checks to pass before merging
  └ Status checks: CI (GitHub Actions)
☑ Require conversation resolution before merging
☑ Block force pushes
☑ Restrict deletions
```

`epic/<name>` から `main` へのPRには、通常どおり `main-protection` のRulesetがそのまま適用される。

## Bypass Actor (Repository Admin)

`main-protection` Ruleset には、Public/Private を問わず全リポジトリで **Repository admin
の bypass（PR 経由のみ）** を登録する（Ruleset の `bypass_actors` に以下を追加）：

```json
{
  "actor_id": 5,
  "actor_type": "RepositoryRole",
  "bypass_mode": "pull_request"
}
```

- `actor_id: 5` は Repository admin ロール（個人リポジトリでは実質オーナー本人）
- `bypass_mode: "pull_request"` — 直接 push は引き続き禁止。PR 経由でのマージ時のみ
  必須チェックをバイパスできる（`"always"` にはしない。`"always"` は lite 版専用の
  設計で、[CI_BRANCH_PROTECTION.md](https://github.com/y-marui/dev-charter/blob/lite/topics/CI_BRANCH_PROTECTION.md)（lite）を参照）
- 用途は、Private リポジトリの課金ブロック（支払い方法・spending limit の問題で CI が
  丸ごと失敗するケース。`~/.ai/AI_CONTEXT.md` の GitHub セクションに同様の運用メモあり：
  課金エラーによる CI 失敗はコード側の問題ではないため無視してよい）に限らず、
  インフラ障害・flaky なランナーなど、コードの問題ではない理由で必須チェックが
  ブロックされたままになるケース全般への緊急避難とする
- ローカルで `pre-commit run` 等により変更内容を確認済みの場合のみ使う。CI が本当に
  コードの問題で落ちているときの緊急回避には使わない
- 設定は GitHub の Settings → Rules → Rulesets（または `gh api` で既存 Ruleset 全体を
  取得し、`bypass_actors` だけを差し替えて `PUT` する）から行う。既存フィールドを
  壊さないよう、必ず現在の Ruleset 定義を取得してから更新すること

## Status Check Configuration

Rulesetの「Require status checks to pass before merging」でチェックを追加する際は、**名前とソースの両方を正しく指定**する。

**チェック名：**
GitHub Actions のステータスチェック名は、job の **`name` フィールドの値**（`gate` の場合、
ワークフロー自身の `name:` と同じ値。例：`CI`）で決まる。job ID（`gate`）ではないため注意。

```yaml
name: CI   # ワークフロー自身の name:

jobs:
  gate:
    name: CI   # ← Rulesetに登録する名前はこの値。ワークフローの name: と一致させる
```

job `name` を省略した場合は job ID がチェック名になる（例：`gate`）。

**ソース（Source）：**
チェック名を入力後、**ソースを `GitHub Actions` に指定する**（"Any source" のままにしない）。
"Any source" にすると、他の外部 CI サービスや手動操作でも条件を満たせてしまう。

Rulesetの設定画面では以下のように表示される：

```
Check name:  CI
Source:      GitHub Actions
```

集約ゲート job の `name` は説明を追加せず、常にそのワークフロー自身の `name:` と同じ値にする。個別 job の表示名は必要に応じて説明を追加してよい。
