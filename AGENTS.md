# AGENTS.md — Bloom Studios

Bloom Studios の AI 協働入口。旧 HyperAION（`HA-BS/HyperAION`）拠点からの移行後の正本は本リポジトリ。

## 目的

事業企画・調査・ドキュメント・横断メモをここに残す。ゲーム実装の本体は `bloom-studios-game` 配下の各リポ。

## 原則

1. 不可逆操作（強制 push、秘密のコミット、契約文面の外部送付）は事前確認
2. 事実・推計・意見を混ぜない。不明なら調べてから断言する
3. 決定はチャットではなく `docs/` に残す
4. 公開リポに秘密・第三者ライセンス対象の丸コピーを置かない
5. 日本語は前置きを短くし、結論から書く

## ディレクトリ

| パス | 用途 |
|:--|:--|
| `docs/ha-migration/` | HyperAION からの移行記録 |
| `docs/openrec-casual-games/` | OPENREC カジュアルゲーム事業（PR #1 ブランチ） |
| `docs/` | その他の事業・企画ドキュメント |

## HyperAION について

- サポート: 2026-11 終了予定
- ライセンス期限: 2027-01-10（`SPARQ3-BLOOM-2026-001`）
- HyperAION フレームワーク本体は本リポに含めない（再配布制約）
- 詳細: `docs/ha-migration/`

## 出力

新規の調査・企画は `docs/<slug>/` にまとめ、PR でレビューする。
