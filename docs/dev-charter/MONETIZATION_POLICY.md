---
description: "収益化の方針。課金収益への期待は最小限とし、独自の課金システムは原則禁止とする。プラットフォーム別の方式（App Store は機能を制限しない無料提供とサポート購入のお願い（購入するとメッセージが非表示）、その他は Buy Me a Coffee）、FUNDING.yml、Buy Me a Coffee の実装、収益化計画の記録先（MONETIZATION.md）を定める。収益化を検討・実装するときに読む"
---

# Monetization Policy

## Basic Policy

作成するツールは自分の必要性に基づいて決定しており、マーケティング主導ではない。
需要の有無は不明なため、**課金収益への期待は最小限にとどめる**。

独自の課金システムはメンテナンスコストとセキュリティリスクを伴うため、**原則禁止**。
既存の信頼されたプラットフォームを使用すること。

## Platform-Specific Policy

Open/Closed を問わず、プラットフォームに応じて以下の方式を選択する。

| プラットフォーム | 方式 |
|---|---|
| Apple App Store（Swift: macOS / iOS） | 当面は課金で機能を制限せず、サポート購入（アプリ内課金）をお願いする（「Apple App Store Policy」参照） |
| Chrome 拡張 | Buy Me a Coffee |
| Alfred workflow | Buy Me a Coffee |
| Web app / site | Buy Me a Coffee ＋ 可能なら広告 |
| Python library / app | Buy Me a Coffee |

## Apple App Store Policy

Swift で開発し、Apple App Store で配布する macOS・iOS アプリには以下を基本方針として適用する。

### Free Use and Support Requests

- 当面は課金で機能を制限しない。開発中のため、すべての機能を無料で利用できるものとする
- Sublime Text のように、気に入った利用者に時々サポートしてもらう形とする
- 一定期間ごと（目安: 初回起動から 14 日後、以後 30 日ごと）に、閉じられるメッセージを表示してサポートをお願いする
  - メッセージには、将来、広告や機能制限を導入する可能性があることを含める
  - 設定画面にも同じ文言とサポート購入（後述）を置く
- サポート購入の実効は、サポートのメッセージを表示しなくなることとする。サポートした利用者には、メッセージを表示しない
  - 将来、広告を導入する場合も、サポートした利用者には広告を表示しない（予定）。メッセージと広告の非表示は同じ仕組みで一貫させる
  - 機能の解放（機能制限の解除）はしない

### Support Purchase

サポート購入はアプリ内課金とし、次の 3 種類を用意する。

| 購入方式 | 価格 |
|---|---|
| 月間サブスクリプション | 基準価格（月額） |
| 年間サブスクリプション | 基準価格の 10 か月分 |
| 買い切り | 基準価格の 12 か月分 |

月間サブスクリプションの価格を基準価格とする（月額:年額:買い切り = 1:10:12）。

### Cross-Platform Purchase

- macOS 版と iOS 版は同一購入に含める
- いずれか一方で購入した利用者は、もう一方でも購入を復元して同じ状態（サポート済み）にする
- 月間・年間サブスクリプションと買い切りのすべてで、macOS・iOS 間の購入状態を共有する

### App Store Review Notes

- アプリ内から開発者への支援は、App Store の規約上アプリ内課金にする。外部の決済・寄付リンク（Buy Me a Coffee、GitHub Sponsors 等）へアプリ内から誘導しない
- 購入には、メッセージ（将来は広告）が表示されなくなる実効があるが、その価値は小さい。機能を解放しないサブスクリプションは、審査で指摘される可能性がある。指摘された場合は、サブスクリプションを外して買い切りだけにする

### Future Changes

将来、広告や機能制限を導入する場合は、先にこの方針を改訂する。
導入前にユーザーへ告知することを含める。

## GitHub Projects

GitHub 上のすべてのプロジェクトは、public / private および Open/Closed にかかわらず、プラットフォーム別の方式に加えて **GitHub Sponsors** を追加する。

### .github/FUNDING.yml

GitHub Sponsors を有効化するために `.github/FUNDING.yml` を作成する。

```yaml
github: [USERNAME]
buy_me_a_coffee: [USERNAME]
```

`[USERNAME]` はプロジェクト作成時に GitHub ユーザー名（および Buy Me a Coffee のユーザー名）に置き換えること。`github` フィールドに設定することでリポジトリページに「Sponsor」ボタンが表示される。

## Buy Me a Coffee Implementation

### Wording

```
役に立ったらサポートしてもらえると嬉しいです[コーヒーの絵文字]
```

`[コーヒーの絵文字]` はプロジェクトの性質に応じた非ユニコード絵文字（SF Symbols / Material Symbols等）に置き換えること。

### Button (Standard)

サイズはデフォルト値を維持し、特別な事情がない限り変更しない。

```html
<a href="https://www.buymeacoffee.com/y.marui" target="_blank">
  <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png"
       alt="Buy Me A Coffee"
       style="height: 60px !important;width: 217px !important;">
</a>
```

### Widget (Optional)

ページに常駐させる場合に使用可。

```html
<script data-name="BMC-Widget" data-cfasync="false"
  src="https://cdnjs.buymeacoffee.com/1.0.0/widget.prod.min.js"
  data-id="y.marui"
  data-description="Support me on Buy me a coffee!"
  data-message=""
  data-color="#FF813F"
  data-position="Right"
  data-x_margin="18"
  data-y_margin="18"></script>
```

## Monetization Plan Record

市場調査等に基づいてマネタイズを本格的に検討する場合は、以下のルールに従う。

1. **各プロジェクトのリポジトリに `MONETIZATION.md` を作成する**
   - 対象プラットフォーム・収益モデル・価格設定・実施時期などを記載する

2. **`AI_CONTEXT.md` にその概要を記載する**
   - AI がセッションをまたいでマネタイズ方針を把握できるようにする
   - 詳細は `MONETIZATION.md` を参照する旨を記載するにとどめる
