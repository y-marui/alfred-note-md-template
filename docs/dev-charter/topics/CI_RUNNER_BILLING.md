---
description: "private リポジトリでの GitHub-hosted runner の課金（分単位切り上げ、OS ごとの単価差）と、それを踏まえたランナー選定・self-hosted の使い分け・課金ブロック時の扱いを定める。CI_POLICY.md の分割ファイルで、runs-on やランナー変数を決めるときに読む"
---

# Runner Billing

> CI Policy（[CI_POLICY.md](CI_POLICY.md)）の「Runner Billing」節を分離したファイル。

private リポジトリでは、GitHub-hosted runner の実行時間が課金対象になり、**各 job の実行時間は
分単位に切り上げられる**。単価は OS で大きく異なる。現行の公式ドキュメント
（[Actions minute multipliers / runner pricing](https://docs.github.com/en/billing/reference/actions-minute-multipliers)、
確認日 2026-10-01）は倍率ではなく分単価で示しており、Linux 標準ランナーが約 $0.006/分、
macOS が約 $0.062/分で、macOS は実質 **約 10 倍**になる。単価は変わりうるため、設計判断の
たびに公式ページで確認する。public リポジトリの標準ランナーと self-hosted runner は無料。

job の実行時間が短くても、macOS では切り上げの影響が大きい。ある Swift アプリのテンプレートでの
実測では、Lint（13 秒）が macOS では 1 分分（Linux 換算 10 分）として課金されていた。
Actions UI の実行時間だけを見ると、この差は見えない。

**macOS ランナーの利用を最小化する指針：**

- **Linux で動く job は Linux で動かす。** SwiftLint は公式コンテナ（`ghcr.io/realm/swiftlint`）
  を使えば Linux で動く。移す前に、Linux と macOS で同じ結果（検査ファイル数・違反数）になる
  ことを確認する。コンテナの entrypoint は `swiftlint` なので、`docker run ... image
  swiftlint --strict` のようにコマンド名を重ねない（`image --strict` と書く）
- **macOS の job は、安価な job が通ってから始める。** macOS の job の `needs` に
  `security` と `lint`（Linux）を含め、失敗する PR で macOS を起動しない
- **macOS の job は 1 本にまとめてよい。** 各 job の切り上げと起動・checkout の重複を避けるため、
  Swift/Xcode では `test` と `build` を 1 つの job（`name: Build & Test`）にまとめてよい
  （標準の job 名 `Test`・`Build` の例外）。効果はリポジトリによって 0〜1 分で、最大の削減は
  Lint を Linux へ移すこと。Ruleset に登録するのは `gate`（ワークフローの `name`）だけなので、
  この統合で Ruleset の変更は不要
- **PR ごとの macOS 実行をやめる（`workflow_dispatch` のみ、マージ時のみ等）ことは標準にしない。**
  `gate` を必須チェックにしている場合、macOS を PR で走らせないとビルド破損を PR の時点で検知
  できない。許容する場合は、リスクと復旧手順を記録した上で、リポジトリ単位で判断する
- **ドキュメントのみ・dev-charter 配布ファイルのみの変更では macOS を起動しない**
  （[Cost Optimization (Path Filtering)](CI_PATH_FILTERING.md) 参照）

**self-hosted macOS runner（任意）：** 自前の Mac を runner にすると、macOS の job は課金されない。
Docker コンテナの中で macOS は動かないため、Mac にネイティブで runner を導入する
（Linux 用の Docker runner とは別物）。導入する場合の条件：

- **private リポジトリだけに登録する。** public では fork の PR が runner 上で任意のコードを実行できる
- **新規の private リポジトリを作るたびに、リポジトリ変数を設定する**
  （`gh variable set MACOS_RUNNER --body <ラベル> -R <owner>/<repo>`）。設定漏れは
  GitHub-hosted の macOS で課金され続け、CI の動作確認では気づきにくい
  （実例: 設定漏れの 1 リポジトリだけが macOS 課金の大半を占めた）。
  public リポジトリには設定しない
- `runs-on` はリポジトリ変数で切り替える。変数を設定しなければ GitHub-hosted に戻る。
  fork の PR は常に GitHub-hosted にする：

  ```yaml
  runs-on: ${{ vars.MACOS_RUNNER && !github.event.pull_request.head.repo.fork && vars.MACOS_RUNNER || 'macos-latest' }}
  ```

- runner は専用の macOS ユーザー（管理者権限なし）で動かし、CI に署名鍵やシークレットを渡さない
  （Swift の CI は署名なしビルドのため不要）
- 同じラベルの runner を複数の Mac に登録すると、空いている方に自動で割り当てられる。runner が
  すべて停止していると job は待機のままになり、GitHub-hosted には自動で落ちない。
  その場合は変数を外す
- hosted の `macos-latest` の既定の Xcode に合わせて、runner の環境変数 `DEVELOPER_DIR` で Xcode を
  固定する。OS と Xcode が hosted と違うと、結果が食い違う（実例: Swift 6.3 の SwiftPM は `swift test`
  で `.xcstrings` を `.lproj` にコンパイルせず、`.lproj` を前提にするテストが Xcode 26.6 で失敗し、
  Xcode 27 で成功した）。両方の Xcode で通るように書くか、hosted と同じ Xcode に揃える
- runner ユーザーは Homebrew に書き込めない（`brew install` が `... is not writable` を出す）。
  ツールは事前に入れておき、CI は `command -v <tool> >/dev/null || brew install <tool>` の形にする
  （hosted でも同じ動作になる）
- **private の SwiftPM 依存**（`ssh://git@github.com/<owner>/<repo>.git`）を持つ場合、runner ユーザーに
  読み取り専用のデプロイキーと、GitHub のホスト鍵を入れた `known_hosts` が要る。ない場合、
  `swift package resolve` が `Host key verification failed` で失敗する。デプロイキーは 1 つの
  リポジトリにしか登録できないため、依存先ごとに別の鍵を作る。鍵は runner ユーザーのホームに置くので、
  その Mac のすべての runner（依存を使う側のすべてのリポジトリ）から使える。
  デプロイキーを hosted には渡さないため、**この依存を持つリポジトリは self-hosted 専用**になる
  （hosted に戻すには、デプロイキーを Secrets に置いて ssh-agent で解決する別の設定が要る）
- 複数のリポジトリが同時にビルドすると、1 台の Mac の負荷が上がり、各 job が遅くなる
  （課金は発生しない）。更新 PR を複数のアプリに一斉にマージするときに起きやすい
- 課金ブロック中は Linux の job も起動しないため、self-hosted は課金ブロックの恒久対策にならない
  （[Bypass Actor](CI_BRANCH_PROTECTION.md#bypass-actor-repository-admin) 参照）

**self-hosted Linux runner（任意）：** private リポジトリの Linux job（`security`・`changes`・`lint`・
`gate` 等）は、各 job が分単位に切り上げられるため、リポジトリと PR が増えると無料枠
（GitHub Pro は月 3,000 分）を超える。自前の PC（Docker）に runner を置いて逃がせる。
macOS 版と同じ条件に加えて、次を守る：

- 変数名は `LINUX_RUNNER`（値は runner のラベル）。**private リポジトリだけ**に設定し、public には設定しない：

  ```yaml
  runs-on: ${{ vars.LINUX_RUNNER && !github.event.pull_request.head.repo.fork && vars.LINUX_RUNNER || 'ubuntu-latest' }}
  ```

- 個人アカウントのリポジトリでは runner はリポジトリ単位でしか登録できないため、対象リポジトリごとに
  runner（コンテナ）を 1 つ登録する。登録済みのホスト・リポジトリは、変数を設定する前に必ず確認する
  （runner のないリポジトリに変数だけ設定すると、job が待機のままになる）
- runner のイメージには、hosted の `ubuntu-latest` が持つツールのうち CI が使うもの（git、gh、curl、jq、
  python3・pip・uv、node、go・gitleaks、shellcheck、zip、SwiftLint 等）を入れる。docker が要る step は、
  ホストのソケットをマウントせず、イメージ側のツールで置き換えるか DinD にする
- `pull_request_target` で特権トークンを使う job（assign 等）と、OIDC を使う release job は
  self-hosted に載せず、hosted のままにする
- runner が止まると job は待機のままになり、hosted には自動で落ちない（必須チェックが pending のままに
  なる。待機は最長 24 時間で、`timeout-minutes` は開始後の実行時間にしか効かない）。その場合は変数を
  外す。実行中に固まった job が runner を占有し続けないよう、また hosted でも固まった job に分単位の
  課金を続けさせないよう、中断しても問題ない job（`changes`・`gate`・`security`・`lint`・`build`・`test`
  等）には runner の種類を問わず `timeout-minutes` を付ける。目安は、`changes`・`gate` が 5、
  `security`・`lint` が 10、`build`・`test` が 30（実測の最長の 3〜5 倍を上限に調整する）。
  途中で止めると中途半端な状態が残る release・publish 系の job には付けない。
  再利用ワークフローを呼ぶ job（`uses:`）には job 単位の `timeout-minutes` を付けられないため、
  呼ばれる側のワークフローで付ける
- 再利用ワークフロー `check-charter.yml` は `runner` 入力で runs-on を受け取る（既定は `ubuntu-latest`）

**self-hosted runner のキャッシュ・容量・並列度：** runner のローカルディスクは job をまたいで残る
（コンテナの永続ボリュームに `~/.cache` 相当を置く）。hosted 向けの定番設定をそのまま使うと、ローカルに
同じものがあるのにリモートへ数 GB を保存・復元するだけになり、`Post Run` のキャッシュ保存が実処理より
長くなる（実測：uv のキャッシュ約 2.9 GB の保存に 1 job あたり 6〜11 分）。

- **キャッシュは runs-on と同じ条件で切り替える：** self-hosted ではローカルの永続キャッシュ（uv、
  npm/pnpm、pip、Cargo、Gradle、NuGet、SwiftPM、pre-commit 等）を直接使い、リモートへの保存・復元は
  無効にする。hosted（public リポジトリ、fork PR、`LINUX_RUNNER` 未設定）では有効のままにする。
  `runs-on` の条件式から `!( ... )` で導くと、変数の設定だけで両方が正しく切り替わる：

  ```yaml
  - uses: astral-sh/setup-uv@vX.Y.Z
    with:
      enable-cache: ${{ !(vars.LINUX_RUNNER && !github.event.pull_request.head.repo.fork) }}
  ```

  対象は `setup-uv` の `enable-cache` のほか、`actions/setup-node` の `cache:`、`Swatinem/rust-cache`、
  `actions/cache`、Docker の `cache-to: type=gha` 等、リモートへ保存する設定すべて。ツールの既定が
  自動で切り替わる場合も、明示して揃える（読み手が runner の種類で挙動が変わると推測しなくて済む）
- **ローカルキャッシュは増え続ける：** 特にディスクの小さい runner（Raspberry Pi 等）では、job の末尾で
  掃除する。self-hosted のときだけ実行し、失敗時も走らせる：

  ```yaml
  - name: Prune local uv cache
    if: ${{ always() && vars.LINUX_RUNNER && !github.event.pull_request.head.repo.fork }}
    run: uv cache prune --ci
  ```

  掃除用のコマンドがないツール（pre-commit、Playwright、toolcache 等）は、runner 側の定期掃除で
  上限を決める。空き容量は runner の登録時に確認する
- **同一 runner 上の並列 job はキャッシュを共有する：** uv は排他ロックするので共有してよい。
  ただし、キャッシュ内に実行ファイルを展開するツール（pre-commit が入れる shellcheck 等）は、同時に
  更新すると `Text file busy` で失敗することがある。その場合は失敗した job を再実行する。繰り返すなら、
  そのツールを runner のイメージに入れて `language: system` にする
- **言語バージョンの matrix：** uv のキャッシュはホイールのタグ単位で共有できるが、インタープリタ本体
  の既定の置き場所（`~/.local/share/uv/python`）はコンテナの書き込み層にあり、キャッシュ用の永続
  ボリュームの外になる。コンテナごとに別のコピーを持ち、イメージ更新でコンテナを作り直すたびに
  取得し直す。runner のイメージで `UV_PYTHON_INSTALL_DIR` を永続ボリューム内（例:
  `<キャッシュのマウント先>/uv-python`）に向けると、同じホストの全コンテナで 1 つを共有でき、
  作り直しても残る（3.11〜3.14 の取得が 6.6 秒から 1.1 秒に短縮、約 400MB。デスクトップでの実測）。
  Raspberry Pi の runner では、イメージが `UV_PYTHON_INSTALL_DIR=/runner/.cache/uv-python` を設定済みで、
  `/runner/.cache` は共有ボリューム `ar-cache` にマウントされており、永続を確認した。matrix で
  その版を初めて使う run は `uv sync` が 150〜170 秒かかり、2 回目以降は 6〜9 秒に下がる
  runner は 1 台あたり同時に 1 job なので、matrix の要素数 × 実行時間が、runner が空いていなければ
  そのまま待ち時間になる。private リポジトリでは、サポート範囲を満たす最小の matrix にする
- **runner の台数と性能差：** runner が少ないと、job が runner を占有する時間（キャッシュ保存を含む）が
  そのまま後続 job の待ち時間になる。runner ごとに性能が違う（Raspberry Pi は x86 の PC の 2 倍以上遅い
  ことがある）ので、`timeout-minutes` は最も遅い runner の実測で決める。重い job が遅い runner に
  偏る場合は、重い job 用のラベルを分けるか、その job だけ hosted に戻す
- **止まっている runner は異常とは限らない：** アイドルの runner を止め、job が溜まったら起動する運用
  では、オフラインは通常の状態。待機が長いときは、起動の仕組みが動いているかを確認する

**self-hosted Windows runner（任意）：** .NET の WinForms/WPF のように Windows でしかビルドできないスタック
（`net8.0-windows` 等）は、`lint`・`build` が Windows job になる。Linux runner に載せられないため、
課金ブロックや無料枠の超過の影響を受け続ける。自前の Windows PC にネイティブの runner を置いて逃がせる。
Linux 版と同じ条件に加えて、次を守る：

- 変数名は `WINDOWS_RUNNER`（値は runner のラベル）。**private リポジトリだけ**に設定し、public には設定しない。
  式は `LINUX_RUNNER` と同じ形にする：

  ```yaml
  runs-on: ${{ vars.WINDOWS_RUNNER && !github.event.pull_request.head.repo.fork && vars.WINDOWS_RUNNER || 'windows-latest' }}
  ```

- **Docker ではなくネイティブにする。** Windows コンテナは Windows ネイティブのコンテナエンジンが要り、
  Linux コンテナ（WSL2 上の Docker 等）の runner とは同居できない。コンテナの OS ビルドをホストに
  合わせる必要もあり、イメージも大きい。runner は専用の標準ユーザー（管理者権限なし）の
  Windows サービスとして動かし、展開先は MAX_PATH を避ける短い絶対パスにして、その ACL は
  runner ユーザー・管理者・SYSTEM だけにする
- 同じホストに他 OS の runner（Linux コンテナ等）を置く場合、**runner 名を同名にしない**
  （`config` の `--replace` が、同名の別 runner を置き換えてしまう）
- `actions/setup-dotnet` は、既定で共有の `C:\Program Files\dotnet` にインストールしようとして、
  標準ユーザーでは失敗する。runner の `.env` で `DOTNET_INSTALL_DIR` を runner 専用のディレクトリに
  向ける。変更は runner の再起動後に有効になる
- runner のサービス名は、長いと切り詰められる。名前ではなく、サービスの実行ファイルのパスで特定する
- 標準ユーザーの runner は、Windows Installer サービスに触れない。MSI を作る job（WiX 等）は、検証（ICE）が
  `WIX0217` で失敗するので、self-hosted のときだけ検証を省く（`-p:SuppressValidation=true`）。
  hosted の runner とローカルでは検証する
- release job（タグの push で GitHub Releases に添付する）が `gh` を使う場合は、`gh` もシステム全体の PATH に入れる
- `git` と `dotnet`（SDK）は、システム全体の PATH に入れておく（サービスが見られるように、
  ユーザー単位ではなくマシン単位でインストールする）
- 課金ブロック中は hosted の Linux job も起動しない。self-hosted で逃がすには、Linux と Windows の
  **両方**の job を self-hosted に載せる。片方だけでは、`gate` が失敗したままになる
