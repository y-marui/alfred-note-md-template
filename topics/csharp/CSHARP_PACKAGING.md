---
description: "C# の Windows アプリの配布成果物の作り方。自己完結フォルダの publish（単一ファイルにしない理由）、WiX による MSI インストーラ、WiX のライセンス（OSMF）、リリース手順を定める。CSHARP_DEV_ENV.md の分割ファイルで、Windows アプリのビルド・インストーラ・リリースを整えるときに読む"
read_when: "C# の Windows アプリを publish し、MSI インストーラを作り、リリースするとき"
---

# C# Build, Installer, and Release

> C# Development Environment（[CSHARP_DEV_ENV.md](CSHARP_DEV_ENV.md)）の「Build and Publish」「Installer (MSI)」節を分離したファイル。

## Build and Publish

配布する成果物は、**自己完結（self-contained）のフォルダ**（win-x64）で作り、インストーラー
（MSI）に載せる。利用者の PC に .NET ランタイムが無くても動く。**単一ファイル（`PublishSingleFile`）
にはしない。** インストーラーで配るなら単一にする理由が薄く、自己展開による起動の遅さや
アンチウイルスの誤検知の原因になる。

```xml
<!-- 実行ファイルの csproj -->
<RuntimeIdentifier>win-x64</RuntimeIdentifier>
<SelfContained>true</SelfContained>
```

```powershell
dotnet publish src/<Name>.App -c Release -o publish
```

- `OutputType` は、UI を持つ常駐アプリは `WinExe`（コンソールを出さない）、コンソールツールは `Exe`
- **Windows 専用のスタックである。** WinForms/WPF は `net10.0-windows` を対象にするため、Linux では
  `EnableWindowsTargeting` を指定しても `restore`/`build` までしか確かめられない。このため CI の
  `lint`・`build` は Windows ランナーで行う
- ビルドのコマンドは `Makefile`（または同等のスクリプト）に集約し、README・CI から同じコマンドを呼ぶ

## Installer (MSI)

**配布の入口はインストーラー（MSI）に一本化する。** exe を直接配る経路や、アプリ自身がショートカットを
作る経路（`--install` 等）は持たない。開発時の起動は `dotnet run` で足りる。

- **WiX 6.x** の SDK スタイル（`.wixproj`）で、`dotnet build` により MSI をビルドする。バージョンは
  `global.json` の `msbuild-sdks` で固定する。`.wixproj` の SDK は `Sdk="WixToolset.Sdk"`（バージョンなし）
- **インストーラーのプロジェクトは `.slnx` に含めない。** publish したフォルダが入力なので、ソリューション全体の
  ビルド（`lint` の `dotnet build` 等）が、publish 前に失敗する。publish のあとに、`.wixproj` を単独でビルドする
- publish したフォルダは、`Files` 要素で丸ごと取り込む（Heat によるハーベストは非推奨）。**`<Feature>` は
  書かない**（明示すると暗黙の既定 feature が作られず、`Files` の部品が「親 Feature なし」の
  `WIX0267` になる）。ショートカット等の部品も、`Package` 直下に置けば暗黙の feature に入る
- インストールの範囲は `Scope="perMachine"`（`Program Files`）を既定にする。ユーザーごとの設定は
  `%APPDATA%` に置くので、`Program Files` に書き込めなくても動く
- `MajorUpgrade` を入れ、上書きアップグレードできるようにする。`UpgradeCode` は**製品ごとに固定の GUID**
  （テンプレートから作ったときに新しく採番し、以後変えない）。テンプレートの仮の値は、全部 0 の GUID に
  してはならない（MSI の検証 ICE74 で不正になる。クリーンビルドでだけ失敗し、増分ビルドでは検証が
  省かれて通るため、気づきにくい）。有効な GUID を入れる。`Manufacturer` に `[AUTHOR]` のような
  角括弧のプレースホルダを書くと、プロパティ参照と解釈されて `WIX1077` になる
- MSI のバージョンは、`Directory.Build.props` の `<Version>` を `$(Version)` で受ける（二重管理しない）
- CI の `build` でも同じコマンドで MSI をビルドし、壊れていないことを確認する
- **self-hosted の Windows runner（標準ユーザー）では、MSI の検証（ICE）が動かない。** runner のユーザーは
  Windows Installer サービスに触れず、`WIX0217`（ICE01 等が失敗）でビルドが落ちる。`WINDOWS_RUNNER` が設定
  されているときだけ `-p:SuppressValidation=true` を付けて検証を省く（hosted では検証する。ローカルでも検証する）

```xml
<!-- installer/Package.wxs（抜粋） -->
<Package Name="MyApp" Manufacturer="..." Version="$(Version)" UpgradeCode="..." Scope="perMachine">
  <MajorUpgrade DowngradeErrorMessage="A newer version of MyApp is already installed." />
  <MediaTemplate EmbedCab="yes" />
  <StandardDirectory Id="ProgramFiles64Folder">
    <Directory Id="INSTALLFOLDER" Name="MyApp">
      <Files Include="$(PublishDir)\**" />
    </Directory>
  </StandardDirectory>
</Package>
```

```powershell
dotnet build installer/<Name>.Installer.wixproj -c Release -p:PublishDir=<publish フォルダの絶対パス>
```

### WiX License (OSMF)

WiX v6 以降は、Open Source Maintenance Fee（OSMF）の対象。年間売上が 1 万ドルを超える組織が
wixtoolset の GitHub 組織へスポンサーすることが条件で、v7 以降は EULA の承諾も要る。**個人・研究室の用途
（収益なし）では支払いは不要**だが、収益が出るプロジェクトでは条件を確認する。WiX 5.x は OSMF の対象外。

### Release

タグ `vX.Y.Z` の push で、Windows ランナーが MSI をビルドし、GitHub Releases に添付する。
`GITHUB_TOKEN`（`contents: write`）だけを使い、OIDC・署名鍵は使わない。このため、private リポジトリでは
`WINDOWS_RUNNER`（self-hosted）で動かしてよい（[Runner Billing](https://github.com/y-marui/dev-charter/blob/full/topics/CI_POLICY.md#runner-billing)
の、OIDC を使う release job だけ hosted に残す規則に抵触しない）。MSI の署名は対象外
（利用者の PC で SmartScreen の警告が出る。必要になったら別途検討する）。

**リリースのたびに、`Directory.Build.props` の `<Version>` を上げる。** MSI の `MajorUpgrade` は、
`AllowSameVersionUpgrades` を指定しない限り、同じバージョンを上書きアップグレードとして扱わず、
「より新しいバージョンがインストールされています」で拒否する（実機で確認済み: 新しいビルドの
バージョンが公開済みのリリースと同じ場合、上書きできない）。同じ理由で、**手元でより高いバージョンを
ビルドしてインストールしたままにすると、それより低いバージョンの MSI は、アンインストールするまで
入らない**（開発用に別のバージョンを入れたときは、検証後にアンインストールする）。リリースの手順は、
バージョンの更新と `CHANGELOG.md` の `[Unreleased]` の確定を、タグを打つ前に済ませる順にする。
