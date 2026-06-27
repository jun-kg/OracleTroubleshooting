# OracleTroubleshooting

Oracle Database のトラブルシューティング知見を集約した参照リポジトリ。
移行・性能・運用・リカバリ・アプリ連携のすべてのトラブル情報を 1 か所に集約し、SSOT (真実の単一情報源) として管理する。

| 項目 | 内容 |
|------|------|
| 対応バージョン | Oracle 10g R2 / 11g / 12c / 18c / 19c / 21c / 23c |
| 最終更新 | 2026-06-27 |

---

## 目次

| カテゴリ | ファイル | 主なエラー |
|---------|---------|-----------|
| 01. 接続・認証 | [docs/01_接続認証.md](docs/01_接続認証.md) | ORA-12154 / 01017 / 01034 / TNS-12541 / SP2-0306 |
| 02. Data Pump | [docs/02_DataPump.md](docs/02_DataPump.md) | ORA-39001 / 39002 / 39070 / 39083 / 39151 / 39170 / 39171 |
| 03. Materialized View | [docs/03_MaterializedView.md](docs/03_MaterializedView.md) | ORA-12008 / 12018 / 03113 / 07445 + ロール権限失効 |
| 04. DBLink・文字コード | [docs/04_DBLink_文字コード.md](docs/04_DBLink_文字コード.md) | ORA-02019 / 22992 / 12170 / 01756 / 12899 / 02374 |
| 05. 表領域・アーカイブログ | [docs/05_表領域_アーカイブログ.md](docs/05_表領域_アーカイブログ.md) | ORA-01652 / 01653 / 01688 / 00257 / 29339 |
| 06. 権限・ロール | [docs/06_権限_ロール.md](docs/06_権限_ロール.md) | ORA-01031 + RESOURCE ロール 11g 問題 |
| 07. インスタンス・リカバリ | [docs/07_インスタンス_リカバリ.md](docs/07_インスタンス_リカバリ.md) | ORA-01034 / 10873 + Flashback Query 実例 |
| 08. パフォーマンス | [docs/08_パフォーマンス.md](docs/08_パフォーマンス.md) | ORA-01000 (cursor) / open_cursors チューニング |
| 09. アプリ連携 | [docs/09_アプリ連携.md](docs/09_アプリ連携.md) | ORA-14551 (JPA/JBoss) / tnsnames 反映 |
| 10. バージョン互換 | [docs/10_バージョン互換.md](docs/10_バージョン互換.md) | 10g→11g/19c/21c/23c 移行時の挙動差分 |
| Tools: DBMigrator | [docs/tools/dbmigrator.md](docs/tools/dbmigrator.md) | placeholder 未置換 / build_package.sh / BUG-0024〜0032 |

---

## エラーコード クイックリファレンス

| エラーコード | 意味 | 該当ファイル |
|------------|------|-------------|
| ORA-00257 | archiver stuck / FRA 満杯 | 05_表領域_アーカイブログ.md |
| ORA-00942 | table or view does not exist | 01_接続認証.md / 03_MaterializedView.md |
| ORA-01000 | maximum open cursors exceeded | 08_パフォーマンス.md |
| ORA-01017 | invalid username/password | 01_接続認証.md |
| ORA-01031 | insufficient privileges | 03_MaterializedView.md / 06_権限_ロール.md |
| ORA-01034 | ORACLE not available | 07_インスタンス_リカバリ.md |
| ORA-01652 | TEMP 表領域枯渇 | 05_表領域_アーカイブログ.md |
| ORA-01653/01688 | データ表領域拡張失敗 | 05_表領域_アーカイブログ.md |
| ORA-01756 | quoted string not properly terminated | 04_DBLink_文字コード.md |
| ORA-02019 | DBLink 接続不可 | 04_DBLink_文字コード.md |
| ORA-03113/07445 | MV refresh SIGSEGV (11g 既知バグ) | 03_MaterializedView.md |
| ORA-10873 | バックアップモード取り残し | 07_インスタンス_リカバリ.md |
| ORA-12008/12018 | MV リフレッシュ経路エラー | 03_MaterializedView.md |
| ORA-12154 | TNS could not resolve | 01_接続認証.md |
| ORA-12170 | DBLink 接続タイムアウト | 04_DBLink_文字コード.md |
| ORA-12899/02374 | JA16SJIS→AL32UTF8 文字桁あふれ | 04_DBLink_文字コード.md |
| ORA-14551 | クエリコンテキスト内 DML 不可 | 09_アプリ連携.md |
| ORA-22992 | LOB 列の DBLink SELECT 不可 | 04_DBLink_文字コード.md |
| ORA-29339 | 表領域ブロックサイズ不一致 | 05_表領域_アーカイブログ.md |
| ORA-39001/02/70/87 | Data Pump 起動失敗 | 02_DataPump.md |
| ORA-39015/39170/39171 | Data Pump 文字コード/スキーマ/TEMP | 02_DataPump.md |
| ORA-39083/39126 | Data Pump ワーカーエラー | 02_DataPump.md |

---

## 関連プロジェクト

- [DBMigrator](https://github.com/jun-kg/DBMigrator) — Oracle 移行ツール (本リポジトリを submodule として参照)
- [DBMigratorDoc](https://github.com/jun-kg/DBMigratorDoc) — 移行仕様参照リポジトリ
- [DbDesignDocGen](https://github.com/jun-kg/DbDesignDocGen) — Oracle DB 設計書自動生成ツール
- [shared-guidelines](https://github.com/jun-kg/shared-guidelines) — 全社共通ガイドライン

## ライセンス

このプロジェクトは MIT ライセンスの下で公開されています。
