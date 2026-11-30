# ローカル資産エクスポートチェックリスト

Cloud Agent からは HyperAION の clone も ERINYS DB も取れない。**手元マシンで実行**する。

## 1. HyperAION 作業ディレクトリ

手元の HyperAION clone を特定する（例: `~/HyperAION`）。

```bash
# 個人データ（gitignored 想定）の有無
ls -la tasks/ 2>/dev/null
ls -la outputs/ 2>/dev/null
ls -la .mcp.json .env 2>/dev/null
test -f tasks/todo.md && echo "todo.md exists"
test -f tasks/lessons.md && echo "lessons.md exists"
test -f tasks/HANDOVER.md && echo "HANDOVER.md exists"
```

退避先例（private）:

```text
~/bloom-archive/ha-local-YYYYMMDD/
  tasks/
  outputs/
  mcp.json.sanitized   # 秘密を消した設定控え
  notes/
```

公開の `bloom-studios` には秘密・ライセンス対象コードを置かない。業務メモだけ必要なら `docs/` へ手動で選別コミットする。

## 2. ERINYS 記憶

```bash
# 典型パス
ls -la ~/.erinys/memory.db

# HyperAION 同梱 CLI がある場合（手元 clone 内）
python3 .agent/scripts/erinys_cli.py health --project HyperAION --json
# Obsidian 向けエクスポートがある場合
python3 .agent/scripts/export_erinys_to_obsidian.py
```

退避:

```text
~/bloom-archive/erinys-YYYYMMDD/
  memory.db
  export/   # markdown / json があれば
```

## 3. Slack `#hyperaion` と関連スレッド

サポート終了前に:

1. `#hyperaion` の重要スレッドをエクスポート（Slack 公式 export または手動コピー）
2. 決定事項だけを `docs/ha-migration/decisions/` に要約して残す（この PR では空ディレクトリのみ用意）

## 4. MCP / 環境変数

```bash
# 秘密はコピーしない。キー名の一覧だけ残す
grep -E '^[A-Z_]+=' ~/.env.ha | cut -d= -f1 > ~/bloom-archive/env-keys.txt
```

bloom-studios の Cursor Cloud では必要なシークレットを Cursor Secrets 側で再登録する。

## 5. Cursor エージェント履歴

既に bloom-studios 上にあるもの:

| エージェント | URL | 内容 |
|:--|:--|:--|
| OPENRECカジュアルゲーム事業 | https://cursor.com/agents/bc-a970375a-6f82-4da9-baae-b2c9bcc2d0e1 | OPENREC 企画 P0 クローズ + PPTX |
| 本移行 | https://cursor.com/agents/bc-e85d675f-b0d8-46c4-8f1d-90076f8e8013 | HA→bloom 移行 |

HyperAION リポ紐付けの Cloud Agent は、この環境スコープでは検出されなかった。手元 Cursor / Claude Code / Codex のチャット履歴は各ツールのエクスポート手段で退避する。

## 完了判定

- [ ] `tasks/` / `lessons` / `HANDOVER` を private アーカイブへコピーした
- [ ] ERINYS DB（または markdown export）を退避した
- [ ] Slack 重要決定を要約した
- [ ] `~/.env.ha` のキー名一覧を残し、秘密本体はコピーしていない
- [ ] HyperAION 本体を **公開** bloom-studios に push していないことを確認した
