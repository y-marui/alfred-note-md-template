---
description: "docs/ 配下の各ファイル（architecture.md・maintenance.md など）の書式。AI が全件探索せずに必要な情報へ届くよう、各ファイルの見出し・表・記載項目を定める。DOCS_STRUCTURE.md の分割ファイルで、docs/ のファイルを新設・書き直すときに読む"
read_when: "docs/ 配下の architecture.md などの書式を決める・確認するとき"
---

# docs/ File Format Specification

> Docs Structure（[DOCS_STRUCTURE.md](DOCS_STRUCTURE.md)）の「Format Specification」節を分離したファイル。

各ファイルのフォーマットを統一することで、AI が全件探索せずに必要な情報に直接アクセスできる。

## docs/architecture.md

```markdown
# Architecture

## Overview
<!-- プロジェクト全体像を3行以内で記述 -->

## Entry Points
- `パス/ファイル` — 説明

## Directory Structure
| ディレクトリ | 役割 |
|---|---|
| `src/` | ... |

## Key Dependencies
| ライブラリ / モジュール | 用途 |
|---|---|
| `requests` | HTTP クライアント |
```

- Overview は3行以内
- ファイルレベルの詳細は記載しない（依存関係は LSP・grep 等でコードから直接調べる。[DOCS_STRUCTURE.md](DOCS_STRUCTURE.md) の「File-Level Dependencies」参照）
- 主要な依存のみ列挙し、全依存を網羅しない
