---
description: "テンプレートリポジトリの README を AI が生成するときの情報収集、README の検証チェックリスト、テンプレートリポジトリの作成手順。TEMPLATE_README_GUIDELINES.md の分割ファイルで、テンプレートリポジトリの README を生成・検証するときや、新規に作成するときに読む"
read_when: "テンプレートリポジトリの README を AI が生成・検証するとき、またはテンプレートリポジトリを新規作成するとき"
---

# Template README Generation, Validation, and Creation Steps

> GitHub Template Repository Guidelines（[TEMPLATE_README_GUIDELINES.md](TEMPLATE_README_GUIDELINES.md)）の「5.5」「5.6」「6」節を分離したファイル。

## 5.5 Information Gathering When AI Generates README

AI は README 生成前に以下を確認する。情報が不足している場合は推測せずユーザーに質問すること。
既存ファイル（`Package.swift`、`pyproject.toml` 等）から判定可能な項目は自動入力してよい。

```
README 生成に必要な情報を教えてください:
1. 開発対象: [iOS app / Python package / Chrome extension 等]
2. 開発環境: [個人 / 小規模チーム(1-3人) / OSS / 受託]
3. 主言語: [日本語 / 英語]
4. リポジトリ名: [例: swift-app-template]
5. 技術スタック: [例: Swift 5.9 / iOS 17 / SwiftUI]
6. ビルド成果物: [あり(.app / .ipa / .whl / .alfredworkflow / .zip 等) / なし]
7. AI 対応: [Claude Code / Codex / GitHub Copilot / なし]
```

## 5.6 Validation Checklist

README 作成後、以下を確認する。

```
[ ] README.md / README-jp.md（template repo の説明）
    [ ] 必須セクション（§5.2）が全て存在し、順序通りか
    [ ] 言語宣言が主言語（日本語 / 英語）と一致しているか
    [ ] セクションヘッダが英語か（日本語文書でも）
    [ ] CI バッジの URL がこのテンプレートリポジトリを指しているか
    [ ] dev-charter を導入済みの場合、charter-check バッジが存在するか（§5.3 参照）
    [ ] ライセンスバッジが §4 のライセンス選択と一致しているか
    [ ] メタ情報テーブルに開発対象・開発環境・主言語・ライセンスの 4 フィールドがあるか
    [ ] 特徴セクションが 5〜8 項目か
    [ ] クイックスタートに README_TEMPLATE.md のリネーム手順が記載されているか
    [ ] プロジェクト構造にコメントが付いているか
    [ ] ドキュメント索引のリンクが実在するファイルを指しているか（ドキュメントのない規模のプロジェクトはセクションごと省略）
    [ ] LICENSE ファイルが存在し、README からリンクされているか
    [ ] AGPL/GPL/LGPL を採用した場合、`CONTRIBUTING.md` に準 CLA 条項があり、`.github/PULL_REQUEST_TEMPLATE.md` に同意チェックボックスがあるか（[GITHUB_CONTRIBUTING.md](GITHUB_CONTRIBUTING.md) 参照）
    [ ] `.github/FUNDING.yml` が存在するか（public / private を問わない）
    [ ] 日本語版・英語版が同一コミットで更新されているか
    [ ] bilingual 文書の末尾に編集ルールフッターがあるか
    [ ] 変数の置換漏れ（[user]、[repo]、[YEAR]、[AUTHOR] 等）がないか

[ ] README_TEMPLATE.md / README_TEMPLATE-jp.md（プロジェクト用雛形）
    [ ] PROJECT_README_GUIDELINES.md §1 の必須セクションが全て存在し、順序通りか
    [ ] プレースホルダ（{user}・{repo}・[YEAR]・[AUTHOR] 等）が適切に配置されているか
    [ ] CI バッジ・dev-charter バッジの URL にプレースホルダ（{user}・{repo}）が入っているか
    [ ] 日本語版・英語版が同一コミットで更新されているか

[ ] AI_CONTEXT.md にリネーム・プレースホルダ置換の初期セットアップ手順が記載されているか
```

---

## 6. Steps to Create a Template Repository

1. GitHub で **"New repository"** → **"Template repository"** にチェックを入れる
2. §1 に従い開発対象・技術スタックを決定する
3. §2 に従い開発環境・AI ツール・使用ソフトウェアを定義する
4. §3 に従い言語ポリシーを決定する
5. [LEGAL_POLICY.md](../LEGAL_POLICY.md) に従い `LICENSE` ファイルを作成する。AGPL/GPL/LGPL を採用する場合は [GITHUB_CONTRIBUTING.md](GITHUB_CONTRIBUTING.md) の準 CLA 設定（`CONTRIBUTING.md` + PR テンプレートへの同意チェックボックス）も行う
6. §5.2 に従い `README-jp.md`（日本語正本）と `README.md`（英語版）を作成する（template repo 自体の説明）
7. §5.2a に従い `README_TEMPLATE-jp.md`（日本語正本）と `README_TEMPLATE.md`（英語版）を作成する（プロジェクト用雛形）
8. AI 対応の場合は `AI_CONTEXT.md` と、使用するツールに対応する `CLAUDE.md`・`AGENTS.md` を作成する。`AI_CONTEXT.md` には以下の初期セットアップ手順を含めること:
   - GitHub リポジトリ設定を最優先で適用する（テンプレートからの作成時はすべての設定が初期化されるため）
   - `README_TEMPLATE-jp.md` → `README-jp.md` にリネーム（旧 `README-jp.md` を削除）
   - `README_TEMPLATE.md` → `README.md` にリネーム（旧 `README.md` を削除）
   - プレースホルダ（`{user}`・`{repo}` 等）の置換（CI バッジ・dev-charter バッジを含む）
9. `.github/copilot-instructions.md` を作成する（Copilot 使用時）
10. `.github/FUNDING.yml` を作成する（public / private を問わない）（[MONETIZATION_POLICY.md](../MONETIZATION_POLICY.md) 参照）

> **Note（dev-charter を含むテンプレートの場合）:**
> GitHub テンプレートはファイルのみコピーし git 履歴を引き継がないため、
> テンプレートから作成したプロジェクトでは `git subtree pull` による dev-charter 更新が失敗する。
> `check-charter.yml` ワークフローがこのケースを自動検出して対処するため、手動対応は不要。
> 手動更新が必要な場合は [README-jp.md](../README-jp.md) の **Update** セクションを参照。
