# DBMigrator 固有トラブルシューティング

[DBMigrator](https://github.com/jun-kg/DBMigrator) (Oracle 移行ツール) のスクリプト固有エラーと対処。

| 項目 | 内容 |
|------|------|
| 対応バージョン | DBMigrator v1.0.x 〜 v1.3.x |
| 関連カテゴリ | [01_接続認証](../01_接続認証.md) / [02_DataPump](../02_DataPump.md) / [10_バージョン互換](../10_バージョン互換.md) |

---

## placeholder 未置換エラー (F-1 / Redmine #2947)

### 状況
配布パッケージ実行時、生成 SQL に `<SCHEMA_PASSWORD_FOR_SCHEMA_NAME>` のような placeholder が残り、ORA-00911 (invalid character) または `ORA-01918` (user does not exist) が発生。

### 原因
配布前の `substitute_placeholders.sh` の対話入力をスキップした、または `--non-interactive` モードで未置換のまま実行。

### 対処

```bash
# 配布物展開後、必ず置換を実行
cd DBMigrator-v1.3.6/
./scripts/utils/substitute_placeholders.sh

# 置換漏れ検出
grep -r '<SCHEMA_PASSWORD_FOR_' scripts/ output/
grep -r '<.*_PLACEHOLDER>' scripts/ output/
```

### 関連 BUG
- BUG-0024 〜 0027 (10g→11g 移行時の placeholder 不整合)

---

## build_package.sh の失敗

### よくあるエラー

| エラー | 原因 | 対処 |
|--------|------|------|
| `tar: removing leading '/' from member names` | 絶対パス指定 | 相対パスで実行 (`cd $PROJECT_ROOT`) |
| `sha256sum: command not found` | macOS で `shasum` を使うべき | `release/build_release.sh` を環境別に確認 |
| placeholder 化テンプレートが反映されない | テンプレート未コピー | `scripts/utils/templates/` の存在確認 |

```bash
# 正しい実行方法
cd /home/typho/src/oracle/DBMigrator
./release/build_release.sh 1.3.6

# 生成物確認
ls -lh release/DBMigrator-v1.3.6.tar.gz*
sha256sum -c release/DBMigrator-v1.3.6.tar.gz.sha256
```

---

## 移行スクリプト個別エラー (BUG-0024 〜 0032)

### BUG-0024: SET ECHO ON + IDENTIFIED BY 同居
- **問題**: 生成 SQL に `SET ECHO ON` が残り、`IDENTIFIED BY` 文がログ出力される
- **対処**: Redmine #2947 (F-1) で placeholder 化済。最新版で解消
- **詳細**: [DBMigrator scripts/compliance/check_session_drift.sh](https://github.com/jun-kg/DBMigrator/blob/main/scripts/compliance/check_session_drift.sh) D-2 検査

### BUG-0025: 12c+ Unified Audit 環境で V$OPTION 未参照
- **問題**: 移行先が Unified Audit Only 環境でも Traditional Audit 生成
- **対処**: Redmine #2965 (G-1) で V$OPTION 判定追加。最新版で自動切替

### BUG-0026: CDB$ROOT ガード欠落
- **問題**: 12c+ CDB 環境で CDB$ROOT に対して PDB 用 DDL 実行
- **対処**: Redmine #2949 (F-3) で PL/SQL ガード追加

### BUG-0027: 21c+ DBMS_JOB 廃止対応
- **問題**: 21c で DBMS_JOB が廃止予定のため将来非互換
- **対処**: Redmine #2966 (G-2) で `DBMS_DB_VERSION.VERSION >= 21` 時に DBMS_SCHEDULER 自動変換

### BUG-0028 〜 0032: Data Pump 使用方法関連
- 各種 expdp/impdp パラメータ既定値の見直し
- 詳細は [02_DataPump.md](../02_DataPump.md) の各 ORA-39xxx 節を参照

---

## 移行スクリプト実行時の環境変数エラー

### `command not found: oracle`

```bash
# .bash_profile に追加
export ORACLE_HOME=/u01/app/oracle/product/19c/dbhome_1
export ORACLE_SID=ORCL
export PATH=$ORACLE_HOME/bin:$PATH
export LD_LIBRARY_PATH=$ORACLE_HOME/lib
```

### `Permission denied`

```bash
chmod +x scripts/source/*.sh scripts/source/generate/*.sh
chmod +x scripts/target/*.sh scripts/target/execute/*.sh
chmod +x release/*.sh
```

### `bash: $'\r': command not found` (CRLF 改行コード)

Windows でファイル編集して LF→CRLF になった場合:

```bash
dos2unix scripts/source/*.sh
# または
sed -i 's/\r$//' scripts/source/*.sh
```

---

## ログファイル関連トラブル

### ログが出力されない / 見つからない

```bash
# デフォルトのログディレクトリ
ls -la $PROJECT_ROOT/logs/

# logger.sh の出力先確認
grep "LOG_DIR" config/env_settings.sh

# 実行時のログレベル上げ
export LOG_LEVEL=DEBUG
./scripts/source/00_pre_check.sh
```

---

## Docker 試験環境トラブル

### `migration_test_tgt_18c` / `_19c` コンテナが見つからない

```bash
# 起動
./docker/setup_migration_test_env.sh up 11g-18c
./docker/setup_migration_test_env.sh up 11g-19c

# 状態確認
docker ps -a | grep migration_test_tgt
```

詳細は [DBMigrator/docker/](https://github.com/jun-kg/DBMigrator/tree/main/docker/) を参照。

---

## 一般的 Oracle トラブルへの参照

| 状況 | 参照先 |
|------|--------|
| TNS/接続全般 | [01_接続認証](../01_接続認証.md) |
| Data Pump | [02_DataPump](../02_DataPump.md) |
| MView refresh 失敗 | [03_MaterializedView](../03_MaterializedView.md) |
| 文字コード | [04_DBLink_文字コード](../04_DBLink_文字コード.md) |
| 表領域容量 | [05_表領域_アーカイブログ](../05_表領域_アーカイブログ.md) |
| 権限 / RESOURCE ロール | [06_権限_ロール](../06_権限_ロール.md) |
| バージョン互換 | [10_バージョン互換](../10_バージョン互換.md) |
