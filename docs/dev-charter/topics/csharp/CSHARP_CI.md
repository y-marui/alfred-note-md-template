---
description: "C# の Windows アプリの CI の構成。CI_POLICY の job 構成に従う C# 固有の点として、Windows ランナーの使い分け、setup-dotnet と global.json、lint（dotnet format と警告をエラーにしたビルド）、build（test・publish・MSI）、timeout と concurrency、private リポジトリのランナー変数、Dependabot の ecosystem を定める。CSHARP_DEV_ENV.md の分割ファイルで、C# の ci.yml を書くときに読む"
read_when: "C# プロジェクトの .github/workflows/ci.yml を新設・変更するとき"
---

# C# CI Integration

> C# Development Environment（[CSHARP_DEV_ENV.md](CSHARP_DEV_ENV.md)）の「CI Integration」節を分離したファイル。

`CI_POLICY.md` の job 構成（`changes`・`security`・`lint`・`build`・`gate`）に従う。
C# では次の点が他のスタックと異なる:

- `security`・`changes`・`gate` は Linux、`lint`・`build` は **Windows** ランナーで動かす
- `actions/setup-dotnet`（v6。v5 以降は node24 で動くため、runner は v2.327.1 以降）は `global-json-file: global.json`
  で、`global.json` と同じ SDK を入れる。`dotnet-version` を CI に重複して書かない
- `lint` は `dotnet format <ソリューション> --verify-no-changes` と、警告をエラーにした `dotnet build`
  （`CI=true` で `TreatWarningsAsErrors` が有効になる）
- `build` は `dotnet test --solution`、`dotnet publish`、MSI の `dotnet build`（wixproj）を実行する
- `changes` job（`dorny/paths-filter`）は、PR の情報を読むため `permissions` に
  `contents: read` と `pull-requests: read` を付ける。付けないと private リポジトリで
  `Resource not accessible by integration` で失敗する
- 各 job に `timeout-minutes` を付ける（目安は `changes`・`gate` が 5、`security`・`lint` が 10、`build` が 30）
- ワークフローのトップレベルに `concurrency`（古い run のキャンセル）を付ける
- private リポジトリでは、リポジトリ変数 `LINUX_RUNNER`・`WINDOWS_RUNNER` で self-hosted
  runner に切り替えられる。**ランナーを登録してから、両方の変数を設定する**
  （条件は [Runner Billing](https://github.com/y-marui/dev-charter/blob/full/topics/CI_POLICY.md#runner-billing) 参照）
- Dependabot（`.github/dependabot.yml`）は `nuget`・`dotnet-sdk`・`github-actions` の 3 つの ecosystem を設定する

```yaml
lint:
  name: Lint
  needs: changes
  if: needs.changes.outputs.code == 'true'
  # WINDOWS_RUNNER は private リポジトリでのみ設定する。fork の PR は常に hosted
  runs-on: ${{ vars.WINDOWS_RUNNER && !github.event.pull_request.head.repo.fork && vars.WINDOWS_RUNNER || 'windows-latest' }}
  timeout-minutes: 10
  permissions:
    contents: read
  steps:
    - uses: actions/checkout@v7
    - uses: actions/setup-dotnet@v6
      with:
        global-json-file: global.json
    - run: dotnet format <Name>.slnx --verify-no-changes
    - run: dotnet build <Name>.slnx -c Release --no-incremental

build:
  name: Build
  needs: [changes, security, lint]
  if: needs.changes.outputs.code == 'true'
  runs-on: ${{ vars.WINDOWS_RUNNER && !github.event.pull_request.head.repo.fork && vars.WINDOWS_RUNNER || 'windows-latest' }}
  timeout-minutes: 30
  permissions:
    contents: read
  steps:
    - uses: actions/checkout@v7
    - uses: actions/setup-dotnet@v6
      with:
        global-json-file: global.json
    - run: dotnet test --solution <Name>.slnx -c Release
    - run: dotnet publish src/<Name>.App -c Release -o publish
    # self-hosted の Windows runner では ICE 検証が動かないため、そのときだけ省く
    - run: dotnet build installer/<Name>.Installer.wixproj -c Release -p:PublishDir=${{ github.workspace }}\publish ${{ vars.WINDOWS_RUNNER && '-p:SuppressValidation=true' || '' }}
```

`gate` の `needs` は `[changes, security, lint, build]` にし、結果の検証ループも `lint` と
`build` だけにする（`gate` の `name` はワークフロー自身の `name` と同じにする）。
