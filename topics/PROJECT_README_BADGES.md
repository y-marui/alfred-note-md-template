---
description: "プロジェクトの README に置くバッジの書式。ライセンス・CI・dev-charter の各バッジの配置順と、プロジェクトのライセンス別・言語別の記述例を定める。PROJECT_README_GUIDELINES.md の分割ファイルで、README にバッジを追加・更新するときに読む"
read_when: "プロジェクトの README にバッジを追加・更新するとき"
---

# Project README Badge Format

> Project README Guidelines（[PROJECT_README_GUIDELINES.md](PROJECT_README_GUIDELINES.md)）の「7. Badge Format」節を分離したファイル。

バッジは**言語宣言の直後**（§1 位置 3）に、**ライセンス → CI → dev-charter** の順で配置する。

**ライセンスバッジ（プロジェクトの実際のライセンスに対応する行を使用）:**

| ライセンス | バッジ |
|---|---|
| MIT | `[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)` |
| All Rights Reserved | `[![License: All Rights Reserved](https://img.shields.io/badge/License-All%20Rights%20Reserved-red.svg)](LICENSE)` |
| AGPL v3 | `[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](LICENSE)` |
| GPL v3 | `[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)` |
| LGPL v3 | `[![License: LGPL v3](https://img.shields.io/badge/License-LGPL_v3-blue.svg)](LICENSE)` |
| CC BY 4.0 | `[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)` |
| CC BY-SA 4.0 | `[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](LICENSE)` |
| CC BY-ND 4.0 | `[![License: CC BY-ND 4.0](https://img.shields.io/badge/License-CC%20BY--ND%204.0-lightgrey.svg)](LICENSE)` |
| CC BY-NC-SA 4.0 | `[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](LICENSE)` |
| CC BY-NC-ND 4.0 | `[![License: CC BY-NC-ND 4.0](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey.svg)](LICENSE)` |

ライセンスバッジのリンク先は常にリポジトリルートの `LICENSE` ファイル。テンプレートと異なるライセンスを選択した場合はバッジも変更すること。

**CI バッジ:**

```
[![CI](https://github.com/{user}/{repo}/actions/workflows/{workflow}.yml/badge.svg)](https://github.com/{user}/{repo}/actions/workflows/{workflow}.yml)
```

⚠️ テンプレートから作成した場合、CI バッジの URL はテンプレートリポジトリを指したままになる。**このプロジェクト固有の `{user}` / `{repo}` / `{workflow}` に必ず更新すること。**

**dev-charter バッジ（dev-charter を導入済みの場合）:**

```
[![Charter Check](https://github.com/{user}/{repo}/actions/workflows/dev-charter-check.yml/badge.svg)](https://github.com/{user}/{repo}/actions/workflows/dev-charter-check.yml)
```

`{user}` / `{repo}` をこのプロジェクトのリポジトリ情報に置き換える。

**サポートバッジ（すべてのプロジェクト。public / private を問わない）:**

dev-charter バッジの後に、GitHub Sponsors と Buy Me a Coffee のバッジを追加する。
サポートセクションは README に設けず、バッジで代替する。
バッジの URL は `.github/FUNDING.yml` の設定と一致させること（[MONETIZATION_POLICY.md](../MONETIZATION_POLICY.md) 参照）。

```
[![GitHub Sponsors](https://img.shields.io/github/sponsors/[USERNAME]?style=social)](https://github.com/sponsors/[USERNAME])
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-donate-yellow.svg)](https://www.buymeacoffee.com/[BMC_USERNAME])
```

`[USERNAME]` を GitHub ユーザー名、`[BMC_USERNAME]` を Buy Me a Coffee のユーザー名に置き換える（`~/.identity/accounts.yaml` 参照）。

---
