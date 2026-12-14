---
description: "macOS・iOS 向け SwiftUI アプリ（クローズドプロジェクト前提）の開発環境の方針。バージョン方針、ツールチェーンと SwiftLint ルールの変更手順、App/ と Packages/Core/ によるプロジェクト構成、テスト、CI、Privacy Manifest、依存方針を定める。アプリケーション設計の方針は対象外。Swift アプリを開発するときに読む"
---

# Swift Development Environment

macOS/iOS 向け SwiftUI アプリ（クローズドプロジェクト前提）共通の開発環境構成を定義する。

このトピックは「Swift/Xcode を使う開発環境」の一般方針であり、Clean Architecture の
レイヤー構造（Feature/Domain/Infrastructure）や `@Observable` 等の実装パターンといった
アプリケーション設計方針は対象外。それらは各プロジェクトが採用しているテンプレート／親
リポジトリ側の `AI_CONTEXT.md` を正本とし、そちらを参照する（[TEMPLATE_README_GUIDELINES.md（full）](https://github.com/y-marui/dev-charter/blob/full/topics/TEMPLATE_README_GUIDELINES.md)
「Relationship to dev-charter Dev-Env Topics」参照）。

## Version Policy

- Xcode 自体のバージョンは固定しない。CI は `macos-latest` に同梱された Xcode を使う。
  self-hosted runner を使う場合は、hosted の既定の Xcode に合わせて、runner 側で `DEVELOPER_DIR`
  により固定する（[Runner Billing](https://github.com/y-marui/dev-charter/blob/full/topics/CI_POLICY.md#runner-billing) 参照）
- Deployment Target は別ファイルで固定せず、`project.yml`（XcodeGen）の
  `options.deploymentTarget` を単一の情報源とする
- Swift 言語バージョンは対象ごとに管理場所が異なる：
  - アプリターゲットの `SWIFT_VERSION`（言語モード）は `project.yml` の
    `settings.base` で指定する
  - ローカルパッケージ（`Packages/Core` 等）の Swift ツールバージョンは
    `Package.swift` 先頭の `// swift-tools-version:` ディレクティブに従う
  - `.swiftformat` の `--swiftversion` はフォーマッタの構文解釈バージョンの指定であり、
    上記 2 つの言語バージョンと必ずしも一致しなくてよい（フォーマット規則の対象範囲を
    決めるものであり、ビルド時の言語モードには影響しない）

## Toolchain

- プロジェクト生成: **XcodeGen**（`project.yml` を単一の情報源とし、`.xcodeproj` は
  リポジトリにコミットしない。`xcodegen generate` で都度生成する）
- Linter: **SwiftLint**（`.swiftlint.yml` で設定を管理する。ローカルは Homebrew、CI では
  Linux 上の公式コンテナで `--strict` を実行する）
- Formatter: **SwiftFormat**（`.swiftformat` で設定を管理する）
- 上記 3 点はローカルでは Homebrew でインストールする（`brew install xcodegen swiftlint
  swiftformat`）。バージョンをリポジトリ側で固定する仕組みは持たない

```yaml
# project.yml（抜粋）
name: MyApp

options:
  deploymentTarget:
    macOS: "26.0"
  developmentLanguage: ja

settings:
  base:
    SWIFT_VERSION: "6.0"

packages:
  Core:
    path: Packages/Core

targets:
  MyApp:
    type: application
    platform: macOS
    sources:
      - path: App/macOS
    dependencies:
      - package: Core
```

- SwiftUI のプロパティラッパー属性は改行させない
  （`attributes.always_on_same_line`）。対象は `@Environment` / `@AppStorage` /
  `@SceneStorage` / `@FetchRequest`

```yaml
# .swiftlint.yml（抜粋）
attributes:
  always_on_same_line:
    - "@Environment"
    - "@AppStorage"
    - "@SceneStorage"
    - "@FetchRequest"
```

### Changing SwiftLint Rules

- ルールを**無効化**する場合 → PR に理由を必ず記載する
- ルールを**追加**する場合 → 全ファイルに違反がないことを確認してからマージする

## Project Structure (App/ + Packages/Core/)

- `App/<platform>/`（`macOS/`・`iOS/`・`Widget/` 等） — プラットフォームごとの
  エントリーポイントと DI コンテナのみ。ビジネスロジックを置かない
- `Packages/Core/` — 全フィーチャーを含むローカル Swift Package。単体テスト可能な
  ロジックはすべてここに置く
- ルートの `Package.swift` は **`Packages/Core` のライブラリ・テストを手元で動かす
  ためだけ**に存在する（`swift test` の入口）。iOS アプリ本体のビルド・実行には
  `.xcodeproj`（XcodeGen 生成）が必要であり、`Package.swift` の `targets` は空でよい

```swift
// swift-tools-version: 6.2
import PackageDescription

let package = Package(
    name: "MyApp",
    platforms: [.iOS(.v26), .macOS(.v26)],
    dependencies: [
        .package(path: "Packages/Core")
    ],
    targets: []
)
```

## Testing

- **swift test**（`Packages/Core` に対して実行）でユニットテストを実行する
- テストは `Packages/Core/Tests/CoreTests/` に置き、依存はプロトコル経由でモックする
- Given / When / Then 構造で書く

```bash
swift test --package-path Packages/Core
```

## CI Integration

macOS ランナーの課金を抑える CI の構成。本文は [SWIFT_CI.md](SWIFT_CI.md) に分離した。

## Privacy Manifest

App Store Connect へアップロードするアプリは、プライバシーマニフェスト
（`PrivacyInfo.xcprivacy`）を含める。`UserDefaults` などの「理由の申告が必要な API」を
使うのにマニフェストがないと、アップロード時に警告や拒否の原因になる。

- 置き場所は `App/PrivacyInfo.xcprivacy` の 1 ファイル。アプリと、Widget・Intents・
  Keyboard などの拡張機能の**全ターゲットで共有**し、ターゲットごとに複製しない。
  `project.yml` の各ターゲットの `sources` に `- path: App/PrivacyInfo.xcprivacy` を足す
- 申告する内容は、トラッキングなし（`NSPrivacyTracking: false`）、収集するデータ種別なし
  （App Store Connect の「アプリのプライバシー」の回答と一致させる）、使っている API ごとの
  理由コード
- 理由コードは、コードの実際の使い方に合うものを選ぶ。よく使うものは次のとおり（全一覧と最新の
  定義は Apple の公式ドキュメントで確認する）

| API カテゴリ | 理由コード | 使い方 |
|---|---|---|
| `NSPrivacyAccessedAPICategoryUserDefaults` | `CA92.1` | アプリ自身が読み書きする設定 |
| 同上 | `1C8F.1` | 同じ App Group のアプリ・拡張機能が共有する設定（`UserDefaults(suiteName:)`） |
| `NSPrivacyAccessedAPICategoryFileTimestamp` | `C617.1` | アプリ・App Group のコンテナ内のファイルの日時 |
| `NSPrivacyAccessedAPICategorySystemBootTime` | `35F9.1` | `systemUptime` などで、アプリ内のイベント間の経過時間を測る |

- 使用の有無は、`UserDefaults`・`modificationDate` / `attributesOfItem`・`systemUptime` /
  `mach_absolute_time`・`volumeAvailableCapacity`・`activeInputModes` をコードから検索して確認する。
  新しい API を使うようになったら、マニフェストにも追記する
- 自前の Swift Package が該当する API を使う場合は、パッケージの `Resources` にもマニフェストを置く。
  ただし静的にリンクされるパッケージの使用もアプリの申告に含まれるため、アプリ側のマニフェストでも申告する
- 確認は、署名なしでビルドして、成果物の `.app` と埋め込まれた `.appex` の両方に
  `PrivacyInfo.xcprivacy` が入っていることを見る（`find <DerivedData>/Build/Products -name PrivacyInfo.xcprivacy`）

## Dependency Policy

- 既定でサードパーティ依存ゼロ（外部パッケージを追加しない）
- 追加してよい依存: Apple 純正 framework の薄いラッパー、テスト専用ライブラリ
  （`testTarget` にのみ追加）
- 追加してはいけない依存: Combine ベースのライブラリ（`async/await` に統一）、
  巨大な UI フレームワーク（SwiftUI に統一）
- 依存を追加する場合は該当パッケージの `Package.swift` に追記し、`docs/architecture.md`
  等のアーキテクチャ変更履歴に理由を記録する
