# Claude Code プロジェクト設定

## 基本言語

- **プロジェクト言語**: 日本語
- **コミットコメント**: 日本語
- **ドキュメント**: 日本語

## プロジェクト目的

Oracle Database のトラブルシューティング知見を集約した SSOT (真実の単一情報源)。
DBMigrator / 他 Oracle プロジェクトから submodule として参照される。

## ドキュメント追加ルール

1. **対応バージョン明記**: 各 ORA エラーの章には対応バージョン (10g R2 / 11g / 12c / 18c / 19c / 21c / 23c) を必ず記載
2. **症状 → 原因 → 対処** の構成: 3 段階で記述
3. **SQL/コード例**: 実行可能な形で記載 (省略不可)
4. **既知バグ言及**: 「Oracle XX の特定パッチレベル既知バグ」など明示
5. **クロスリファレンス**: 関連カテゴリへのリンクを追加 (`[03_MV](03_MaterializedView.md)` 形式)

## カテゴリ分類

```
docs/
├── 01_接続認証.md             # TNS / Listener / 認証
├── 02_DataPump.md             # expdp/impdp 全般 + ベストプラクティス
├── 03_MaterializedView.md     # MV refresh / 権限 / atomic_refresh
├── 04_DBLink_文字コード.md    # DBLink + Charset
├── 05_表領域_アーカイブログ.md # Tablespace + Archivelog
├── 06_権限_ロール.md          # 権限管理 + RESOURCE ロール
├── 07_インスタンス_リカバリ.md # Startup + Flashback + RMAN
├── 08_パフォーマンス.md       # Cursor / SQL Tuning
├── 09_アプリ連携.md           # JPA/JBoss/JDBC
├── 10_バージョン互換.md       # 10g→11g/19c/21c/23c 差分
└── tools/
    └── dbmigrator.md          # DBMigrator 固有
```

## 新規ORA エラーコード追加時

1. 該当カテゴリのファイルに節を追加
2. README.md の「エラーコード クイックリファレンス」表に追加
3. 関連する他カテゴリにもクロスリファレンス追加

## 共有ガイドライン

[shared-guidelines](https://github.com/jun-kg/shared-guidelines) を参照 (将来 submodule 化)。

## コミットメッセージ

```
docs(<category>): <概要>

<詳細>

Co-Authored-By: Claude Opus 4.7 (1M context) <noreply@anthropic.com>
```

## 関連リンク

- [GitHub Repository](https://github.com/jun-kg/OracleTroubleshooting)
- [Issues](https://github.com/jun-kg/OracleTroubleshooting/issues)
- [DBMigrator (利用元)](https://github.com/jun-kg/DBMigrator)
