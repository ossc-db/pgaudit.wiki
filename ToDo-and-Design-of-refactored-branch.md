# Design
できているもの、できていないもの関係なく設計のメモ。

議論中の新フォーマットは[[こちら|Design-(WIP)]]

## サポート対象バージョン
* 9.6系

## 設定ファイル
設定ファイルはpostgresql.confとは別に用意する。これは、悪意を持ったユーザが故意にログ出力設定を変更し、証跡を消すことを防ぐため。
`pgaudit.config_file`に指定されたファイルをパースして、メモリに展開する。
pgaudit_scan.lで定義。

対応するフォーマットは以下の通り。
```
[output] # outputセクション
logger = 'serverlog'
  :
[options] # optionsセクション
role = 'audit_role'
log_parameter = on # comment 2
log_catalog = off
  :
[rule] # ruleセクション1
format = 'AUDIT SESSION-1: %p ...'
class = 'MISC'
database = 'postgres, hoge_db'
  :
[rule] # ruleセクション2
format = 'AUDIT SESSION-2 : %p ...'
class = 'READ, WRITE,FUNCTION'
database = 'postgres, hoge_db'
timestamp = '00:00:00 - 12:00:00, 13:00:00-14:00:00'
remote_port = '5432, 6543'
  :
```
以下、詳細な設計。
- 設定ファイルは`options`, `output`, `rule`の3つのセクションを持つことが可能。
  - `output`, `options`は設定ファイル内で一つだけ指定可能
  - `rule`は複数指定可能
- 各設定値は、
  - 論理値を入れるパラメータ(log_parameterなど)→`on, off, true, false, 1, 0`で設定
    - シングルクォーテーションなしで記載
    - 例) `log_parameter = on`
  - その他→シングルクォーテーションで囲む(例、'5432, 5555'とか'postgres, hoge_database')
    - 数値であってもカンマ区切りで複数指定する可能性があるため、シングルクォーテーションで囲む。
    - 例) `remote_port = '5432'`
  - `timestamp`については`HH:MM:SS-HH:MM:SS`を一塊として、カンマ区切りで指定する。
    - 例) timestamp = '00:00:00 - 12:00:00, 13:00:00-14:00:00'
  - 間のスペースはすべて無視される。
　- 日付のフォーマットに合わなかったら、パースエラーとする。
  - 大文字、小文字の区別はしない。
    - ただし、formatについては大文字、小文字を意識して出力する。
- 演算子は、
  - `=`　→　ルールに一致するものをログに出す
  - `!=`　→　ルールに一致しないものをログに出す
    - 例) `object_id != 'public.hoge_table'`
- `#`で始まる行はコメントとして扱う。
  - コメントは行の途中でも可能。

## 設定ファイルのメモリ展開
設定値関連の関数はconfig.c、config.hに定義。
- `output`、`options`セクションについては、既存のpgauditの変数に格納する。(例えば、[options]のroleは`auditRole`に格納する)
- `rule`セクションについては複数設定可能なので、`ruleConigs`にリスト形式でルール情報を格納。(詳細は後述)

### rule section
- ルールはフィールドによって4つのタイプに分類する。また、ルールのタイプ毎にルールに当てはまるかどうかを判定する関数がある。(apply_XXX_rule()関数)
  - AUDIT_RULE_TYPE_INT
    - 数値を格納するフィールド。`remote_port`とか`current_user`
    - apply_int_rule()で判定する
  - AUDIT_RULE_TYPE_STRING
    - 文字列を格納するフィールド。`database`とか`object_id`とか
    - apply_string_rule()で判定する
  - AUDIT_RULE_TYPE_TIMESTAMP
    - タイムスタンプを格納するフィールド。`timestamp`のみ
    - apply_timestamp_rule()で判定する。
  - AUDIT_RULE_TYPE_BITMAP
    - 文字列で格納するけど、内部ではBitmapで持つもの。`class`と`object_type`。
    - apply_bitmap_rule()で判定する
- apply_XXX_rule()を抽象化する関数として、`apply_one_rule()`がある。
  - 第一引数に判定対象の値へのポインタ、第二引数にルールの構造体を入れる。
- 各ルールは、`auditRule`構造体で持っていて、配列でまとまっている。
  - 各ルールの添字は、`AUDIT_RULE_XXX`と一致する。
```c
/* 各ルールは「ルール名、設定値、=か!=か、設定値の個数、ルールのタイプ」の順で格納 */
struct AuditRule rules_template[] =
{
    {"timestamp", NULL, false, 0, AUDIT_RULE_TYPE_TIMESTAMP},
    {"database", NULL, false, 0, AUDIT_RULE_TYPE_STRING},
    {"current_user", NULL, false, 0, AUDIT_RULE_TYPE_INT},
    {"user", NULL, false, 0, AUDIT_RULE_TYPE_STRING},
    {"class", NULL, false, 0, AUDIT_RULE_TYPE_BITMAP},
    {"command_tag", NULL, false, 0, AUDIT_RULE_TYPE_STRING},
    {"object_type", NULL, false, 0, AUDIT_RULE_TYPE_BITMAP},
    {"object_id", NULL, false, 0, AUDIT_RULE_TYPE_STRING},
    {"application_name", NULL, false, 0, AUDIT_RULE_TYPE_STRING},
    {"remote_host", NULL, false, 0, AUDIT_RULE_TYPE_STRING},
    {"remote_port", NULL, false, 0, AUDIT_RULE_TYPE_INT}
};
```

## イベントのログ出力(メイン処理)
処理のメインとなる関数(hook等)をpgaudit.c、pgaudit.hに定義(個人的にはここも用途別にファイルを分けたい。。)

ログ出力の設計は以下のとおり。
- 出力内部関数
  - SESSIONログはlog_audit_eventまたは、emit_log_hookで出力する。
    - `log_audit_event()`関数
      - 基本的にすべてのイベントはlog_audit_eventを通り、
        1. apply_all_rules()がtrue　かつ
        1. stackItem->granted == false　　のイベントがSESSIONログとして出力される。
  - `emit_log_hook()`関数
    - emit_log_hookですべてのログを引っ掛けて、目的のログかどうかを文字列一致で判定して、出力する。(advancedでやっている方法踏襲）
    - なにか他にいい方法があれば採用したい。
  - pgaudit内でのログ出力はEREPORT(ereport相当)、ELOG(elog相当)を使用する
   　- これは、emit_log_hookの無限ループにならないようにするために用意した。
- 監査ログ以外のサーバログの扱い
  - 設定ファイルで`log_level`が設定できるが、これは**監査ログのみ**を対象とする。通常の運用で出すpgauditのログには適用されないようにする。
- 監査ログの内容
  - 監査に必要な固定の内容のデータを出力。(いつ、誰が、どこから、何をした、など)
  - 出力形式は、`options`セクションでcsv、ssv(スペース区切り)、key-value(auditdの出力形式にあわせて)から選択可能。
    - csvの例) ap_srv,10000,SELECT,TABLE,SELECT * FROM rel;
    - key-vauleの例)　host=ap_srv port=10000 command=SELECT kind=TABLE sql=SELECT * FROM rel;
    - ssvの例) ap_srv 10000 SELECT TABLE "SELECT * FROM rel;"

## ルールの判定
基本方針は、
- **「ルールが未定儀=出力」** 。これはオリジナルpgauditと仕様が異なる所なので注意。(例えば、ruleにclassがない場合はすべてのclassを出力することになる)
- ルールセクション自体の記述がない場合は、ルールがないということになるので監査ログ出力はしない。
- 指定されているルールが全部一致した場合に監査ログを出力する。
  - 複数のルールにマッチしたイベントは、マッチした分だけのログが出力される
 　- なので一つのSQLで複数の監査ログが出力される可能性もある。

- 例1 (ruleセクションのみ→全ログを出力)
```
$ cat audit.conf
:
[rule]
$
```
- 例2（ruleセクションにルールの記載あり→databaseとclassに一致した監査ログを出力）
```
$ cat audit.conf
:
[rule]
database = 'hogedb'
class = 'READ, WRITE'
```

## syslog対応
基本的にはadvancedブランチにあるやり方を踏襲すれば良いはず。
# Done
- 全般
  - 設定ファイルの対応
  - ルール判定のインフラ(apply_ruleまわり)
  - 接続、切断、レプリケーションコマンド等もログに出すようなインフラの整備(emit_log_hook)
  - 設定ファイルのコメント対応
- ルール対応
  - database
  - object_id
  - class
- その他
  - ドキュメント更新

# ToDo(★は優先度高）
- 全般
  - エラーコード整備、エラー対応(ereportやelogの出力)★
  - syslog対応★
    - 設定値のパース部分だけはできてる。
  - 出力フォーマットを決める★
    - `format`を実装する場合は必要ないと考えているが、固定フォーマットで監査ログを出力する場合は、必要な情報を出すようにする。
    - 複数の形式で監査ログを出力できるようにする。csv、ssv、key-valueなど。最低でもcsvはサポートする。
  - 監査ログがどのルールによって出力されているかわからないので、「適用されたルール番号」を出しても良いかも。
  - (intルールの判定関数の作成)
    - apply_integer関数を作成する。
    - 関数(中身なし)はあるので、apply_string()を参考に中身を埋める。(rule.c)
    - ただし、intルールはポート番号にしか使わないので、優先度低
- ルール対応(各種ルールを判定できるようにする。優先度高順)
  - audit_role★
    - 指定されたロールに所属するユーザが監査ログの出力対象になる。ユーザ名ではなく、ロールを指定するところが大切。
    - ロールを使って監査ユーザを判別できるようにする。優先度高。
  - application_name, remote_host, remote_port★
    - 監査ログの出力対象となる接続先を指定する。一番使われそうなのはremote_host。
    - 上記の3つはどれか一つだけ実装されていればOKとしてもいいかも。優先度高。
  - object_type
    - 出力対象とするオブジェクトの種類をTABLE, INDEX等で指定する。
    - あったら便利だけど使用頻度は低いので、優先度低。
  - command_tag
    - 出力対象とする操作をSELECT, UPDATE等で指定する。
    - classと同じような効果になるので、優先度低。
- その他
  - テスト★
    - 機能を追加するときは対応するテストと一緒にPRしてください。
  - Regression test用のオプションを用意する
    - 監査ログにtimestampを出すが、リグレッションテスト時にはそれがあると判定が大変なため、それらの出力を抑えるオプションを追加する。
    - ただし、ユーザが使うことを想定しないオプションであるため、マニュアルには書かない。
  - advancedブランチのregression testを取り込む。
  - スタンバイサーバ上でも問題なく動くかを確認。
    - できればテストケースとして入れたい。
