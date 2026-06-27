# 04. DBLink・文字コード

DBLink 接続トラブル + 文字コード変換 (JA16SJIS / AL32UTF8 等)。

| 項目 | 内容 |
|------|------|
| 対応バージョン | 10g R2 / 11g / 12c / 18c / 19c / 21c / 23c |
| 関連カテゴリ | [02_DataPump](02_DataPump.md) / [03_MaterializedView](03_MaterializedView.md) / [09_アプリ連携](09_アプリ連携.md) |

---

# DBLink

## ORA-02019 — リモート DB に対応する DBLink なし

| 項目 | 内容 |
|------|------|
| 原因 | DBLink 名のタイポ、DBLink が存在しない、スキーマ修飾が不正 |
| 確認 | `SELECT db_link, username, host FROM dba_db_links` |

---

## ORA-22992 — LOB 列の DBLink SELECT 不可

| 項目 | 内容 |
|------|------|
| 原因 | DBLink 経由で LOB 列を直接 SELECT しようとした |
| 対処 | リモート側にラッパービューを作成し、LOB を VARCHAR2 等に変換して SELECT |

```sql
-- リモート側
CREATE VIEW v_remote_lob AS
  SELECT id, SUBSTR(lob_col, 1, 4000) AS text_col FROM remote_table;

-- ローカル側
SELECT * FROM v_remote_lob@remote_link;
```

---

## ORA-12170 — DBLink 接続タイムアウト

| 項目 | 内容 |
|------|------|
| 原因 | ネットワーク経路断、リスナー停止、`tnsnames.ora` の接続先誤り |
| 確認 | `SELECT * FROM dual@リンク名` で疎通確認 |

---

## tnsnames.ora の変更反映

`tnsnames.ora` の変更は**再起動不要**。ただし以下は注意:

- 既存のセッションには反映されない (新規接続から有効)
- コネクションプール (JBoss 等) を使用しているアプリは**アプリ側の再起動**が必要

詳細は [09_アプリ連携](09_アプリ連携.md) を参照。

---

# 文字コード

## ORA-01756 — 引用符文字列の不正終端

| 項目 | 内容 |
|------|------|
| 状況 | `COMMENT ON TABLE` 実行時に ORA-01756 |
| 原因 | `NLS_LANG` と SQL ファイルの文字コードが不一致のため、クォート文字が壊れてパースエラー |
| 対処 | `NLS_LANG` を DB の文字コードに合わせてから実行。代替クォート構文 `q'[...]'` も有効 |

```bash
# NLS_LANG を DB の文字コードに合わせる
export NLS_LANG=JAPANESE_JAPAN.AL32UTF8

# SQL ファイルが SJIS の場合は変換してから実行
nkf -w comment.sql > comment_utf8.sql
sqlplus user/pass @comment_utf8.sql
```

```sql
-- 代替クォート構文 (シングルクォートが含まれる場合も有効)
COMMENT ON TABLE テーブル名 IS q'[正しいコメント]';
```

---

## ORA-12899 / ORA-02374 — JA16SJIS → AL32UTF8 移行時の桁あふれ

| 問題 | 内容 |
|------|------|
| ORA-12899 | `VARCHAR2(N BYTE)` 列で SJIS 2 バイト → UTF-8 3 バイトに膨れてカラム長超過 |
| ORA-02374 | 文字コード変換エラー (行スキップが発生) |
| 波ダッシュ問題 | `〜` (U+301C) と `～` (U+FF5E) の変換先が JA16SJIS と JA16SJISTILDE で異なる |

```sql
-- BYTE 指定の列を CHAR 指定に変更してから DATA_ONLY でインポート
ALTER TABLE 対象テーブル MODIFY (col1 VARCHAR2(10 CHAR));

-- BYTE 指定カラムの一括変換 SQL 生成
SELECT 'ALTER TABLE ' || table_name || ' MODIFY (' || column_name
       || ' VARCHAR2(' || char_length || ' CHAR));'
  FROM user_tab_columns
 WHERE data_type = 'VARCHAR2' AND char_used = 'B';

-- 波ダッシュ → 全角チルダの修正
UPDATE 対象テーブル
   SET col1 = REPLACE(col1, UNISTR('\301C'), UNISTR('\FF5E'));
COMMIT;
```

---

## 文字コード確認

```sql
-- DB キャラクタセット確認
SELECT parameter, value
  FROM nls_database_parameters
 WHERE parameter IN ('NLS_CHARACTERSET','NLS_NCHAR_CHARACTERSET');

-- セッションキャラクタセット確認
SELECT * FROM nls_session_parameters;

-- 3 層比較 (DB / インスタンス / セッション)
SELECT NVL(NVL(d.parameter, i.parameter), s.parameter) AS parameter,
       d.value AS db_value, i.value AS instance_value, s.value AS session_value
  FROM nls_database_parameters d
  FULL JOIN nls_instance_parameters i ON d.parameter = i.parameter
  FULL JOIN v$nls_parameters s ON NVL(d.parameter, i.parameter) = s.parameter
 ORDER BY 1;
```
