---
description: "AI entry point for the note-md-template Alfred workflow (written in Japanese): reading order of docs, project overview and layout, applied dev-charter principles, project-specific rules, tool assignments, prohibited actions, and development and release commands."
---
# AI_CONTEXT.md — alfred-note-md-template

> 開発憲章（`docs/dev-charter/`）のプロジェクト向け要約。AI はセッション開始時に読む。

## Reference Order

AI はタスク開始時に以下の順で参照する:

1. `README.md`（概要・セットアップ）
2. `DEVELOPING.md`（ビルド・実装規約・命名規則）

必要に応じて以下を参照する（順不同）:
- `CONTRIBUTING.md`（PR・Issue ルール）
- `docs/architecture.md`（モジュール・コンポーネント構造）
- `docs/specification.md`（機能仕様・データフロー）
- `docs/ui-design.md`（UI 設計・コンポーネント仕様）
- `docs/alfred-gallery-readiness.md`（Alfred Gallery 提出基準のチェックリストと未対応項目）
- `docs/charter-summary.md`（開発憲章の適用内容の詳細）

## Charter Lookup

作業の着手前に、次のいずれかに該当するか確認する。該当する場合は、編集の前に手順に従う。

- UI・ローカライズ・CI/ワークフロー・リリース・依存関係・ライセンス・PR/ブランチ運用を変更する
- 判断に迷う、または憲章に関係する不明点がある

1. `docs/dev-charter/CHARTER_INDEX.md` を読み、該当トピックのファイルを特定する
2. 特定したファイル（原則 1〜2 件）のみを読む
3. 参照後にユーザーへ提案・確認を行う

---

## Project Overview

note.com のエディタへ Markdown テンプレート（画像・キャプション込み）を貼り付ける
Alfred 5 Script Filter ワークフロー。
Go（サードパーティ依存なし）、`cmd/`+`internal/` レイアウト、CI/CD 完備。
対象: 個人〜3人規模の開発チーム。ライセンス: MIT。

```
cmd/note-md-template-alfred/       ← Script Filter バイナリ（テンプレート一覧・絞り込み）
cmd/note-md-template-paste-alfred/ ← Run Script アクションバイナリ（選択したテンプレートを貼り付け）
internal/mdtemplate/               ← Markdown テンプレートのブロック分解（コア、stdlib のみ）
internal/templatelist/             ← テンプレートディレクトリの一覧・絞り込み
internal/paste/                    ← ブロックごとのクリップボード書き込み・キー操作の順序制御
internal/clipboard/                ← クリップボードへのテキスト・画像書き込み（pbcopy / osascript）
internal/keystroke/                ← ペースト・改行キー操作（osascript 経由の System Events）
internal/scriptfilter/             ← Alfred Script Filter JSON 型
workflow/                          ← Alfred パッケージ（info.plist / icon.png）
scripts/                           ← build-workflow.sh / extract-changelog.sh
```

詳細アーキテクチャ: `docs/architecture.md`

---

## Applied Charter Principles

憲章の適用内容の詳細は [`docs/charter-summary.md`](docs/charter-summary.md) を参照する
（AI Context Priority、設計・変更原則、AI Collaboration Rules、Language Policy、Lifecycle、Security、
UI Guidelines、Monetization、Localization）。日常の作業で守る要点:

- タスクコンテキスト（Issue / PR） > このファイル > 開発憲章 > グローバルコンテキストの順に優先する
- 変更範囲は最小限にし、YAGNI・既存パターンを守る。TODO/FIXME を残さない
- Scope を勝手に変えない。不明点は作業前に 1 回でまとめて質問する。エラーは原因分析 → 方針 → 実装の順
- 仕様・ルール・構成を変えたら、同じ作業内で関連ドキュメントを更新する
- `docs/dev-charter/` は直接編集しない（`git subtree pull` のみ）。憲章の参照は `CHARTER_INDEX.md` から該当 1〜2 件だけ読む
- 公開面（コミット・Issue・PR・公開 docstring・エラーメッセージ）は英語。`README-jp.md` が正本で、`README.md` は同一コミットで同期する
- コミットは Conventional Commits、WIP 禁止。Issue 作成時は `--assignee @me`
- Alfred の結果アイテムに Unicode 絵文字を使わない。ユーザー設定値はすべて Config Builder に入れる
- シークレットをコミットしない。AI に秘密情報を渡さず、AI 生成コードはレビューしてからコミットする

---

## Project-Specific Rules

### Architecture Constraints

- `cmd/note-md-template-alfred/main.go`・`cmd/note-md-template-paste-alfred/main.go` は
  Alfred が実行する**唯一のバイナリ**。ビジネスロジックを書かない
- 一覧・絞り込みロジックは `internal/templatelist/`、テンプレート分解は `internal/mdtemplate/`、
  貼り付け順序制御は `internal/paste/` に置く — Alfred 非依存の純粋ロジックは stdlib のみ使用し、
  単体でテスト可能に保つ
- すべての Script Filter 応答は `internal/scriptfilter.Response.Write()` を経由する
- `main()` はディスパッチを `recover()` でラップする（未捕捉 panic = Alfred が空白表示になる）

### Native vs. Go

クリップボードへの**テキスト**書き込みは `pbcopy`（`internal/clipboard`）で足りるが、**画像**書き込みは
Alfred のネイティブ Copy to Clipboard にキーがなく、`pbcopy` にも画像型の指定手段がないため
`osascript` の `read (POSIX file ...) as TIFF picture` に頼る。キーストローク送出
（`internal/keystroke`、Cmd+V/Return）も同様に `osascript`/System Events を使うが、これは
ネイティブの Dispatch Key Combo ノードで代替できるか**未検証**（ブロックごとに異なる待ち時間が
必要なため）。新しい macOS 連携を追加する前に
[`docs/alfred-workflow-notes/workflow-object-schema.md`](docs/alfred-workflow-notes/workflow-object-schema.md)
と dev-charter の [`topics/alfred/ALFRED_DEV_ENV.md`](docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md) を確認する。

### Testing Conventions

- `internal/mdtemplate/`・`internal/templatelist/`・`internal/paste/` をテスト対象とする（`go test ./...`）
- `internal/paste` は `Clipboard`/`Keyboard` インターフェース越しにフェイクへ差し替えてテストする —
  実クリップボード・実キーストロークには依存しない
- `internal/clipboard`・`internal/keystroke`（実際に `pbcopy`/`osascript` を呼ぶ実装）は
  手動確認が中心。CI で自動テストしない macOS 依存の副作用を持つことに注意する

詳細な開発フロー・命名規則・コードレビュー手順は `DEVELOPING.md` を参照する。

### Go Development Environment (GO_TOOLCHAIN)

Go のバージョン管理方針・lint/format ツール選定・テスト方針・依存関係ポリシー（サードパーティ依存を追加しない）は
Alfred/Go ワークフロー共通の一般方針であり、二重管理しないため
[`docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md`](docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md)
の "Version Policy" / "Toolchain" / "Dependency Policy" を参照する。
新しい Go コードを追加する場合、または依存関係を変更する場合はこれに従う。

### Alfred Runtime (RUNTIME)

ユニバーサル（amd64+arm64）バイナリのビルド方針（インタプリタ不要、`lipo` でのマージ）は
一般方針のため [`docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md`](docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md)
の "Alfred Runtime" を参照する。

`workflow/info.plist` の各ノードの `script` キー（このプロジェクト固有のバイナリ名）:

```bash
./note-md-template-alfred "$1"         # Script Filter（テンプレート一覧・絞り込み）
./note-md-template-paste-alfred "$1"   # Run Script（選択したテンプレートの貼り付け）
```

### Configuration Management (CONFIG_BUILDER)

- **ユーザーが設定する値はすべて Config Builder に入れる** — `workflow/info.plist` の `userconfigurationconfig` 配列に追加する
- Alfred の `variables` キー（environment variable）は使わない。Config Builder で代替できる場合は必ず Config Builder を使う
- Config Builder の値は Alfred がスクリプト実行時に環境変数として自動で渡すため、スクリプト側では `os.Getenv()` で読める
- 新しい設定項目を追加するときは以下の型から選ぶ: `textfield` / `checkbox` / `select` / `file` / `password`
- 現在の設定項目: `templates_dir`（テンプレートディレクトリ、デフォルト `~/Documents/Note Templates`）

### Code Style

- コメントは **「なぜそうするか」のみ** 書く。コードから自明な処理には書かない
- `gofmt` + `go vet`。CI で強制する
- すべての exported 関数・型に doc コメントを検討する（自明でないもののみ）

命名規則・コミットメッセージ形式・PR チェックリストは `DEVELOPING.md` を参照する。

### Performance

- Script Filter のレスポンスタイム目標: **100ms 未満**

---

## AI Tool Assignments

- **使用ツール**: Claude Code、GitHub Copilot
- **標準担当の正本**: `docs/dev-charter/AI_COLLABORATION_RULES.md` の「AI Tool Responsibilities」と「Rules for Multi-AI Usage」
- **プロジェクト固有の上書き**: なし

---

## Prohibited Actions

- シークレット・認証情報・`.env` ファイルのコミット
- pre-commit フックのスキップ（`--no-verify` 禁止）
- `cmd/note-md-template-alfred/main.go`・`cmd/note-md-template-paste-alfred/main.go` へのビジネスロジックの追加
- デバッグ用 `fmt.Print*` 文の本番コードへの残置
- Alfred 結果アイテムへの Unicode 絵文字の使用
- ハードコードされた絶対パス（`$HOME` を使う）
- Config Builder で代替できる設定を Alfred の `variables` キー（environment variable）に直接書くこと
- AI への秘密情報の受け渡し、AI との会話ログのコミット

---

## Development Commands and Release Process

開発フロー・コマンド一覧・リリース手順は `DEVELOPING.md` を参照する。
