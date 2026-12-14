---
description: "GitHub Repository Settings（full 版）の Sponsors (FUNDING.yml) 節を分離したファイル。テンプレートリポジトリとプロジェクトリポジトリでの FUNDING.yml の置き方・Sponsors の ON/OFF の統一値を定める。GITHUB_SETTINGS.md の分割ファイルで、Sponsors や FUNDING.yml を設定するときに読む"
read_when: "採用先リポジトリの Sponsors と FUNDING.yml を設定するとき"
---

# Sponsors (FUNDING.yml)

> GitHub Repository Settings（[GITHUB_SETTINGS.md](GITHUB_SETTINGS.md)）の「Sponsors (FUNDING.yml)」節を分離したファイル。

GitHub Sponsors の設定状態はリポジトリの種別（テンプレート / プロジェクト）によって異なる。**public/private の可視性は判定に関係しない**（private リポジトリでは Sponsor ボタン自体が外部に見えないが、設定値は同じ基準で ON にする）。

| リポジトリ種別 | Features: Sponsorships | `.github/FUNDING.yml` の状態 | Sponsor ボタン |
|---|---|---|---|
| テンプレートリポジトリ | OFF | `[USERNAME]` プレースホルダーのまま | 非表示（意図的） |
| プロジェクトリポジトリ（public/private 問わず） | ON | 実際のユーザー名に置換済み | public では表示される（private では非表示） |

## Template Repository

- `.github/FUNDING.yml` に `[USERNAME]` が残っている状態でよい
- Settings → Features → Sponsorships は OFF のまま（プロジェクト側で設定する）

## Project Repository

テンプレートからプロジェクトを作成した段階で、以下を両方実施する：

**1. GitHub リポジトリ設定で Sponsorships を有効化**

Settings → Features → Sponsorships にチェックを入れる。

> **注意（AI 向け）:** この設定は REST API の `PATCH repos/{owner}/{repo}` に `has_sponsorships` のような
> フィールドとして存在しない（`gh api -X PATCH ... -F has_sponsorships=true` は指定したこと自体は成功する
> ように見えるが値が反映されない silent no-op になる）。GraphQL の `updateRepository` mutation の
> `hasSponsorshipsEnabled` を使う。

```bash
REPO_ID=$(gh api graphql -f query='
  query($owner:String!, $name:String!) {
    repository(owner:$owner, name:$name) { id }
  }' -f owner={owner} -f name={repo} -q '.data.repository.id')

gh api graphql -f query='
  mutation($id:ID!) {
    updateRepository(input:{repositoryId:$id, hasSponsorshipsEnabled:true}) {
      repository { hasSponsorshipsEnabled }
    }
  }' -f id="$REPO_ID"
```

**2. FUNDING.yml のプレースホルダーを置換**

- [ ] `.github/FUNDING.yml` の `[USERNAME]` を実際の GitHub ユーザー名（および Buy Me a Coffee のユーザー名）に置き換えた
- [ ] リポジトリページの右カラムに「Sponsor」ボタンが表示されている

```yaml
# Before（テンプレート）
github: [USERNAME]
buy_me_a_coffee: [USERNAME]

# After（プロジェクト）
github: your-github-username
buy_me_a_coffee: your-buymeacoffee-username
```

**Settings の Sponsorships と FUNDING.yml の両方が必要。** どちらか片方だけでは Sponsor ボタンが表示されない。

FUNDING.yml の詳細は [MONETIZATION_POLICY.md](../MONETIZATION_POLICY.md) を参照。
