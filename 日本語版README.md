# GUCパラメータ
## pgaudit.config_file
pgaudit専用設定ファイルへのパスを設定

- 設定例
```
$ cat postgresql.conf
pgaudit.config_file = '/path/to/audit.conf'
```

# pgaudit専用設定ファイル
pgauditは起動時に`pgaudit.config_file`に設定されたファイルを読み込みます。

## 設定ファイルのフォーマット
```
[output]
logger = 'serverlog'
  :
[options]
role = 'audit_role'
log_parameter = on
log_catalog = off
  :
[rule]
format = 'AUDIT SESSION-1: %p ...'
class = 'MISC'
database = 'postgres, hoge_db'
  :
[rule]
format = 'AUDIT SESSION-2 : %p ...'
class = 'READ, WRITE,FUNCTION'
database = 'postgres, hoge_db'
timestamp = '00:00:00 - 12:00:00, 13:00:00-14:00:00'
remote_port = '5432, 6543'
  :
```

注意事項
- 設定ファイルには、[options](#section_options)、[output](#section_output)、[rule](#section_rule)の3種類のセクションを持つことが可能です。
  - `outputセクション`、`optionsセクション`はそれぞれ設定ファイル内に1つまで設定可能です。
  - `rulesセクション`は設定ファイル内に複数設定可能です。
- 仕様できる演算子
  - 演算子は`=`、`!=`が使用可能です。それぞれ一致、不一致を表します。
- 設定ファイル内では大文字、小文字を区別しません。
- `#`で始まる行はコメント行として扱われ無視されます。

## <a name="section_output"> outputセクション
`outputセクション`では、監査ログの出力先を設定出来ます。
以下の設定値が指定可能です。
- logger
  - `serverlog`または`syslog`を指定。
- logger = 'syslog'にした場合、追加で以下の設定値が指定可能です。
  - level
  - pathlog
  - facility
  - priority
  - ident
  - option

## <a name="section_options"> optionsセクション
`optionsセクション`では、出力される監査ログのログレベルやOBJECTロギング等の設定が可能です。
以下の設定値が指定可能です。
- log_parameter
- log_catalog
- log_statement_once
- log_level
- role
- log_format
  - csv, ssv, key_valueから選択可能。

## <a name="section_rule"> ruleセクション
pgauditでは`rule`セクションにルールを設定することで、出力する監査ログを絞り込むことが可能です。
指定されているすべてのルールに一致する監査ログのみが出力されます。(なにもルールが設定されていない場合も監査ログが出力されます)

設定できるルールは以下の通りです。
- [format](#rule_format)
- [class](#rule_class)
- [audit_role](#rule_audit_role)
- [object_type](#rule_object_type)
- [timestamp](#rule_timstamp)
- [remote_host](#rule_remote_host)
- [database](#rule_databse)
- [object_id](#rule_object_id)
- [remote_host](#rule_remote_host)
- command_id
- object_type
- application_name
- remote_port

### <a name="rule_format"> ルール : format
`format`には出力する監査ログの書式を設定します。

★使える書式は後で書く。

```:設定例
[rule]
format = 'AUDIT: SESSION,%statement_id,%sub_statement_id,%class,%command_tag,%object_type,%object_id,%command_text
```

### <a name="rule_class"> ルール : class
`class`には監査ログとして出力するSQLの種類、操作をカンマ区切りで指定します。

指定できる値とそれぞれが対応するイベントは以下の通りです。

|設定値|ログに出力するもの|
|:---:|:-------------:|
|BACKUP|pg_basebackupからのベースバックアップ取得|
|CONNECT|クライアントからの接続、切断、認証|
|DDL|CREATE/DROP/ALTER|
|ERROR|シンタックスエラーなどのSQLエラー|
|FUNCTION|関数やDO構文|
|MISC|VACUUM等|
|READ|SELECT|
|ROLE|GRANT/REVOKE, CREATE/ALTER/DROP ROLE|
|WRITE|INSERT, UPDATE, DELETE, TRUNCATE|
|SYSTEM|サーバ起動・終了、割り込み|

```:設定例
[rule]
class = 'READ, WRITE'
```

### <a name="rule_audit_role"> ルール : audit_role
`audit_role`には監査対象とするユーザが所属しているロールを指定します。

```:設定例
[rule]
audit_role = 'auditrole'
```

### <a name="rule_object_type"> ルール : object_type
`object_type`には監査対象とするオブジェクトの種類を指定します。

設定できる値は以下の通りです。
- TABLE
- INDEX
- SEQUENCE
- TOAST
- VIEW
- MATVIEW
- COMSITETYPE
- FOREIGNTABLE
- FUNCTION

```:設定例
[rule]
object_type = 'TABLE, INDEX'
```

### <a name="rule_timestamp"> ルール : timestamp
`timestamp`では監査ログを出力する時間帯を`HH:MM:SS-HH:MM:SS`形式で指定します。

```:設定例
[rule]
timestamp = '00:00:00-02:00:00, 11:00:00-13:00:00'
```

### <a name="rule_database"> ルール : database
`database`では監査対象とするデータベースをカンマ区切りで指定します。

```:設定例
[rule]
database = 'postgres, improtant_db'
```

### <a name="rule_remote_host"> ルール : remote_host
`remote_host`には監査対象とするホスト名をカンマ区切りで指定します。

```:設定例
[rule]
remote_host = 'localhost, 192.168.1.10'
```

### <a name="rule_object_id"> ルール : object_id
`object_id`では監査対象とするテーブ名を**スキーマ名付き**でカンマ区切りで指定します。

```:設定例
[rule]
object_id = 'public.table1, myschema.table2' 
```

## 設定ファイルサンプル

- postgresql.conf
```bash:
$ vim postgresql.conf
pgaudit.config_file = '/home/masahiko/pgsql/master/data/audit.conf'
shared_preload_libraries = 'pgaudit'
```
- pgaudit設定ファイル
```
[output]
logger = "serverlog"

[options]
log_catalog = off
log_parameter = on
log_statement_once = on

[rule]
class = 'READ, WRITE, ERROR, SYSTEM, CONNECTION'
database = 'postgres'
timestamp = '00:00:00-12:00:00, 13:00:00-22:00:00'
```