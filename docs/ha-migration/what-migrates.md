# 移すもの / 移さないもの

## 移す（bloom-studios 正本へ）

| 対象 | 理由 | 状態 |
|:--|:--|:--|
| AI 協働の作業場所 | HA サポート終了後の継続拠点 | 本リポで固定 |
| 事業・企画ドキュメント | Bloom の成果物 | OPENREC 系は別 PR `#1` に既存 |
| 移行インベントリ・運用メモ | 引き継ぎの正本 | `docs/ha-migration/` |
| エージェント向け入口（軽量） | HA 依存なしで動く指示 | ルート `AGENTS.md` |
| ローカル ERINYS / tasks / HANDOVER | Bloom の作業記憶 | **手元エクスポートが必要** → [export-checklist.md](./export-checklist.md) |
| Slack 等の会話アーカイブ | やり取りの実体 | 手動エクスポート |

## 移さない（公開 bloom-studios に載せない）

| 対象 | 理由 |
|:--|:--|
| HyperAION 本体ソース（`.agent/`、`framework/`、SPARQ 等） | Source Available + SPARQ 契約。公開リポへの再配布は不可と判断 |
| `LICENSE.json` 署名付きライセンスファイルの無断複製公開 | 契約資産。必要なら private 保管 |
| HA 配布のスキル・ルール一式のフォーク公開 | 派生物の外部配布に該当しうる |
| API キー・`.env.ha`・MCP 秘密情報 | 秘密情報 |

## グレー（契約確認後に private 保管を推奨）

| 対象 | 推奨 |
|:--|:--|
| HyperAION の private mirror（手元 clone） | SPARQ 契約の保管条項を確認したうえで、**private** な場所にアーカイブ |
| ERINYS DB（`~/.erinys/memory.db`） | Bloom 作業記憶としてエクスポート。HA ロジック自体は含めない |
| Obsidian vault 連携ノート | Bloom 側 vault へ移す |

## GitHub「やり取り」について

`HA-BS/HyperAION` の Issues / PRs は API 上 **0 件**。リポジトリ上の会話スレッドとしての移行対象は存在しない。実体はローカル記憶・Slack・Cursor エージェント履歴側にある。
