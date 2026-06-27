# 03. Materialized View (MView)

MView リフレッシュ・権限・性能トラブルの集約。

| 項目 | 内容 |
|------|------|
| 対応バージョン | 10g R2 / 11g / 12c / 18c / 19c / 21c / 23c |
| 関連カテゴリ | [02_DataPump](02_DataPump.md) / [04_DBLink_文字コード](04_DBLink_文字コード.md) / [06_権限_ロール](06_権限_ロール.md) |

---

## ★最重要★ ORA-12008 → ORA-00942 → ORA-01031 — リフレッシュ失敗の連鎖

**根本原因: ロール経由権限が MV リフレッシュ時に無効化される**

MV のリフレッシュは**定義者権限 (definer-rights) PL/SQL** として動作するため、ロール経由で付与された権限は完全に無効化される。**直接付与された権限のみ有効**。

| エラー順 | 表面的意味 | 真の原因 |
|---------|-----------|---------|
| ORA-12008 | リフレッシュ経路エラー (ラッパー) | 後続エラーを見ること |
| ORA-00942 | 表またはビューが存在しない | 参照先テーブルへの SELECT がロール経由のみ |
| ORA-01031 | 権限不足 | `CREATE MATERIALIZED VIEW` がロール経由のみ (直接付与なし) |

**10g → 11g 移行で顕在化する理由:**
10g では RESOURCE ロール経由の権限が動いていたが、11g のリフレッシュコンテキストでは効かなくなる。

```sql
-- MV 所有者の直接付与権限確認
SELECT privilege FROM dba_sys_privs WHERE grantee = 'MVOWNER' ORDER BY privilege;

-- ロール経由の権限確認
SELECT role, privilege FROM role_sys_privs
 WHERE role IN (SELECT granted_role FROM dba_role_privs WHERE grantee = 'MVOWNER');

-- CREATE MV が直接付与されていない MV 所有者を一括検出
SELECT DISTINCT m.owner FROM dba_mviews m
 WHERE NOT EXISTS (
   SELECT 1 FROM dba_sys_privs s
    WHERE s.grantee = m.owner AND s.privilege = 'CREATE MATERIALIZED VIEW')
   AND m.owner NOT IN ('SYS','SYSTEM');

-- 対処: 直接付与に切り替え
GRANT SELECT ON 参照先スキーマ.テーブル名 TO MVOWNER;
GRANT CREATE MATERIALIZED VIEW TO MVOWNER;
EXEC DBMS_MVIEW.REFRESH('MVOWNER.MV_NAME','C');
```

詳細は [06_権限_ロール](06_権限_ロール.md) も参照。

---

## ORA-03113 / ORA-07445 — リフレッシュ中 SIGSEGV (11g 既知バグ)

| 項目 | 内容 |
|------|------|
| 状況 | `atomic_refresh => FALSE` (TRUNCATE + ダイレクトパス INSERT) でリフレッシュ実行中にプロセスがクラッシュ |
| 原因 | **Oracle 11g の特定パッチレベルにおける既知バグ** (ダイレクトパス INSERT 経路の不具合)。ユーザーの SQL や定義の問題ではない |
| 暫定対処 | `atomic_refresh => TRUE` に戻して回避 |
| 根本対処 | パッチ適用 |
| 確認 | アラートログ・トレースファイルの関数スタックとバージョン情報でバグ特定 |

```sql
-- アラートログ・トレースの場所を確認
SELECT value FROM v$diag_info WHERE name IN ('Diag Trace', 'Diag Alert');

-- 回避策: atomic_refresh=TRUE (デフォルト) で実行
EXEC DBMS_MVIEW.REFRESH('MV_OWNER.MV_NAME', method=>'C', atomic_refresh=>TRUE);
```

---

## ORA-01031 — クロススキーマリフレッシュの権限不足

| 項目 | 内容 |
|------|------|
| 状況 | RSCHEMA が MSCHEMA 所有の MV をリフレッシュしようとして失敗 |
| 原因 | RSCHEMA に `ALTER ANY MATERIALIZED VIEW` が付与されていない |
| 対処 A | `GRANT ALTER ANY MATERIALIZED VIEW TO RSCHEMA` |
| 対処 B (推奨) | MSCHEMA 所有のラッパープロシージャを作成し EXECUTE を RSCHEMA に付与 (最小権限原則) |

```sql
-- 対処 B: ラッパープロシージャ方式 (最小権限原則)
-- MSCHEMA で実行
CREATE OR REPLACE PROCEDURE MSCHEMA.refresh_mv_proxy(p_mv_name VARCHAR2) IS
BEGIN
  DBMS_MVIEW.REFRESH(p_mv_name, 'C');
END;
/
GRANT EXECUTE ON MSCHEMA.refresh_mv_proxy TO RSCHEMA;

-- RSCHEMA から呼び出し
EXEC MSCHEMA.refresh_mv_proxy('MSCHEMA.MV_NAME');
```

---

## MV 完全リフレッシュ時の容量枯渇

`atomic_refresh => TRUE` (デフォルト) では内部で DELETE 全件 + INSERT の単一トランザクションが実行されるため、大量の UNDO を生成する。

| 消費先 | 発生エラー | atomic FALSE で改善するか |
|--------|-----------|--------------------------|
| UNDO 表領域 | ORA-30036 / ORA-01650 | ◎ TRUNCATE になり UNDO ほぼ不要 |
| TEMP 表領域 | ORA-01652 | △ クエリ次第 |
| データ表領域 | ORA-01653 / ORA-01688 | ○ 旧データを抱えず再構築 |
| アーカイブ先 / FRA | ORA-19815 / ORA-00257 | NOLOGGING 併用で改善 |

```sql
-- 推奨: atomic_refresh=FALSE + NOLOGGING の組み合わせ (移行検証環境向け)
ALTER MATERIALIZED VIEW SCHEMA.MV_NAME NOLOGGING;

BEGIN
  DBMS_MVIEW.REFRESH(
    list           => 'SCHEMA.MV_NAME',
    method         => 'C',
    atomic_refresh => FALSE
  );
END;
/

-- FORCE LOGGING が有効だと NOLOGGING は無効になるので必ず確認
SELECT force_logging FROM v$database;
```

> **注意**: NOLOGGING 後はメディア障害からの復旧不可になるため、作業後に RMAN バックアップを取得すること。

---

## ORA-12018 → ORA-00604 → ORA-04052 — DBLink 経由 MV のコード生成エラー

| 項目 | 内容 |
|------|------|
| 原因 | DBLink 先のリモートオブジェクトが解決できない連鎖 |
| 対処 | DBLink 疎通を先に確認してから MV 操作を実施 |

```sql
-- DBLink 疎通確認
SELECT * FROM dual@リンク名;
```

詳細は [04_DBLink_文字コード](04_DBLink_文字コード.md) を参照。

---

## ORA-12006 — MV ログなし

| 項目 | 内容 |
|------|------|
| 原因 | FAST リフレッシュに必要なログがリモート側にない |
| 対処 | DDL を修正し `REFRESH COMPLETE` に変更、`WITH PRIMARY KEY` を削除 |

---

## dba_mviews.query の LONG 型問題

| 項目 | 内容 |
|------|------|
| 状況 | `dba_mviews.query` に対して `REGEXP_LIKE` や `INSTR` を使おうとしてエラー (ORA-00932) |
| 原因 | `query` 列が LONG 型のため、通常の文字列関数が使えない |
| 対処 | 一時テーブルに `TO_LOB()` で CLOB 変換してから操作する |

```sql
CREATE GLOBAL TEMPORARY TABLE tmp_mv_query (
  owner       VARCHAR2(30),
  mview_name  VARCHAR2(30),
  query_clob  CLOB
) ON COMMIT PRESERVE ROWS;

INSERT INTO tmp_mv_query
SELECT owner, mview_name, TO_LOB(query)
  FROM dba_mviews;
```

---

## MV staleness の継続監視

```sql
SELECT owner, mview_name, staleness, last_refresh_date, last_refresh_type
  FROM dba_mviews
 WHERE staleness != 'FRESH'
 ORDER BY owner, mview_name;
```
