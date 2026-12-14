---
description: "Windows 向けデスクトップアプリ・ツール（.NET、WinForms など）の開発環境の方針。バージョン方針、ツールチェーン、Lint（dotnet format）、プロジェクト構成、アプリシェルの既定、ビルドと単一ファイル publish、WiX による MSI インストーラとそのライセンス、リリース、テスト、依存方針、CI（Windows ランナー）を定める。C# の Windows アプリを開発するときに読む"
---

# C# Development Environment

Windows 向けデスクトップアプリ・ツール（.NET、WinForms 等）共通の開発環境構成を定義する。

このトピックは「.NET SDK を使う開発環境」の一般方針であり、アプリケーションの設計方針
（レイヤー構造・UI 設計・ドメインロジック）は対象外。それらは各プロジェクトが採用している
テンプレート／親リポジトリ側の `AI_CONTEXT.md` を正本とし、そちらを参照する
（[TEMPLATE_README_GUIDELINES.md（full）](https://github.com/y-marui/dev-charter/blob/full/topics/TEMPLATE_README_GUIDELINES.md)
「Relationship to dev-charter Dev-Env Topics」参照）。

## Version Policy

- **.NET は LTS を使う。** 公式のサポート期間は、LTS が 3 年（偶数バージョン）、STS が 2 年（奇数バージョン）。
  確認時点（2026-10）の LTS は .NET 10（2025-11-11 リリース、2028-11-14 まで）で、.NET 8 は
  **2026-11-10 にサポートが終了する**。STS（.NET 9 等）は使わない
  （[Support Policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core) 参照）
- LTS は 2 年ごとの 11 月に出る。次の LTS が出たら、現行 LTS のサポート終了（リリースの約 3 年後）
  までに移行する。移行は `global.json`・`TargetFramework`・CI・README・`DEVELOPING.md` を同じ PR で更新する
- **SDK は `global.json` で固定する。** ローカルと CI で同じ SDK を使い、ビルドを再現可能にする
  （公式も CI では範囲指定を推奨している）。`rollForward` は `latestFeature` にする
  （指定した版以降の、同じメジャー・マイナーの最新の機能バンド・パッチ）

```json
{
  "sdk": { "version": "10.0.100", "rollForward": "latestFeature" },
  "test": { "runner": "Microsoft.Testing.Platform" },
  "msbuild-sdks": { "WixToolset.Sdk": "6.0.2" }
}
```

- `global.json` の `sdk.version` は、ワイルドカードや `10.0` のような省略形を受け付けない（`10.0.100` のように書く）
- `test.runner` は、xUnit v3 のように Microsoft.Testing.Platform（MTP）で動くテストに必須
  （.NET 10 SDK の `dotnet test` が、VSTest モードか MTP モードかをここで判断する）。
  `msbuild-sdks` は、MSBuild SDK（WiX 等）のバージョンを 1 か所に集約する
- Dependabot は `dotnet-sdk` ecosystem で `global.json` の SDK 更新を扱える

## Toolchain

- ビルド・実行・テストは **`dotnet` CLI** で行う（Visual Studio を前提にしない）。ローカルの前提は
  .NET SDK だけで、`dotnet build` が入口になる
- ソリューションは **`.slnx`**（.NET 10 の `dotnet new sln` の既定）。XML で読みやすく、diff・マージが
  扱いやすい。`dotnet build` / `dotnet format` / `dotnet test` が `.slnx` で動く
- 共通のビルド設定は、リポジトリ直下の次の 4 ファイルに集約する:

| ファイル | 役割 |
|---|---|
| `global.json` | SDK・テストランナー・MSBuild SDK のバージョン |
| `Directory.Build.props` | 全プロジェクト共通のプロパティ（`Version`、`Nullable`、解析設定） |
| `Directory.Packages.props` | NuGet のバージョン（Central Package Management） |
| `.editorconfig` | 整形・コードスタイル・アナライザの重大度 |

- **Central Package Management（CPM）を常に使う。** `Directory.Packages.props` に
  `<ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>` と `<PackageVersion>` を書き、
  各 csproj の `<PackageReference>` には `Version` を書かない。依存の追加・更新が 1 か所に集まる。
  Dependabot の `nuget` ecosystem は CPM に対応している
- `Directory.Build.props` に置く値:
  - `<Version>`（アセンブリと MSI の単一の情報源。`CHANGELOG.md` と揃える）
  - `<Nullable>enable</Nullable>`、`<ImplicitUsings>enable</ImplicitUsings>`
  - 解析設定（[Lint](#lint) 参照）

## Lint

C# の lint は、SDK 同梱の **Roslyn アナライザ**（コード品質の `CA` 系と、コードスタイルの `IDE` 系）と
`dotnet format` の組み合わせで行う。既定のままだと、警告に出る規則が少数で、CI も警告で落ちない
ため、実質ほとんど何も検査しない。次の設定で、実効性のある lint にする:

```xml
<!-- Directory.Build.props -->
<PropertyGroup>
  <AnalysisLevel>latest-Recommended</AnalysisLevel>
  <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
  <!-- 警告をエラーにするのは CI のときだけ（GitHub Actions は CI=true を設定する）。
       ローカルでは警告として見え、作業を止めない -->
  <TreatWarningsAsErrors Condition="'$(CI)' == 'true'">true</TreatWarningsAsErrors>
</PropertyGroup>
```

- `AnalysisLevel` は `latest-Recommended`（`AnalysisMode` が `Recommended`。`Default` より多くの規則が
  ビルド警告になる）。SDK を上げると規則が増えるため、増えた警告は更新 PR で解消する
- `EnforceCodeStyleInBuild` で、`IDE` 系の規則をコマンドラインのビルドでも警告・エラーにできる。
  各規則の重大度は `.editorconfig` に書く
- **サードパーティのアナライザは既定では入れない**（StyleCop・Roslynator・Meziantou・SonarAnalyzer 等）。
  不足を実感した時点で、`PrivateAssets="all"` の開発専用依存として追加し、理由を記録する
- テストプロジェクトでは、`Method_Condition_Expected` 形式のテスト名が `CA1707`（名前にアンダースコア）に
  触れるので、`.editorconfig` で緩める:

```ini
[tests/**.cs]
dotnet_diagnostic.CA1707.severity = none
```

- フォーマットは `dotnet format <ソリューション> --verify-no-changes`（CI で差分があれば失敗させる）
- 規則を**無効化**する場合は PR に理由を書く。規則を**追加**する場合は、全ファイルに違反がないことを確認してからマージする

## Project Structure

```text
<repo>/
├── global.json
├── Directory.Build.props
├── Directory.Packages.props
├── .editorconfig
├── <Name>.slnx
├── src/
│   ├── <Name>.App/          # WinForms アプリ（エントリポイント、UI）
│   └── <Name>.Core/         # UI に依存しないロジック
├── tests/
│   └── <Name>.Core.Tests/   # xUnit v3
├── installer/               # WiX（MSI）
└── docs/
```

- ソースは `src/<Project>/`、テストは `tests/<Project>.Tests/` に置く
- **`Core` は UI 非依存にする。** `System.Windows.Forms` / `System.Drawing` に依存させず、`net10.0` を
  対象にする。UI に依存する処理（画像の変換・描画）は `App` 側に置く。これにより Windows 以外でも
  ビルド・テストでき、純粋関数としてテストしやすい
- 単一の小さなツールは `src/<Name>/` 1 つでよい。複数の実行ファイルがロジックを共有する場合に、
  `Core` を分ける
- `bin/`・`obj/`・`dist/` は `.gitignore` に入れる（ビルド成果物はコミットしない）
- 実行機固有の設定は `.gitignore` 対象にし、`*.example` だけをコミットする

## App Shell Defaults

常駐する WinForms アプリ（トレイアプリ）の土台として、次を標準にする:

- **トレイ**は `ApplicationContext` に `NotifyIcon` を載せる（隠したフォームを置かない）。`Dispose` で
  `NotifyIcon` を破棄する
- **高 DPI** は `<ApplicationHighDpiMode>PerMonitorV2</ApplicationHighDpiMode>`（csproj）
- **単一インスタンス**は名前付き `Mutex` で保証する。2 つ目の起動は何もせずに終了する
- **未処理例外**は `Application.ThreadException` / `AppDomain.UnhandledException` で、
  `%APPDATA%\<App>\app.log` に書いて終了する。ロギングのライブラリは入れない
- **設定**は `%APPDATA%\<App>\settings.json`（型付きの設定。ユーザーごと）。`Core` に型と Load/Save を
  置き、単体テストの対象にする。設定は独立した「設定」ウィンドウで編集し、トレイのメニューには
  「設定…」と「終了」を置く
- ローカライズ・DI（Generic Host）・ロギングのライブラリは、既定では入れない。必要になったら、
  `LOCALIZATION_POLICY.md` と依存方針に従って追加する

## Build and Publish

自己完結フォルダの publish の設定。本文は [CSHARP_PACKAGING.md](CSHARP_PACKAGING.md) に分離した。

## Installer (MSI)

WiX による MSI インストーラ、WiX のライセンス、リリース手順。本文は [CSHARP_PACKAGING.md](CSHARP_PACKAGING.md) に分離した。

## Testing

- ロジックは、ハードウェアや UI に依存しない**純粋な関数**として `Core` に書き、実機なしで検証する
- **xUnit v3**（`xunit.v3`）を標準とし、`tests/<Project>.Tests/` に置く。xUnit v3 のテストプロジェクトは
  `OutputType` が `Exe` で、MTP で動く。`global.json` の `test.runner` が必要（[Version Policy](#version-policy) 参照）
- 実行は `dotnet test --solution <ソリューション>`（MTP モードの引数。VSTest 時代の `--nologo` 等は
  「不明なオプション」になる）
- Visual Studio のテストエクスプローラーは、xUnit v3 の環境で固まる事例が報告されている。`dotnet test`
  で通ることを正とする
- テストは CI の `build` job で、ビルドと同じ Windows job にまとめて実行する（job ごとの切り上げ課金を避ける）
- UI・実機（カメラ等）のテストは自動化せず、手動で確認する。手順は `DEVELOPING.md` に残す

## Dependency Policy

- 既定でサードパーティの NuGet 依存ゼロ
- 追加してよい依存: Microsoft が提供する公式パッケージ（例: `System.ServiceProcess.ServiceController`）、
  テストプロジェクトにだけ追加するテストライブラリ（`xunit.v3` 等）、開発専用のアナライザ
  （`PrivateAssets="all"`）
- 上記以外の依存を追加する場合は、**ユーザーに確認し**、理由とライセンスを `Directory.Packages.props`
  のコメントと `AI_CONTEXT.md` に記録する。バージョンは固定する（浮動バージョンにしない）
- 追加の可否を判断するときは、まず .NET 標準ライブラリ・WinForms の範囲で実現できないかを検討する

## CI Integration

Windows ランナーを使う CI の構成。本文は [CSHARP_CI.md](CSHARP_CI.md) に分離した。
