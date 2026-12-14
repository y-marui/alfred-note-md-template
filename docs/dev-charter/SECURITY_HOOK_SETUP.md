---
description: "採用先へ pre-commit 設定とセキュリティ検証スクリプトを導入する手順。lite 版での代替手順（lite が同梱する 2 本のフックの導入を含む）、新規導入のコマンド、既存設定への統合、CI での pre-commit 実行例（SKIP: powershell-lint）を定める。pre-commit フックを採用先に導入・更新するときに読む"
read_when: "採用先に .pre-commit-config.yaml・.gitleaks.toml・検証スクリプトを導入するとき、または CI で pre-commit を実行するとき"
---

# Security Hook Setup

> [SECURITY_POLICY.md](SECURITY_POLICY.md) から分割した、pre-commit 設定と検証スクリプトの導入手順。
> 二層構成・シークレット管理・設定ファイル一覧は SECURITY_POLICY.md を参照する。

## Setup Steps

> **lite 版を導入している場合**：以下の手順が取り込む `.gitleaks.toml` /
> `.pre-commit-config.yaml` と、`scripts/*.sh` の大半は `lite` ブランチには含まれない
> （`scripts/publish-branch.sh` は full ブランチにのみこれらを同梱する）。
> Layer 2 の自動化（pre-commit フックによるチーム強制）の全体が必要な場合は `full`
> 版を導入すること。lite のみを導入している場合は、本セクションの
> 手順は実行できないため、Layer 1 の個人フックと「Manual Compliance Policy」
> 節の手動遵守で代替する。
>
> **lite が配る 2 本のフック**：lite は次の 2 本のフックだけを `docs/dev-charter/scripts/`
> に同梱する（`full` と同じ `src/scripts/` のファイルから生成されるため、内容は常に
> `full` と一致する）。採用先がコピーを持つ必要はなく、`git subtree pull` で追従できる。
>
> | フック | 目的 | ファイル |
> |---|---|---|
> | `check-not-on-default-branch` | デフォルトブランチへの直接コミットを防ぐ | `check-not-on-default-branch.sh`（`.ps1`）、案内先の `new-branch.sh`（`.ps1`） |
> | `check-conventional-commit` | コミットメッセージの Conventional Commits 形式を検証する | `check-conventional-commit.sh`（`.ps1`） |
>
> 採用先の `.pre-commit-config.yaml` に次を追加する（`.pre-commit-config.yaml` が無ければ新規作成する）：
>
> ~~~yaml
> repos:
>   - repo: local
>     hooks:
>       - id: check-not-on-default-branch
>         name: Block commits on the default branch
>         language: script
>         entry: docs/dev-charter/scripts/check-not-on-default-branch.sh
>         pass_filenames: false
>         always_run: true
>       - id: check-conventional-commit
>         name: Check conventional commit message
>         language: script
>         entry: docs/dev-charter/scripts/check-conventional-commit.sh
>         stages: [commit-msg]
> ~~~
>
> `check-conventional-commit` は commit-msg ステージのため、`pre-commit install --hook-type commit-msg`
> も要る（`core.hooksPath` を使う場合の扱いは、下の手順 4 のコメントと同じ）。
>
> **lite のまま、上記以外のフックも使いたい場合**：必要なスクリプトだけを `full`
> ブランチから取得して `scripts/` に置き、自分の `.pre-commit-config.yaml` に
> フックを追加する。取得元は `git subtree` 導入時に追加済みの `dev-charter` リモート
> である。
>
> ~~~bash
> git fetch dev-charter full
> git show dev-charter/full:scripts/<name>.sh > scripts/<name>.sh
> chmod +x scripts/<name>.sh
> ~~~
>
> コピーしたスクリプトは `git subtree pull`（`lite`）では更新されない。dev-charter
> を更新するたびに、`git diff --no-index <(git show dev-charter/full:scripts/<name>.sh)
> scripts/<name>.sh` などで `full` の最新と比べ、差分があれば取り込む。採用先で意図的に
> 変更した箇所は、スクリプト内のコメントに理由を残す。lite が同梱する 2 本については、
> 自前のコピーを置かず、`docs/dev-charter/scripts/` の同梱版を参照する（コピーを残すと、
> この比較の手間が増えるうえ、drift の元になる）。

新規リポジトリに本憲章を適用し、`.pre-commit-config.yaml` がまだ存在しない場合：

```bash
set -euo pipefail

# 1. 既存設定を誤って上書きしないことを確認する
if [ -e .pre-commit-config.yaml ]; then
  echo ".pre-commit-config.yaml は既に存在します。既存設定へ必要フックを統合してください。" >&2
  exit 1
fi

# 2. セキュリティ設定ファイルと共通検証スクリプトを取り込む
cp docs/dev-charter/.gitleaks.toml .
mkdir -p scripts
cp docs/dev-charter/scripts/check-markdown-heading-language.sh scripts/
chmod +x scripts/check-markdown-heading-language.sh
cp docs/dev-charter/scripts/check-local-charter-version.sh scripts/
chmod +x scripts/check-local-charter-version.sh
cp docs/dev-charter/scripts/check-charter-ci-template.sh scripts/
chmod +x scripts/check-charter-ci-template.sh
cp docs/dev-charter/scripts/check-charter-subtree-edit.sh scripts/
chmod +x scripts/check-charter-subtree-edit.sh
cp docs/dev-charter/scripts/check-language-pair-sync.sh scripts/
chmod +x scripts/check-language-pair-sync.sh
cp docs/dev-charter/scripts/check-license-exists.sh scripts/
chmod +x scripts/check-license-exists.sh
cp docs/dev-charter/scripts/check-dotenv-gitignore.sh scripts/
chmod +x scripts/check-dotenv-gitignore.sh
cp docs/dev-charter/scripts/check-conventional-commit.sh scripts/
chmod +x scripts/check-conventional-commit.sh
cp docs/dev-charter/scripts/check-language-pair-footer.sh scripts/
chmod +x scripts/check-language-pair-footer.sh
cp docs/dev-charter/scripts/check-ai-context-reference.sh scripts/
chmod +x scripts/check-ai-context-reference.sh
cp docs/dev-charter/scripts/check-charter-doc-links.sh scripts/
chmod +x scripts/check-charter-doc-links.sh
cp docs/dev-charter/scripts/check-python-package-management.sh scripts/
chmod +x scripts/check-python-package-management.sh
cp docs/dev-charter/scripts/check-readme-placeholders.sh scripts/
chmod +x scripts/check-readme-placeholders.sh
cp docs/dev-charter/scripts/check-not-on-default-branch.sh scripts/
chmod +x scripts/check-not-on-default-branch.sh
cp docs/dev-charter/scripts/new-branch.sh scripts/
chmod +x scripts/new-branch.sh
cp docs/dev-charter/scripts/check-hook-scripts.sh scripts/
chmod +x scripts/check-hook-scripts.sh

# 3. dev-charter 固有のフックを除いた設定を生成する
awk '
  /BEGIN DEV-CHARTER ONLY/ { skip = 1; next }
  /END DEV-CHARTER ONLY/ { skip = 0; next }
  !skip { print }
' docs/dev-charter/.pre-commit-config.yaml > .pre-commit-config.yaml

# 4. pre-commit フックをインストール
#    pre-commit ステージ（大半のフック）は core.hooksPath 使用時
#    （グローバルフックが pre-commit を呼ぶ場合）は個別インストール不要。
#    commit-msg ステージ（check-conventional-commit）は別途
#    `pre-commit install --hook-type commit-msg` が要る。ただし
#    core.hooksPath 設定時は pre-commit がこのインストールを拒否する
#    （"Cowardly refusing to install hooks with core.hooksPath set"）。
#    その場合、commit-msg ステージのフックはグローバルフック側
#    （例: ~/.config/git/hooks/commit-msg）で
#    `pre-commit run --hook-stage commit-msg --commit-msg-filename "$1"`
#    を呼ぶよう個人の dotfiles 側に別途実装しない限り機能しない
#    （本リポジトリのスコープ外）。
#    pre-push ステージ（check-update-checklist）も同様に
#    `pre-commit install --hook-type pre-push` が要り、core.hooksPath 設定時は
#    グローバルフック側の pre-push から `pre-commit run --hook-stage pre-push` を
#    呼ぶ必要がある。未設定でも CI（check-charter.yml）が同じ判定をする。
git config core.hooksPath 2>/dev/null \
  && echo "core.hooksPath が設定されています。pre-commit ステージは手順 5 で確認します。commit-msg ステージは上記コメント参照。" \
  || { pre-commit install; pre-commit install --hook-type commit-msg; pre-commit install --hook-type pre-push; }

# 5. 動作確認（core.hooksPath の有無にかかわらず必須）
pre-commit run --all-files
```

既存の `.pre-commit-config.yaml` がある場合は上書きせず、dev-charter の設定から `BEGIN DEV-CHARTER ONLY`〜`END DEV-CHARTER ONLY` を除いたフックを既存設定へ統合する。リポジトリ固有の言語・フレームワーク用フックは維持すること。

CI での実行例（GitHub Actions）：

```yaml
- name: Run pre-commit
  uses: pre-commit/action@v3.0.1
  env:
    # powershell-lint はローカル専用の補助チェック（.pre-commit-config.yaml 参照）で
    # マージ条件には含めない。GitHub-hosted ubuntu-latest には pwsh が同梱されて
    # おり、ローカル用の command -v pwsh ガードが効かないため、CI では明示的に
    # スキップする。
    SKIP: powershell-lint
```

上記の `ci.yml` テンプレートを使わず独自に CI を構築する場合も、`pre-commit/action` を
呼ぶステップには必ず `SKIP: powershell-lint` を設定すること。省略すると、`.ps1` が
1つも無いプロジェクトでも `docs/dev-charter/scripts/*.ps1`（本憲章の subtree が
持ち込むファイル）に対して GitHub-hosted ランナー上でのみ lint が走り、ローカルでは
再現しない CI 専用の失敗になる。

---

*[dev-charter](README-jp.md) の一部。関連: [SECURITY_POLICY.md](SECURITY_POLICY.md)*
