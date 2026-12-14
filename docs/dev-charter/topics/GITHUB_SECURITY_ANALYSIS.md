---
description: "GitHub Repository Settings の Security & Analysis 節を分離したファイル。Dependabot alerts・Dependabot security updates・Secret scanning と Push protection・Private vulnerability reporting の有効化方針と設定手順を定める。GITHUB_SETTINGS.md の分割ファイルで、リポジトリのセキュリティ設定を適用するときに読む"
read_when: "採用先リポジトリの Security & Analysis（Dependabot alerts・Secret scanning・PVR）を設定するとき"
---

# Security & Analysis

> GitHub Repository Settings（[GITHUB_SETTINGS.md](GITHUB_SETTINGS.md)）の「Security & Analysis」節を分離したファイル。

**確認場所:** GitHub リポジトリ → Settings → Security & analysis

## Dependabot Alerts

**設定値: ON**

脆弱性のある依存パッケージを検出して通知する。パブリック・プライベートリポジトリ問わず無料。

```bash
gh api -X PUT repos/{owner}/{repo}/vulnerability-alerts
```

## Dependabot Security Updates

**設定値: ON**

Dependabot が脆弱性を検出したとき、修正 PR を自動作成する。

```bash
gh api -X PUT repos/{owner}/{repo}/automated-security-fixes
```

## Secret Scanning & Push Protection

**設定値: ON**

コミット・コードにシークレット（API キー等）が含まれていないか検出する。Push protection は push 時点でブロックする。

```bash
gh api -X PATCH repos/{owner}/{repo} \
  -f 'security_and_analysis[secret_scanning][status]=enabled' \
  -f 'security_and_analysis[secret_scanning_push_protection][status]=enabled'
```

> **注意:** プライベートリポジトリでの secret scanning は GitHub Advanced Security が必要（有料）。パブリックリポジトリは無料で使用できる。
> 有効化できないプライベートリポジトリ（API が "not available" を返す場合）は既知の制約として許容し、pre-commit の gitleaks と CI のセキュリティスキャンで補う。

## Private Vulnerability Reporting

**設定値: 公開リポジトリは ON（private は対象外）**

外部の発見者が、脆弱性を公開 Issue に書かず、非公開でメンテナーに報告できるようにする。リポジトリの `SECURITY.md`（[GITHUB_CONTRIBUTING.md](https://github.com/y-marui/dev-charter/blob/full/topics/GITHUB_CONTRIBUTING.md) の「SECURITY.md」）の文面が、報告フォームの上に表示される。

PVR は公開リポジトリ専用の機能で、private リポジトリでは使えない。private では `SECURITY.md` を置くだけにする。テンプレートから生成したリポジトリには、この設定はコピーされない。公開リポジトリを生成するたびに有効化する。

```bash
gh api -X PUT repos/{owner}/{repo}/private-vulnerability-reporting
```
