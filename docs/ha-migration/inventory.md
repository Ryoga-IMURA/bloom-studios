# HyperAION 棚卸し（2026-11-30 時点）

出典: GitHub API 経由の読み取り（`HA-BS/HyperAION`）。この Cloud Agent 環境からは clone 不可（push 権限なし / `gh` トークンでは Repository not found）。

## リポジトリメタ

| 項目 | 値 |
|:--|:--|
| full_name | `HA-BS/HyperAION` |
| visibility | private |
| description | HyperAION - Bloom Studios Instance |
| default_branch | main |
| language | Python |
| open_issues | 0 |
| open/closed Issues（API） | 0 件 |
| open/closed PRs（API） | 0 件 |
| Discussions | 無効 |
| 最終 push | 2026-11-30 00:01:45Z（東京 09:01） |
| 最新コミット | `dist sync: license → bloom (2026-11-30)` by hepodo |
| 権限（Cursor 接続） | pull のみ（admin/push なし） |

## 配布ツリー概要

約 984 path。トップレベル構成:

| パス | 役割 |
|:--|:--|
| `AGENTS.md` / `CLAUDE.md` | AI tool 入口 |
| `.agent/` | rules / workflows / scripts |
| `framework/` | SPARQ・skills・license 正本 |
| `SPARQ` | → `framework/sparq` の symlink |
| `docs/` | QUICKSTART / ops manual 等 |
| `setup.sh` | 初期セットアップ |
| `.env.ha.template` / `.mcp.json.template` | 設定テンプレ |

Bloom 固有の業務データ（`tasks/`、`outputs/`、OPENREC 文書など）は **配布ツリー内に存在しない**。個人データは配布対象外・ローカル側に分離されている設計。

## ライセンス

`framework/license/LICENSE.json`:

```json
{
  "licensee": "Bloom",
  "license_id": "SPARQ3-BLOOM-2026-001",
  "product": "SPARQ 3 + HA Agent Configuration",
  "tier": "standard",
  "issued": "2026-11-30",
  "expires": "2027-01-10",
  "features": ["sparq3_core", "ha_agents", "full_support", "custom_roles"]
}
```

ルート `LICENSE` は Source Available。商用・再配布・フォークの外部配布は書面許諾が必要。既存ライセンシーは個別 SPARQ License Agreement が優先（本文は本リポに未収録）。

## サポート導線（旧）

operations-manual 記載:

| 内容 | 連絡先 |
|:--|:--|
| ライセンス更新 | 提供元（管理者） |
| バグ報告 | GitHub Issues |
| 使い方の質問 | Slack `#hyperaion` |

サポート終了後は上記を期待しない。ライセンス期限までの利用可否は契約書を正とする。

## コミット履歴の傾向

`hepodo` による `dist sync: main → bloom` が連続。Bloom 向け配布の同期履歴であり、Bloom 側の Issue/PR 履歴ではない。
