---
description: "CI Policy（full 版）の Draft PRs 節を分離したファイル。draft PR で実処理の job をスキップする条件、集約の gate を意図的に失敗させる理由、ready_for_review の扱いを定める。CI に draft PR の扱いを入れるときに読む"
read_when: "CI のワークフローに draft PR の扱い（job のスキップ・gate の失敗）を組み込むとき"
---

# Draft PRs

> CI Policy（[CI_POLICY.md](CI_POLICY.md)）の「Draft PRs」節を分離したファイル（full 版）。

`ready_for_review` を `on.pull_request.types` に加えた上で、`changes`・`security`・`gate`
に draft スキップの `if:` を付ける（`lint`/`test`/`build` は `changes` 経由で連鎖的に
スキップされる）。**`gate` だけはスキップせず、draft では実行して失敗させる**（後述）。デフォルトの `pull_request` トリガーは `opened`/`synchronize`/`reopened`
のみで `ready_for_review` を含まないため、これを忘れると draft 解除時に再実行されず、
古い（未評価の）ステータスのまま残ってしまう。

**`gate` を draft でスキップしてはいけない理由：** GitHub は skipped の必須チェックを合格と
同じに扱う。draft のままなら PR はそもそもマージできないが、draft への push と `gh pr ready`
が同じ秒に重なると、`synchronize`（draft）と `ready_for_review` の 2 つの実行が同じ
`concurrency` グループで競合し、片方が取り消される。このとき draft 時の実行で `gate` が
skipped のまま最新の判定として残ると、実際のテスト（取り消された実行の再実行分）がまだ
待機中でも、必須チェックが「合格」になり、マージのボタンが有効になる
（2026-11 に `python-preprint-publish-tracker` の PR で実際に発生。[Issue #209](https://github.com/y-marui/dev-charter/issues/209)）。
[§ `gate` Is a Gate, Not Just a `needs` Aggregation](CI_POLICY.md#gate-is-a-gate-not-just-a-needs-aggregation)
と同じ種類の問題である。

そのため `gate` は `if: always()` で draft でも実行し、draft では先頭の step で `exit 1` して
**失敗させる**。ready 後の新しい実行の `gate` が、その失敗を上書きする。draft の間は `gate` が
失敗するが、draft はマージ不可なので実害はない。`changes`・`security`・`lint`/`test`/`build`
は従来どおり draft でスキップする（課金される job は `gate`（ubuntu の 1 job）だけ）。

draft への push と ready 化が重なって ready 側の実行が取り消された場合は、`gate` が失敗の
まま残る。安全側の挙動で、`gh run rerun` か draft に戻して再度 ready にすると解消する。

`.github/workflows/dev-charter-check.yml` も同様に、`check` は draft でスキップし、`gate`
は draft で失敗させる（[Version Check (CI)](../README.md#version-check-ci) 参照）。

`check-charter.yml` が作成する `update-charter` PR も Draft で始まるため、この
`ready_for_review` は更新 PR にも必須である。`gh pr ready` で Draft を解除した時点で
CI と Dev Charter チェックが再実行され、更新内容を含む状態で Ruleset の判定を受ける。
テンプレートからこのイベントを除外してはいけない。

**draft を使った運用ルール（無駄な run を避ける）：** PR を開いた後の修正（レビュー対応・バグや
仕様変更の発覚）のたびに push すると、そのたびに CI が走る。`concurrency` のキャンセルは
実行中の run を止めるだけで、push ごとに新しい run は始まる。draft の間は CI が走らない
ことを利用する：

- PR の作成後にバグや仕様変更が判明したら、PR を draft に戻して修正する。修正が揃ったら
  ready にする（`ready_for_review` で CI が 1 回走る）
- レビュー指摘への対応は、複数のコミットにまとめてから push する
- ready にする前に、ローカルで lint・test・build を通す
- AI エージェントが作る PR は、最初から draft で開く。ローカル検証後に ready にする
- draft の PR でも、自動レビュー（`@codex review`、`@copilot review`）は動く
  （2026-10-01 に確認）。レビューのためだけに ready にする必要はない

**依存ロックファイル（`uv.lock` / `package-lock.json` / `Package.resolved` 等）は
skip 対象に含めない。** ロックファイルの更新は依存パッケージのバージョン変更そのものであり、
実際に lint/test/build を回して初めて壊れていないか確認できる。Dependabot の PR を含め、
これらの変更は常にフル CI を実行する。

`Makefile` はほとんどのプロジェクトで CI から直接呼ばれない（`ci.yml` は各コマンドを直接
実行する）ため skip 対象に含めてよいが、CI が `make` 経由でビルド・テストを呼んでいる
プロジェクトでは対象から除外すること。
