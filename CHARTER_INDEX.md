# Charter Index (full)

dev-charter の各ドキュメントへのインデックス。
憲章を参照する際はこのファイルでトピックを特定し、該当ファイルのみを読む（全ファイル検索不要）。

## How to Use

1. 下のテーブルでキーワードを探す
2. 対応するファイルのみを読む

## Index

| トピック / キーワード | ファイル |
|---|---|
| AI の作業前チェック、エラー対処、AI 役割分担、複数 AI 連携、ローカル LLM、Ollama | `AI_COLLABORATION_RULES.md` |
| AI コンテキストの優先順位（タスク > プロジェクト > 憲章 > グローバル） | `AI_CONTEXT_HIERARCHY.md` |
| CLAUDE.md・AGENTS.md・AI_CONTEXT.md の構成方法 | `AI_TOOL_SETUP.md` |
| コードコメントの書き方、スタイルガイド | `CODE_STYLE.md` |
| docs/ 配下の各ファイル（architecture.md・maintenance.md）の書式（DOCS_STRUCTURE の分割ファイル） | `DOCS_FORMAT_SPEC.md` |
| docs/ 構成、architecture.md、AI_CONTEXT.md 参照順、CONTRIBUTING.md | `DOCS_STRUCTURE.md` |
| dev-charter の初回導入手順（full版） | `INSTALL_CHECKLIST.md` |
| 言語選択（日本語・英語）、ドキュメントの正本、セクションヘッダ言語 | `LANGUAGE_POLICY.md` |
| ライセンス選択（MIT・GPL・AGPL・CC）、著作権表記 | `LEGAL_POLICY.md` |
| アプリの対応言語、ローカライズ方針 | `LOCALIZATION_POLICY.md` |
| 収益化、App Store、GitHub Sponsors、Buy Me a Coffee | `MONETIZATION_POLICY.md` |
| 変更設計の原則、YAGNI、DRY、既存パターンの踏襲、TODO管理 | `PRINCIPLES.md` |
| チーム構成、git ワークフロー、Conventional Commits、ブランチ戦略、epic ブランチ、Draft PR、main の安定性 | `PROJECT_LIFECYCLE.md` |
| pre-commit 設定・検証スクリプトの導入手順、lite 版での代替と同梱の 2 本のフック（デフォルトブランチへの直接コミット防止・Conventional Commits 検証）、CI での pre-commit 実行（SECURITY_POLICY の分割ファイル） | `SECURITY_HOOK_SETUP.md` |
| シークレット管理、git フック、pre-commit、pre-push、セキュリティ設定 | `SECURITY_POLICY.md` |
| UI デザイン、カラーパレット、ダークモード、アイコン（SF Symbols・Material Symbols） | `UI_GUIDELINES.md` |
| dev-charter の更新手順（subtree pull 後、full版）、Update-Checklist trailer | `UPDATE_CHECKLIST.md` |
| dev-charter 更新時の例外ケース（テンプレートリポジトリでの手動更新、仕上げの commit の拒否、更新 PR のマージ方法、docs/dev-charter のみの更新 PR、full版。README の Update の分割ファイル） | `UPDATE_NOTES.md` |
| Ruleset の設定値、epic ブランチ用 Ruleset、Bypass Actor、必須ステータスチェック（full版の分割ファイル） | `topics/CI_BRANCH_PROTECTION.md` |
| Dependabot の version updates、dependabot.yml、対象エコシステム（CI_POLICY の分割ファイル、full・lite 共通） | `topics/CI_DEPENDABOT.md` |
| draft PR での job のスキップ、gate の扱い（full版の分割ファイル） | `topics/CI_DRAFT_PRS.md` |
| CI の経路フィルタ（paths-filter）、docs のみの変更で高コストな job を走らせない設計（full版の分割ファイル） | `topics/CI_PATH_FILTERING.md` |
| GitHub Actions、CI ジョブ設計、ステータスチェック、Branch Protection（full版） | `topics/CI_POLICY.md` |
| GitHub-hosted runner の課金、ランナー選定、self-hosted runner（full版の分割ファイル） | `topics/CI_RUNNER_BILLING.md` |
| Actions の許可範囲、許可する action と reusable workflow の一覧（full版の分割ファイル） | `topics/GITHUB_ALLOWED_ACTIONS.md` |
| Issue/PR の自動アサイン、AUTO_ASSIGN_USER、PR レビュー依頼（GITHUB_SETTINGS の分割ファイル、full・lite 共通） | `topics/GITHUB_AUTO_ASSIGN.md` |
| OSS コントリビューション、Issue テンプレート、PR テンプレート、準 CLA、SECURITY.md | `topics/GITHUB_CONTRIBUTING.md` |
| issue/PRテンプレート（lite版）、個人開発、チェックリスト | `topics/GITHUB_ISSUE_PR_TEMPLATES.md` |
| TODO・バックログ・ロードマップ管理、Issues、Sub-issues、Milestones、Projects (v2) | `topics/GITHUB_PROJECT_MANAGEMENT.md` |
| Dependabot alerts、security updates、Secret scanning、Push protection、Private vulnerability reporting（GITHUB_SETTINGS の分割ファイル、full・lite 共通） | `topics/GITHUB_SECURITY_ANALYSIS.md` |
| GitHub リポジトリ設定、Ruleset、Dependabot、FUNDING.yml（full版） | `topics/GITHUB_SETTINGS.md` |
| Sponsors、FUNDING.yml、テンプレートとプロジェクトでの ON/OFF（full版の分割ファイル） | `topics/GITHUB_SPONSORS.md` |
| README のバッジの書式・配置順（PROJECT_README_GUIDELINES の分割ファイル） | `topics/PROJECT_README_BADGES.md` |
| README の構成（テンプレートから作成したプロジェクト用） | `topics/PROJECT_README_GUIDELINES.md` |
| 設計哲学、依存最小化、スモールツール、ローカルファースト、オフライン、UI、バックアップ・エクスポートのファイル名 | `topics/SOFTWARE_DESIGN_PRINCIPLES.md` |
| テンプレートリポジトリの README の AI 生成時の情報収集、検証チェックリスト、作成手順（TEMPLATE_README_GUIDELINES の分割ファイル） | `topics/TEMPLATE_README_CHECKLIST.md` |
| README の構成（テンプレートリポジトリ自体の設計） | `topics/TEMPLATE_README_GUIDELINES.md` |
| Alfred ワークフロー（Go）、cmd/+internal/、ユニバーサルバイナリ、lipo、Configuration Builder、native vs Go、リリースプロセス、タグ push、CHANGELOG からのリリースノート生成 | `topics/alfred/ALFRED_DEV_ENV.md` |
| Alfred Gallery 提出基準、署名・公証、アイコン・キーワード要件、README スタイルガイド、Gallery readiness チェックリスト | `topics/alfred/ALFRED_GALLERY.md` |
| Chrome Extension 開発環境、Manifest V3、esbuild、ESLint、node --test、Chrome/Firefox dual build、リリースプロセス、タグ push、フォント・画像の同梱、外部通信なし、拡張機能の名前（name・short_name・タグライン）、ストア別の name 文字数上限 | `topics/chrome-extension/CHROME_EXTENSION_DEV_ENV.md` |
| C# の CI、Windows ランナー、setup-dotnet、global.json（CSHARP_DEV_ENV の分割ファイル） | `topics/csharp/CSHARP_CI.md` |
| C# 開発環境、.NET SDK、dotnet format、WinForms、net8.0-windows、単一ファイル publish、WiX（MSI）、Windows ランナー、WINDOWS_RUNNER、CI | `topics/csharp/CSHARP_DEV_ENV.md` |
| C# の自己完結 publish、WiX（MSI）インストーラ、WiX ライセンス、リリース（CSHARP_DEV_ENV の分割ファイル） | `topics/csharp/CSHARP_PACKAGING.md` |
| Python CLI、typer、pydantic-settings、XDG 設定ファイル | `topics/python/PYTHON_CLI.md` |
| Python 開発環境、pyenv、uv、ruff、mypy、pytest、py.typed、PEP 561 | `topics/python/PYTHON_DEV_ENV.md` |
| Swift の CI、macOS ランナーの課金、SwiftLint コンテナ、MACOS_RUNNER（SWIFT_DEV_ENV の分割ファイル） | `topics/swift/SWIFT_CI.md` |
| Swift 開発環境、XcodeGen、SwiftLint、SwiftFormat、App/+Packages/Core/、swift test、CI、プライバシーマニフェスト（`PrivacyInfo.xcprivacy`、理由コード） | `topics/swift/SWIFT_DEV_ENV.md` |
| Swift のアプリ内言語設定、AppLanguage、resolvedLocale、App Group、`.environment(\.locale)`、AppleLanguages、String Catalog、文言キーの規則 | `topics/swift/SWIFT_LOCALIZATION.md` |
| String Catalog、Localizable.xcstrings、文言キーの命名、補間キー、キーの改名（SWIFT_LOCALIZATION の分割ファイル） | `topics/swift/SWIFT_STRING_CATALOG.md` |
