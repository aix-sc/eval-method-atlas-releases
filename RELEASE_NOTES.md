## v0.2.0（全件）

- 公開データを全件に差し替え：判定済み 67,125 本（CORE A* の 18 会場、2024〜2026、一覧 76,102 本の 88.2%）
- `papers.jsonl.gz`：論文ごとのすべてのラベルの確率と判定を追加
- `PROVENANCE.json`：判定の条件（モデル・閾値・問い）と抽出の記録
- Claude Desktop の拡張機能 `eval-method-atlas.mcpb`（データ同梱）と CLI `eval-method-atlas.mjs` を v0.2.0 に更新

判定は TypeSafe Jev による自動の判定で、誤りを含みえます。ラベルの精度は点検中です。データは CC BY 4.0、コードは MIT。
