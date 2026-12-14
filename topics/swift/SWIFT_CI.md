---
description: "Swift アプリの CI の構成。CI_POLICY の job 構成に従う Swift 固有の点として、macOS ランナーの課金を抑える設計、lint（SwiftLint の公式コンテナ）、test と build をまとめた macOS job、経路フィルタ、XcodeGen の導入、署名なしビルド、private リポジトリのランナー変数を定める。SWIFT_DEV_ENV.md の分割ファイルで、Swift の ci.yml を書くときに読む"
read_when: "Swift プロジェクトの .github/workflows/ci.yml を新設・変更するとき"
---

# Swift CI Integration

> Swift Development Environment（[SWIFT_DEV_ENV.md](SWIFT_DEV_ENV.md)）の「CI Integration」節を分離したファイル。

`CI_POLICY.md` の job 構成に従いつつ、以下の点は他スタックと異なる。macOS ランナーは Linux の
実質約 10 倍の単価で、job ごとに分単位で切り上げて課金されるため、macOS で動かす処理は
最小限にする（[Runner Billing](https://github.com/y-marui/dev-charter/blob/full/topics/CI_POLICY.md#runner-billing) 参照）:

- `lint` は `ubuntu-latest` で、SwiftLint の公式コンテナ（`ghcr.io/realm/swiftlint`）を使って
  実行する。Linux と macOS で同じ結果になることは、導入時に確認済み（検査ファイル数・違反数が
  一致）。コンテナの entrypoint は `swiftlint` なので、`swiftlint` を引数に重ねない
- `test` と `build` は 1 つの macOS job（`Build & Test`）にまとめる。`Packages/Core` は
  SwiftUI・SwiftData 等の Apple フレームワークに依存するため、Linux ではテストできない。
  この job は `security`・`lint` の成功後に始める（失敗する PR で macOS を起動しない）
- ドキュメントのみ・dev-charter 配布ファイルのみの変更で `lint`/`build` を skip できるよう、
  `changes` job（`dorny/paths-filter`）で Markdown・`docs/**`・dev-charter 配布ファイル等を
  除外し、`code` フラグが `true` のときだけ後続 job を実行する
- XcodeGen は Homebrew でインストールする（バージョンを pin しない）。導入済みなら `brew` を呼ばない（self-hosted runner のユーザーは Homebrew に書き込めない）
- 署名なしビルドで検証する（`CODE_SIGN_IDENTITY=""` / `CODE_SIGNING_REQUIRED=NO` /
  `CODE_SIGNING_ALLOWED=NO`）。配布用の署名付きビルドは CI では行わない
- private リポジトリでは、リポジトリ変数 `MACOS_RUNNER` で self-hosted macOS runner に
  切り替えられる。**新規リポジトリのセットアップ時に忘れず設定する**（未設定だと
  `macos-latest` で動き、macOS 分が課金される）（条件は [Runner Billing](https://github.com/y-marui/dev-charter/blob/full/topics/CI_POLICY.md#runner-billing) 参照）

```yaml
lint:
  name: Lint
  needs: changes
  if: needs.changes.outputs.code == 'true'
  runs-on: ${{ vars.LINUX_RUNNER && !github.event.pull_request.head.repo.fork && vars.LINUX_RUNNER || 'ubuntu-latest' }}
  steps:
    - uses: actions/checkout@v7
    - name: Run SwiftLint
      # self-hosted runner のイメージには swiftlint を入れ、docker を使わない
      # （hosted に戻ったときは公式コンテナで同じ検査をする）
      run: |
        if command -v swiftlint >/dev/null; then
          swiftlint --strict
        else
          docker run --rm -v "$PWD":/work -w /work \
            ghcr.io/realm/swiftlint:latest --strict
        fi

build:
  name: Build & Test
  needs: [changes, security, lint]
  if: needs.changes.outputs.code == 'true'
  # MACOS_RUNNER は private リポジトリでのみ設定する。fork の PR は常に hosted
  runs-on: ${{ vars.MACOS_RUNNER && !github.event.pull_request.head.repo.fork && vars.MACOS_RUNNER || 'macos-latest' }}
  env:
    SCHEME: MyApp
  steps:
    - uses: actions/checkout@v7
    - name: Resolve packages (Core)
      run: swift package resolve
      working-directory: Packages/Core
    - name: Run Core unit tests
      run: swift test
      working-directory: Packages/Core
    - name: Install XcodeGen
      run: command -v xcodegen >/dev/null || brew install xcodegen
    - name: Generate Xcode project
      run: xcodegen generate
    - name: Build
      run: |
        xcodebuild \
          -project "$SCHEME.xcodeproj" \
          -scheme "$SCHEME" \
          -destination "platform=macOS" \
          -derivedDataPath build \
          CODE_SIGN_IDENTITY="" \
          CODE_SIGNING_REQUIRED=NO \
          CODE_SIGNING_ALLOWED=NO \
          SWIFT_STRICT_CONCURRENCY=complete \
          build
```

`gate` の `needs` は `[changes, security, lint, build]` にし、結果の検証ループも `lint` と
`build` だけにする。

iOS ターゲット（Widget Extension を含む）を追加した場合は、上記 `build` job とは
別に `-destination "generic/platform=iOS Simulator"` を使う iOS 向けビルド job を
追加する。
