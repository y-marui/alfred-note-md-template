---
description: "dev-charter（full 版）の更新時の例外ケースをまとめたもの。テンプレートリポジトリから作成したプロジェクトでの手動更新、pre-commit フックによる仕上げの commit の拒否、更新 PR のマージ方法（merge commit）、docs/dev-charter のみを変える更新 PR の扱いを定める。日本語（正本）と英語（参照）を併記する。dev-charter の更新で詰まったときに読む"
read_when: "git subtree pull が失敗したとき、更新の仕上げの commit が拒否されたとき、または更新 PR を作成・マージするとき"
---

# dev-charter Update Notes (full)

> README の「Update」から分割した、更新時の例外ケースの説明。
> **このファイルは正本（日本語）と参照版（英語）を併記しています。**
> **This file contains the canonical Japanese text followed by the reference English text.**

## Japanese

> **Note（テンプレートリポジトリから作成したプロジェクト）:**
> GitHub テンプレートはファイルのみコピーし git 履歴を引き継がないため、`git subtree pull` は失敗します。
> `check-charter.yml` ワークフローがこのケースを自動検出して対処します。
> 手動で更新する場合は `git subtree pull` の代わりに以下を実行してください：
> 作業ツリーが clean であることを確認してから実行してください（`git reset --hard HEAD` は未コミット変更を破棄します）。
> 最後の commit は、`scripts/check-charter-subtree-edit.sh` を導入済みならそれに拒否されないよう、
> 実際の `git subtree` マージと同じ形（`MERGE_HEAD` ＋ trailer 付き squash commit）で作成します：
> ```bash
> git remote add dev-charter https://github.com/y-marui/dev-charter || true
> git fetch dev-charter
> git reset --hard HEAD
> git clean -fd docs/dev-charter/
> SPLIT=$(git rev-parse dev-charter/full)
> rm -rf docs/dev-charter/
> mkdir -p docs/dev-charter/
> git archive dev-charter/full | tar -x -C docs/dev-charter/
> git add docs/dev-charter/
> MSG="Squashed 'docs/dev-charter/' content from commit ${SPLIT}
>
> git-subtree-dir: docs/dev-charter
> git-subtree-split: ${SPLIT}"
> SQUASH=$(git commit-tree "$(git write-tree)" -p "$SPLIT" -m "$MSG")
> echo "$SQUASH" > "$(git rev-parse --git-path MERGE_HEAD)"
> printf '%s\n' "$MSG" > "$(git rev-parse --git-path MERGE_MSG)"
> git commit --no-edit
> ```

> **Note（`git subtree pull` の仕上げの commit が pre-commit フックに拒否される場合）:**
> ローカルの `scripts/check-charter-subtree-edit.sh` 等が更新前の古い内容のままだと、
> 取り込もうとしている変更自体に含まれる修正（例: `MERGE_HEAD` 例外）がまだ手元に無いため、
> マージを完了させる commit がブロックされ、`.git/MERGE_HEAD` が残ったまま失敗することがあります。
> `.git/MERGE_HEAD` が残っている場合は、マージをやり直すのではなく完了させてください
> （Quick Install のワンライナーで更新する場合はこの手順を自動で行います）：
> ```bash
> # docs/dev-charter/scripts/ と差分があるファイルだけ再コピーする（実行権限も維持）
> for f in scripts/*.sh scripts/*.ps1; do
>   [ -e "$f" ] || continue
>   incoming="docs/dev-charter/scripts/$(basename "$f")"
>   [ -f "$incoming" ] && ! cmp -s "$f" "$incoming" && cp "$incoming" "$f" && chmod +x "$f"
> done
> git add scripts/
> git commit --no-edit
> ```
> `docs/dev-charter/` 配下に競合がある場合（共有履歴が組み替えられていた場合など）は、
> このツリーはローカルで手編集しない前提のため、先に
> `git checkout --theirs -- docs/dev-charter/ && git add docs/dev-charter/` で
> 常に取り込み側を採用してから上記を実行してください。

> **注意（更新 PR のマージ方法）：** 更新 PR（`update-charter` 等）は **merge commit** でマージする。squash merge・rebase merge は使わない。`git subtree pull --squash` は merge commit の第2親に `git-subtree-dir` / `git-subtree-split` を記録し、次回の `git subtree pull` はこれを手がかりに基点を探す。squash・rebase でマージすると記録が履歴から消え、全差し替えのフォールバックになる。

> **注意（`docs/dev-charter` のみの更新 PR）：** `docs/dev-charter/` だけを変更する差分は、`UPDATE_CHECKLIST` の実施を示す印がないと push 前（pre-push）と CI（`check-charter.yml`）で失敗する。チェックリストで `docs/dev-charter/` 以外のファイルを直した場合は不要。何も直す必要がなければ `git commit --allow-empty -m "chore: confirm UPDATE_CHECKLIST" -m "Update-Checklist: done"` を足して push する。

## English

> **Note (projects created from a template repository):**
> GitHub templates copy files only — git history is not carried over — so `git subtree pull` will fail.
> The `check-charter.yml` workflow detects this automatically and handles it.
> For manual updates, use the following instead of `git subtree pull`:
> Make sure the working tree is clean first (`git reset --hard HEAD` discards uncommitted changes).
> The finishing commit is built in the same shape a real `git subtree` merge leaves behind
> (`MERGE_HEAD` plus a trailer-carrying squash commit), so it isn't rejected if
> `scripts/check-charter-subtree-edit.sh` is installed:
> ```bash
> git remote add dev-charter https://github.com/y-marui/dev-charter || true
> git fetch dev-charter
> git reset --hard HEAD
> git clean -fd docs/dev-charter/
> SPLIT=$(git rev-parse dev-charter/full)
> rm -rf docs/dev-charter/
> mkdir -p docs/dev-charter/
> git archive dev-charter/full | tar -x -C docs/dev-charter/
> git add docs/dev-charter/
> MSG="Squashed 'docs/dev-charter/' content from commit ${SPLIT}
>
> git-subtree-dir: docs/dev-charter
> git-subtree-split: ${SPLIT}"
> SQUASH=$(git commit-tree "$(git write-tree)" -p "$SPLIT" -m "$MSG")
> echo "$SQUASH" > "$(git rev-parse --git-path MERGE_HEAD)"
> printf '%s\n' "$MSG" > "$(git rev-parse --git-path MERGE_MSG)"
> git commit --no-edit
> ```

> **Note (the `git subtree pull` finishing commit is rejected by a pre-commit hook):**
> If your local copies of `scripts/check-charter-subtree-edit.sh` etc. still predate a fix
> carried by the update you're pulling in (e.g. a `MERGE_HEAD` exemption), the commit that
> finishes the merge can get blocked, leaving `.git/MERGE_HEAD` in place.
> When `.git/MERGE_HEAD` is still present, finish that same merge instead of restarting it
> (the Quick Install one-liner does this automatically when updating):
> ```bash
> # Re-copy only the files that differ from docs/dev-charter/scripts/ (keep them executable)
> for f in scripts/*.sh scripts/*.ps1; do
>   [ -e "$f" ] || continue
>   incoming="docs/dev-charter/scripts/$(basename "$f")"
>   [ -f "$incoming" ] && ! cmp -s "$f" "$incoming" && cp "$incoming" "$f" && chmod +x "$f"
> done
> git add scripts/
> git commit --no-edit
> ```
> If there are conflicts under `docs/dev-charter/` (e.g. shared history was rewritten), that
> tree is never meant to be hand-edited locally, so always take the incoming side first —
> `git checkout --theirs -- docs/dev-charter/ && git add docs/dev-charter/` — then proceed as above.

> **Note (merging the update PR):** Merge update PRs (`update-charter` etc.) with a **merge commit**; never squash or rebase merge. `git subtree pull --squash` records `git-subtree-dir` / `git-subtree-split` in the second parent of its merge commit, and the next `git subtree pull` finds its base by those trailers. Squash or rebase merging drops them and forces a full re-sync fallback.

> **Note (update PRs that only touch `docs/dev-charter`):** A diff that only changes `docs/dev-charter/` fails pre-push and CI (`check-charter.yml`) unless it carries a sign that `UPDATE_CHECKLIST` was run. Not needed if the checklist changed any file outside `docs/dev-charter/`. If nothing needed fixing, add `git commit --allow-empty -m "chore: confirm UPDATE_CHECKLIST" -m "Update-Checklist: done"` and push.
