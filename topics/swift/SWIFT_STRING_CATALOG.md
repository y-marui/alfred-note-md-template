---
description: "Swift アプリの String Catalog（Localizable.xcstrings）の運用。置き場所と defaultLocalization、文言キーの命名規則、補間キーの書き方、既存キーを改名するときの手順を定める。SWIFT_LOCALIZATION.md の分割ファイルで、文言キーを追加・改名するときに読む"
read_when: "Swift アプリの文言キーを追加・改名するとき、または String Catalog を設定するとき"
---

# Swift String Catalog

> Swift Localization（[SWIFT_LOCALIZATION.md](SWIFT_LOCALIZATION.md)）の「String Catalog」節を分離したファイル。

- 文言は Xcode の String Catalog（`Localizable.xcstrings`）で管理する。Swift Package のリソースとして
  `Packages/Core/Sources/Core/Resources/` に置く
- `Package.swift` に `defaultLocalization` と `resources: [.process("Resources")]` を指定する。`defaultLocalization` の値は、
  アプリの `project.yml` の `developmentLanguage`（Xcode の development region）と同じにする。
  値は [LOCALIZATION_POLICY.md](../../LOCALIZATION_POLICY.md) の開発言語に従う（クローズドなら `ja`、公開 OSS なら `en`）
- カタログは対応言語の 7 言語すべてで揃える。ポルトガル語の言語キーは `pt`（`pt-BR` などの地域付きにしない）
- アプリが対応言語の一部しか翻訳していない場合は、翻訳を追加するか、選択肢を実際の対応言語に絞るかを決める。
  選べるのに翻訳がない言語を残さない

## Key Naming Convention

文言のキーは `<スコープ>.<内容>` のドット区切りにする。文言そのものをキーにしない。

~~~text
common.retry        → 再試行
common.error.title  → エラー
settings.language.title   → 言語
settings.language.system  → システム設定
~~~

文言を変えてもキーが変わらず、翻訳の対応づけが壊れない。スコープは機能名・画面名・共通（`common`）などで切る。
複数の機能で使う文言（OK、キャンセル、削除など）は `common.*` に置き、単位は `unit.*` のようにまとめる。

## Interpolated Keys

SwiftUI は補間つきの `Text("score \(n)")` から、`score %lld` のようなキーを自動で作る。補間を含む文言は、
次のどちらかに統一する。

- キーを補間なしのドット区切りにし、値に書式指定子（`%@`・`%lld`）を持たせる。`String(localized: "key", defaultValue: "...\(x)")`
  や `String(format: localizedString("key"), x)` で引く。ビュー外でも使える
- 自動生成されるキーの形（`key %lld`）を保つ。コードの補間リテラルとカタログのキーが一致していないと、
  翻訳が当たらず英語（開発言語）のまま表示されるので、置き換え後に一致を確認する

## Renaming Existing Keys

文言そのものをキーにしている既存アプリを移行するときは、次の点に注意する。

- カタログのキーと、コードのリテラルを同じ対応表で一括して変える。対応表はカタログから生成し、
  適用後に「コードのキーがカタログにあるか」「カタログのキーが使われているか」をスクリプトで確認する
- JSON の整形を変えない（Xcode の書式を保つ）。変えるとキー以外の差分が膨らむ
- 英語の語（`Goal`・`Date`・`kg` など）がキーのときは、データ層の識別子（SwiftData のストア名、集計の系列名、
  単位の文字列）と同じリテラルが他の用途にも現れる。リテラルの全置換はせず、`Text(`・`Button(`・`String(localized:`
  などローカライズ用の呼び出しの文脈に限る。`String` 型で受ける箇所に置き換えると、キーがそのまま表示される
- 型で文言と分かるもの（`LocalizedStringResource` を返す enum、App Intents の `title:`）は、文脈の判定では
  拾えないので、ファイル単位で対象にして目視で確認する
- カタログに無かった文言（日本語や英語が固定で表示されていたもの）が見つかったら、キーと全言語の訳を追加する
- 対応表による一括置換では、コードとカタログの対応が合っているかをビルドが抽出するキーで確認する。
  `xcodebuild ... SWIFT_EMIT_LOC_STRINGS=YES build` が出力する `*.stringsdata` のキーを集め、「コードのキーがカタログにある」
  「カタログのキーがコードから抽出される」を突き合わせる（macOS と iOS の両方をビルドする）
- 抽出されないカタログのキーは、`String` 型の引数を経由している（`LabeledContent(title)`・`Text(title)` に `String` を渡している）可能性がある。
  `String` は翻訳されず verbatim 表示になるため、キーを変えた後は英語の原文ではなくキーがそのまま画面に出る。
  引数の型を `LocalizedStringKey` にする（意図して `localizedString` で引く箇所は除く）
- 補間を含む文言（`Text("Years: \(n)")`）のカタログのキーは、整数なら `%lld`、文字列なら `%@`、`specifier:` つきなら
  `%.1f` のように、コードの引数の型から作られる。型が違うと一致せず、翻訳が当たらない。ドット区切りにするときは
  `duration.years %lld` のように、キーの後ろに書式指定子を残す
