# 02. Data Pump (expdp / impdp)

Oracle Data Pump (expdp/impdp) のエラーと運用ベストプラクティス。

| 項目 | 内容 |
|------|------|
| 対応バージョン | 10g R2 / 11g / 12c / 18c / 19c / 21c / 23c |
| 関連カテゴリ | [03_MaterializedView](03_MaterializedView.md) / [05_表領域_アーカイブログ](05_表領域_アーカイブログ.md) / [04_DBLink_文字コード](04_DBLink_文字コード.md) |

---

## ORA-39002 / ORA-39070 / ORA-39087 — expdp 起動失敗

| 項目 | 内容 |
|------|------|
| 状況 | expdp 起動失敗 (10.2.0.1 / RHEL 5.3 実例) |
| 真因 | バージョン制約ではなく **DIRECTORY オブジェクトの権限問題** |
| 対処 | `DBA_DIRECTORIES` で存在確認 → `DBA_TAB_PRIVS` で READ/WRITE 確認 → GRANT |

```sql
SELECT directory_name, directory_path FROM dba_directories WHERE directory_name = 'EXP_DIR';
SELECT * FROM dba_tab_privs WHERE table_name = 'EXP_DIR';
GRANT READ, WRITE ON DIRECTORY EXP_DIR TO system;
```

---

## ORA-39001 / ORA-39170 — 引数値・スキーマ指定ミス

| エラー | 原因 | 対処 |
|--------|------|------|
| ORA-39001 | DIRECTORY 不備・WRITE 権限不足 | DIRECTORY 設定確認 |
| ORA-39170 | 指定スキーマ不存在・**大文字小文字ミス** | スキーマ名は必ず大文字、`REMAP_SCHEMA` も同様 |

---

## ORA-31655 — 対象オブジェクトなし

| 項目 | 内容 |
|------|------|
| 原因 | スキーマ/テーブル不存在、INCLUDE/EXCLUDE で全除外、大文字小文字不一致 |
| 備考 | インポート先にテーブルがない場合はこのエラーにならない (自動作成される)。**ダンプ側に指定オブジェクトがない場合に発生** |

---

## ORA-31684 — オブジェクト既存

```bash
impdp system/pass DIRECTORY=imp_dir DUMPFILE=export.dmp \
  SCHEMAS=SCHEMA1 TABLE_EXISTS_ACTION=SKIP   # または REPLACE
```

---

## ORA-39083 / ORA-39126 — ワーカーエラー

| 項目 | 内容 |
|------|------|
| 原因 | 個別オブジェクトの DDL 実行失敗 (型・権限・表領域不足など) |
| 対処 | ログの `ORA-39083` 直後の SQL を確認し、個別に対処 |

---

## ORA-39171 — TEMP 表領域枯渇

```sql
ALTER TABLESPACE TEMP ADD TEMPFILE '/u01/app/oracle/oradata/temp02.dbf' SIZE 2G AUTOEXTEND ON;
```

詳細は [05_表領域_アーカイブログ](05_表領域_アーカイブログ.md) を参照。

---

## ORA-39015 — 文字コード不一致

```sql
SELECT parameter, value FROM nls_database_parameters WHERE parameter = 'NLS_CHARACTERSET';
```

詳細は [04_DBLink_文字コード](04_DBLink_文字コード.md) を参照。

---

## ORA-39151 — オブジェクト置換不可

| 原因 | 対処 |
|------|------|
| DDL 含むインポートで既存オブジェクトを上書きしようとしたが許可されていない | `CONTENT=DATA_ONLY` でデータのみインポート、または事前に削除 |

---

## ORA-39212 — メタデータ転送エラー (DBLink 経由)

DBLink 経由の Network Mode export で発生。リモート側の権限不足が主因。リモート側で:

```sql
GRANT EXP_FULL_DATABASE TO リモートユーザー;
```

---

## ORA-39213 — Metadata processing is not available

通常 ORA-39083 と併発。Dump ファイルが Oracle バージョン不整合または破損の可能性。

```bash
# バージョン確認
impdp system/pass DIRECTORY=imp_dir DUMPFILE=export.dmp SQLFILE=check.sql NOLOGFILE=Y
```

**別の主因: XDB 未インストール / メタデータ用 XSL スタイルシート未ロード**。
Data Pump のメタデータ処理は XDB(スタイルシート)に依存する。XE や軽量イメージで
XDB を含まない場合、expdp/impdp のメタデータ操作が **ORA-39213** で失敗する
(DATA_ONLY すら expdp のマスターテーブル生成でメタデータを使うため不可)。

```sql
-- スタイルシート再ロード(ファイルが存在すれば復旧)
EXEC SYS.DBMS_METADATA_UTIL.LOAD_STYLESHEETS;
-- XDB 登録確認 (無ければメタデータ Data Pump 不可)
SELECT comp_id, status FROM dba_registry WHERE comp_id='XDB';
-- ORA-31609: error loading file "kuaqtab.xsl" が出る = XSL ファイルもイメージに無い
```

> **Docker テスト環境の注意**: `gvenzl/oracle-xe:*-slim` は XDB を除去しているため
> Data Pump のメタデータが動かない。DBMigrator の移行/検証には **完全版イメージ**
> (`gvenzl/oracle-xe:11` 等) を使うこと。

---

## ORA-39002 (空 EXCLUDE/INCLUDE パス) — 11.2 でジョブ中止

`impdp ... EXCLUDE=<path>` / `INCLUDE=<path>` に **dump 内で0件の object path** を
指定すると、**Oracle 11.2 では ORA-39168(警告)ではなく ORA-39002(致命)でジョブ中止**する
(12c 以降は警告に留まり中止しない)。

例: `EXCLUDE=INDEX,REF_CONSTRAINT,TRIGGER,STATISTICS` で、対象スキーマに独立索引や
収集済み統計が無いと INDEX/STATISTICS パスが0件 → 11.2 で ORA-39002。

| 状況 | 対処 |
|------|------|
| 移行先 11.2 | 存在する object path のみを EXCLUDE/INCLUDE に指定する |
| DBMigrator phased | `06_import_data.sh` が「空パスを自動除去して再試行」で自己修復 (BUG-0052) |

---

## ORA-39094 — Parallel execution not supported in this database edition

`PARALLEL>1` は **Enterprise Edition 専用**。Express(XE)/Standard(SE) 移行先で
`impdp/expdp PARALLEL=N (N>1)` を指定すると本エラーでジョブ失敗。

| 対処 | 内容 |
|------|------|
| 手動 | `PARALLEL=1` を指定 |
| DBMigrator | `06_import_data.sh` が ORA-39094 検出時に PARALLEL=1 へ縮退して再試行 (BUG-0054) |

---

## ORA-00439 — feature not enabled: Dump File Encryption

Data Pump のダンプ暗号化 (`ENCRYPTION`/`ENCRYPTION_PASSWORD`) は
**Enterprise Edition + Advanced Security Option 専用**。XE/SE では本エラーで expdp が失敗する。

| 対処 | 内容 |
|------|------|
| XE/SE | 暗号化を使わない (`DATAPUMP_ENCRYPTION=false`)。ネットワーク/ディスク層で別途保護 |
| 要暗号化 | EE + Advanced Security Option を用意する |

---

## ORA-39039 — Multi-schema 接続権限不足

通常 `EXP_FULL_DATABASE` / `IMP_FULL_DATABASE` ロールが必要。

```sql
GRANT EXP_FULL_DATABASE, IMP_FULL_DATABASE TO system;
```

---

## ORA-39079 — リモート Data Pump ジョブ管理権限

```sql
GRANT DATAPUMP_EXP_FULL_DATABASE TO リモートユーザー;
```

---

# Data Pump 運用ベストプラクティス

## NLS_LANG の事前設定

```bash
# expdp/impdp 実行前に必ず設定 (DB の文字コードに合わせる)
export NLS_LANG=JAPANESE_JAPAN.AL32UTF8
# DB が JA16SJIS の場合
export NLS_LANG=JAPANESE_JAPAN.JA16SJIS
```

---

## SQL*Plus 表示設定 (比較・確認作業向け)

```sql
SET PAGESIZE 50000
SET LINESIZE 1000
SET TRIMSPOOL ON
SET TAB OFF
SET WRAP OFF
-- CSV 風にする場合
SET COLSEP ','
SET HEADSEP OFF
-- DBMS_METADATA で DDL を取得する場合
SET LONG 1000000
SET LONGCHUNKSIZE 1000000
SET FEEDBACK OFF
```

---

## 進捗モニタリング

```sql
-- Data Pump ジョブ状態
SELECT job_name, state, degree, attached_sessions
  FROM dba_datapump_jobs
 WHERE state != 'NOT RUNNING';

-- LONG_OPS で処理進捗確認
SELECT sid, serial#, opname, sofar, totalwork,
       ROUND(sofar/totalwork*100, 1) AS pct_done,
       elapsed_seconds, time_remaining
  FROM v$session_longops
 WHERE totalwork > 0 AND sofar < totalwork;
```

---

## parfile 利用 (長いオプション管理)

```bash
cat > /tmp/exp_param.par << 'EOF'
DIRECTORY=EXP_DIR
DUMPFILE=export_%U.dmp
LOGFILE=export.log
SCHEMAS=SCHEMA1
PARALLEL=4
EOF

expdp system/pass PARFILE=/tmp/exp_param.par
```

---

## REMAP_SCHEMA / REMAP_TABLESPACE

```bash
# スキーマ名・表領域変更してインポート
impdp system/pass DIRECTORY=imp_dir DUMPFILE=export.dmp \
  REMAP_SCHEMA=OLD_SCHEMA:NEW_SCHEMA \
  REMAP_TABLESPACE=OLD_TBS:NEW_TBS

# データのみインポート (DDL は手動作成済みの場合)
impdp system/pass DIRECTORY=imp_dir DUMPFILE=export.dmp \
  SCHEMAS=SCHEMA1 CONTENT=DATA_ONLY
```

---

## 移行確認チェックリスト

| 観点 | 確認 SQL |
|------|---------|
| INVALID オブジェクト | `SELECT owner, object_type, object_name FROM dba_objects WHERE status = 'INVALID'` |
| オブジェクト数比較 | `SELECT object_type, COUNT(*) FROM dba_objects WHERE owner='SCHEMA' GROUP BY object_type` |
| 主要テーブル件数 | `SELECT COUNT(*) FROM スキーマ.テーブル名` |
| MV リフレッシュ状態 | `SELECT mview_name, staleness, last_refresh_date FROM dba_mviews WHERE owner='SCHEMA'` |
| DBLink 疎通 | `SELECT * FROM dual@リンク名` |
| 無効オブジェクト再コンパイル | `@?/rdbms/admin/utlrp.sql` (全インスタンス・全スキーマ対象) |

---

## 関連

- DBMigrator 固有の Data Pump ラッパー: [tools/dbmigrator.md](tools/dbmigrator.md)
- DBLink 経由の export/import エラー: [04_DBLink_文字コード](04_DBLink_文字コード.md)
- 表領域容量関連: [05_表領域_アーカイブログ](05_表領域_アーカイブログ.md)
