English | [日本語](README_jp.md)

# 台帳 (an O/R mapper for Suru)

An O/R mapper for [Suru (「する」)](https://github.com/suru-lang/suru), a programming language in Japanese. It maps records (組) to database tables: save a record, get it back by its primary key, search with conditions written as values, and fetch one-to-many relations. It runs on the database layer [「蔵」](https://github.com/suru-lang/db), so the same program works on SQLite, PostgreSQL and MySQL. Plan: suru-lang/suru#164.

## Installing

In a [kumu](https://github.com/suru-lang/suru#building-projects-kumu) project, add 台帳 and the driver for your database:

```sh
kumu 追加 github.com/suru-lang/orm
kumu 追加 github.com/suru-lang/sqlite
```

「蔵」 (suru-lang/db) comes along as a dependency. The drivers are `SQLite駆動` ([suru-lang/sqlite](https://github.com/suru-lang/sqlite)), `PostgreSQL駆動` ([suru-lang/postgresql](https://github.com/suru-lang/postgresql)) and `MySQL駆動` ([suru-lang/mysql](https://github.com/suru-lang/mysql)).

## Usage

```
「蔵」 を 読み込んで 使う
「台帳」 を 読み込んで 使う
「SQLite」 を 読み込んで 使う
「標準」 を 読み込んで 使う

会員 とは 番号 と 名前 と 年齢 の 組

会員 を 会員行化する は DB値 の リスト
m を 会員行化する とは （m の 番号 の DB数） と （m の 名前 の DB文字列） と （m の 年齢 の DB数）

DB値 の リスト を 会員組化する は 会員
値群 を 会員組化する とは （値群 から 1 を 番目数取出する） と （値群 から 2 を 番目文字列取出する） と （値群 から 3 を 番目数取出する） の 会員

会員表 とは 「会員」 と （（「番号」 の 主鍵列） と （「名前」 の 文字列列） と （「年齢」 の 整数列）） と 会員行化すること と 会員組化すること の 表定義

会員 を 紹介文にする は 文字列
m を 紹介文にする とは （m の 番号 を 文字列化する） + 「番の 」 + （m の 名前） + 「さんは 」 + （m の 年齢 を 文字列化する） + 「歳です」

主処理する とは 入出力手順
  db とは 「:memory:」 を SQLite駆動 で DB開封した 結果
  会員表 を db に 表作成する
  花子 とは 会員表 で （0 と 「花子」 と 30 の 会員） を db に 表保存した 結果
  会員表 で （0 と 「太郎」 と 15 の 会員） を db に 表保存する
  会員表 で （年齢 は 31 の 花子） を db に 表保存する
  大人たち とは 会員表 から （「年齢」 と （20 の DB数） の 以上条件） を db で 表条件検索した 結果
  （大人たち の それぞれ を 紹介文にして 改行 で 結合する） を 表示する
  若い順 とは 全件条件 を 照会にして 「年齢」 で 昇順並べする
  （（会員表 から 若い順 を db で 表照会した 結果） の それぞれ を 紹介文にして 改行 で 結合する） を 表示する
  （「会員は 」 + （（会員表 から 全件条件 を db で 表件数取得した 結果） を 文字列化する） + 「人です」） を 表示する
  db を DB閉鎖する
  「以上です」 を 表示する

主処理する
```

Replacing `SQLite駆動` with `PostgreSQL駆動` or `MySQL駆動` (and the connection target) runs it on that database. The example is in [例/](例/) (`kumu 実行` there); it writes the table in one line with 台帳生成 (below).

## Deriving tables (【表】)

With Suru 0.10.0 or later, a record whose fields have types can derive its table. The line `会員 は 【表】 を 導出する` is replaced by `会員行化する`, `会員組化する` and `会員表`, the same definitions as in Usage above:

```
「蔵」 を 読み込んで 使う
「台帳」 を 読み込んで 使う

会員 とは 番号 は 数 で 名前 は 文字列 で 年齢 は 数 の 組

会員 は 【表】 を 導出する
```

A field of type `数 の 有無` (and so on) is a column that can be NULL (see Decisions). `suru --展開 file` prints the derived code. The file must load both 「蔵」 and 「台帳」 with `読み込んで 使う`, because the derived code uses their names without a prefix.

## Writing tables in one line (台帳生成)

The record, the two functions and the table definition above can be made from one line. Write the tables in a `.台帳` file, one per line (`#` starts a comment):

```
利用者 とは 番号 は 主鍵 と 名前 は 文字列 と 年齢 は 整数 と 会員 は 真偽 の 台帳組
注文 とは 番号 は 主鍵 と 利用者番号 は 利用者 の 参照 と 品名 は 文字列 の 台帳組
```

Then, in the [生成/](生成/) folder of this repository:

```sh
kumu 実行 -- 表.台帳 表定義.suru      # or: suru 生成.suru 表.台帳 表定義.suru
```

表定義.suru has `利用者 とは 番号 と 名前 と 年齢 と 会員 の 組`, `利用者行化する`, `利用者組化する` and `利用者表` (and the same for 注文); load it with `「表定義」 を 読み込んで 使う`. Do not edit it by hand: change the `.台帳` file and make it again.

The table name is the record's name. To use another one (for example an existing table), add `で 表名 は items` at the end of the line: `品目 とは 番号 は 主鍵 と 品目名 は 文字列 の 台帳組 で 表名 は items` makes `品目表` for the table `items`.

## Migrations

A table changes as the program grows. Write each change as a `移行` (a version from 1, a short name and its steps), keep all of them in the program, and `移行群 を db に 表移行する` applies the ones that the database does not have yet, in the order of the versions:

```
「蔵」 を 読み込んで 使う
「台帳」 を 読み込んで 使う
「SQLite」 を 読み込んで 使う
「標準」 を 読み込んで 使う

会員列群 とは （「番号」 の 主鍵列） と （「名前」 の 文字列列）

移行群 は 移行 の リスト
移行群 とは 会員作成 と 年齢追加 と 氏名変更
ただし 会員作成 とは 1 と 「会員を作る」 と （（「会員」 と 会員列群 の 表作成手順） だけ） の 移行
ただし 年齢追加 とは 2 と 「年齢を足す」 と （年齢列 と 年齢索引） の 移行
ただし 年齢列 とは 「会員」 と （「年齢」 の 整数列） と （0 の DB数） の 列追加手順
ただし 年齢索引 とは 「会員_年齢」 と 「会員」 と （「年齢」 だけ） と 偽 の 索引作成手順
ただし 氏名変更 とは 3 と 「名前を氏名にする」 と （（「会員」 と 「名前」 と 「氏名」 の 列名変更手順） だけ） の 移行

主処理する とは 入出力手順
  db とは 「会員.db」 を SQLite駆動 で DB開封した 結果
  数 とは 移行群 を db に 表移行した 結果
  （「移行を 」 + （数 を 文字列化する） + 「つ当てました。今の版は 」 + （（db から 移行版取得した 結果） を 文字列化する） + 「 です」） を 表示する
  db を DB閉鎖する

主処理する
```

The first run applies the three migrations and a second run applies none. The versions applied are kept in the table `台帳移行` (版, 名前 and 適用時刻 in UTC). `移行群 を 方言 で 移行文群にする` gives the SQL without running it.

The steps are `表作成手順` (CREATE TABLE IF NOT EXISTS), `列追加手順` (ADD COLUMN with a default for the rows already there, or `DB無`), `列名変更手順`, `列削除手順`, `表名変更手順`, `表削除手順`, `索引作成手順` (真 at the end for a UNIQUE index) and `SQL手順` (any SQL).

## Decisions

1. **A table definition is a record.** `表定義` is the table name, the columns, and two functions: one that turns a record into a row (a list of `DB値` in column order) and one that turns a row back into a record. The language is not changed for this. They can also be made from one line with 台帳生成 (see Writing tables in one line).
2. **Columns.** `「番号」 の 主鍵列`, `整数列`, `小数列`, `文字列列`, `バイト列列`, `真偽列`, `日時列` (see Date and time columns below), `十進列` (see Decimal columns below), and `参照列` (see Relations below). The first column must be the `主鍵列`, an auto-numbered integer. Column types come from the connection's dialect (`INTEGER PRIMARY KEY`, `BIGSERIAL PRIMARY KEY`, `BIGINT AUTO_INCREMENT PRIMARY KEY` and so on).
3. **Taking values out of a row.** `値群 から 2 を 番目文字列取出する` (also `番目数取出する`, `番目バイト列取出する`, `番目真偽取出する`, `番目日時取出する`, `番目十進取出する`) takes the n-th value (from 1). `番目真偽取出する` also accepts 1 and 0, for SQLite and MySQL.
4. **Saving.** `表 で x を db に 表保存する` INSERTs a record whose primary key is 0 and gives the record with the new number filled in (from `INSERT … RETURNING` where the dialect allows it, otherwise from `DB最終番号取得する`). A record with any other primary key is UPDATEd and given back unchanged.
5. **Getting and searching.** `表 から 番号 を db で 表取得する` gives `x の 有` or `無`. `表 から 条件 を 値群 で db に 表検索する` adds `WHERE 条件` (a string written with 「?」 like everywhere in 「蔵」; ORDER BY may follow; conditions as values are usually easier, see below) and gives a list of records. `表 から db に 表全件取得する` gives all records in primary key order.
6. **Creating and deleting.** `表 を db に 表作成する` runs `CREATE TABLE IF NOT EXISTS`. `表 で x を db に 表削除する` deletes by primary key and gives the number of deleted rows.
7. **The SQL can be seen.** `表 を 方言 で 表作成文にする` (also `表挿入文にする`, `表更新文にする`, `表選択文にする`, `表削除文にする`) are pure functions giving the SQL; names are quoted with the dialect. Transactions are those of 「蔵」 (`db で 処理 を DB取引する`).
8. **Conditions are values.** `表条件` is `全件条件` (every row), `「年齢」 と （20 の DB数） の 以上条件` (also `等号条件` =, `不等条件` <>, `未満条件` <, `以下条件` <=, `超過条件` >), `「名前」 と 「花%」 の 類似条件` (LIKE; whether case matters depends on the database), `「名前」 の 無値条件` (IS NULL), `「番号」 と 値群 の 含有条件` (IN; an empty list matches nothing), `条件群 の 全部条件` (AND; empty matches everything), `条件群 の 一部条件` (OR; empty matches nothing) and `c の 否定条件` (NOT). Values go to 「?」, never into the SQL text, and column names are quoted with the dialect. `表 から 条件 を db で 表条件検索する` gives the matching records in primary key order.
9. **Ordering and limits.** `条件 を 照会にする` makes a `表照会`; chain `「年齢」 で 降順並べする` (or `昇順並べする`; several are applied in order), `10 で 上限付けする` and `20 で 開始付けする` (OFFSET) with 「して」, as in `全件条件 を 照会にして 「年齢」 で 降順並べして 10 で 上限付けする`. `表 から 照会 を db で 表照会する` gives the records. With no ordering it is primary key order; a limit of 0 means no limit.
10. **Counting and deleting by condition.** `表 から 条件 を db で 表件数取得する` gives the number of matching rows (COUNT(*)), and `表 から 条件 を db で 表条件削除する` deletes them and gives how many.
11. **Relations (one-to-many).** In the child table, `親表 を 「利用者番号」 で 参照列にする` is an integer column with `REFERENCES` to the parent's primary key. `子表 から 「利用者番号」 で 番号 を db に 表関連取得する` gives the children of the parent with that number, in primary key order; the parent of a child is `親表 から （子 の 利用者番号） を db で 表取得する`. Create the parent table first and drop the child table first (SQLite checks the reference only with `PRAGMA foreign_keys = ON`).
12. **The SQL for queries can be seen too.** `条件 を 方言 で 条件句にする` gives a `表句` (`句文`, the text after WHERE, and `句値群`, the values for its 「?」). `表 から 照会 を 方言 で 表照会文にする` and `表 から 条件 を 方言 で 表件数文にする` give the whole SQL.
13. **台帳生成 reads its own one-line format.** 台帳生成 was made before record definitions in Suru had field types. The `.台帳` line names each column with its type, and the record is made from it. It still covers what 【表】 does not (`表 の 参照`, `小数`). Column types are `主鍵`, `整数`, `小数`, `文字列`, `バイト列`, `真偽` and `表 の 参照` (a `参照列` to that table). Any of them but `主鍵` can be followed by `の 有無` for a column that can be NULL (`年齢 は 整数 の 有無`, `上司番号 は 利用者 の 参照 の 有無`; see Columns that can be NULL). The first column must be `主鍵`, and there is only one. The record's name is the table's name and the definition is named with 「表」 added (`利用者表`). A wrong line is reported with its line number (`表.台帳 の 2行目: 列の型『年』はありません…`). The tool is written in Suru (生成/台帳生成.suru, with no dependencies) and is checked in CI: the example and the integration tests use files made by it, and CI makes them again and compares.
14. **【表】 derives from the record's field types.** The type must have one form and no type parameters (`甲` …). The first field is the primary key and must be `数` (`主鍵列`). The other fields can be `数` (`整数列`), `文字列`, `バイト列`, `真偽`, `日時` (`日時列`) and `十進` (`十進列` with 2 digits after the point). Each of them can also be `… の 有無` (a column that can be NULL, see Columns that can be NULL). Other field types, several forms and type parameters are reported when the file is read (「「f2」の型「小数」は【表】の列にできません…」). The table's name is the type's name, and the definition is named with 「表」 added (`会員表`). The deriver is `表導出する` in 台帳.suru (suru-lang/suru#192).
15. **Date and time columns.** `「作成」 の 日時列` is a column for a `日時` of 「時間」. Its type is `DB日時型` of the dialect: TEXT in SQLite, TIMESTAMP in PostgreSQL and DATETIME in MySQL. The row function puts the value in with `DB日時にする` of 「蔵」, which writes it in UTC without a time zone, like `「2026-11-29 01:00:00」`. The record function takes it out with `値群 から 3 を 番目日時取出する`, which gives a `日時` in UTC. A record with a `日時` field can use 【表】 (`作成 は 日時`), but the file must load 「時間」 to name the type. The same moment comes back whatever the time zone of the database, and conditions such as `「作成 < ?」` compare correctly because every value has the same form. This needs 「蔵」 0.2.0 or later (suru-lang/db#5) and a core that has `国際書式読取する` (the version after 0.13.2).
16. **Decimal columns.** `「値段」 と 2 の 十進列` is a column for an exact `十進` of 「十進」, with 2 digits after the decimal point. Its type is `DB十進型にする` of 「蔵」: `NUMERIC(18,2)` in PostgreSQL, `DECIMAL(18,2)` in MySQL and TEXT in SQLite, which keeps the digits as they are. The row function puts the value in with `DB十進にする`, which drivers send as its digits, and the record function takes it out with `値群 から 3 を 番目十進取出する`, so amounts of money never go through a double. In 【表】 a `十進` field (`値段 は 十進`, in a file that loads 「十進」) is a `十進列` with 2 digits after the point; write the table definition by hand for another number of digits. PostgreSQL and MySQL round a value with more digits after the point to the column's digits, and give back the column's digits (「1234.5」 comes back as 「1234.50」), so compare amounts with `十進等価である` rather than `=`. This needs 「蔵」 0.3.0 or later, drivers that know `DB十進` (sqlite 0.5.0, postgresql 0.3.0 and mysql 0.3.0 or later) and a core with 「十進」 (the version after 0.14.0).
17. **Migrations.** A `移行` is a version, a name and a list of `移行手順`. `表移行する` makes the table `台帳移行` when it is not there, reads the versions already applied, and applies the others in the order of the versions; each one runs in a transaction (`DB取引する` of 「蔵」) together with the INSERT of its version, so a failed migration is rolled back and is tried again next time. MySQL commits each CREATE, ALTER and DROP at once, so there the steps before the failed one stay; keep one change per migration there. It gives the number of migrations applied, and `db から 移行版取得する` gives the largest version applied (0 when none). A version below 1, the same version twice, and adding a `主鍵列` to a table that is already there are reported before anything runs (`移行文群にする` gives them as a `失敗`, `表移行する` fails). Write the columns of `表作成手順` as they were at that version, not from the table definition of today: a new database runs every migration from 1, so a column added later must not be in the first one. A default value goes into the SQL text (strings in 「'」 with 「'」 doubled, and 「\\」 doubled for MySQL), because DDL has no 「?」; MySQL gets it in parentheses, as TEXT columns there have no plain default (MySQL 8.0.13 or later). Renaming and dropping columns need SQLite 3.25 and 3.35 or later. In MySQL an index on a TEXT column needs a length, so write that one as a `SQL手順`.
18. **Columns that can be NULL.** A field of type `甲 の 有無` is a column that can be NULL: `無` goes in as NULL (`DB無`) and NULL comes back as `無`. In 【表】, write `年齢 は 数 の 有無`, and in 台帳生成 `年齢 は 整数 の 有無` (also `文字列 の 有無`, `バイト列 の 有無`, `真偽 の 有無`, `日時 の 有無` and `十進 の 有無`); the column type is that of the type inside, and the primary key cannot be one. By hand, the row function makes the value with `（m の 年齢） を （n を 受け取って n の DB数 を 返すこと） で 写像して 有無DB値にする` (`有無DB値にする` gives `DB無` for `無`), and the record function takes it out with `（値群 から 3 を 番目有無取出する） を DB数取出すること で 写像する` (`番目有無取出する` gives `無` for NULL and the `DB値` in `有` otherwise). Find rows with NULL with `「年齢」 の 無値条件`. This also fits migrations: a column added with `DB無` as the default is NULL in the rows already there, so give its field the type `… の 有無`.
19. **Children of many parents at once (avoiding N+1).** `子表 から 「利用者番号」 で 番号群 を db に 表関連一括取得する` gives, with one query (`WHERE 利用者番号 IN (...)`), a list of children for each number in `番号群`: the lists are in the order of `番号群`, each in primary key order, and a parent with no children gets `空`. Calling `表関連取得する` once per parent runs one query per parent (the N+1 problem); this runs one. An empty `番号群` gives `空` without matching any row.
20. **Table names in 台帳生成.** A line of a `.台帳` file can end with `で 表名 は 名前` to give the table a name different from the record's (the record stays `品目` and the table definition `品目表`; `表 の 参照` to it still uses the record's name). Without it, the table name is the record's name, as before. The name is one word, written as it is (no 「」).
21. **Many to many through a join table.** Make the join table as an ordinary table with two `参照列` (in 台帳生成: `受講 とは 番号 は 主鍵 と 受講者番号 は 利用者 の 参照 と 受講講座番号 は 講座 の 参照 の 台帳組`) and link two records by saving a row of it. `「受講」 と 「受講者番号」 と 「受講講座番号」 の 中間経路` is the path from a 利用者 to the 講座; `講座表 から 経路 で 番号 を db に 表多対多取得する` gives the 講座 linked to the 利用者 with that number, in primary key order, with one query (`WHERE 番号 IN (SELECT 受講講座番号 FROM 受講 WHERE 受講者番号 = ?)`). Swap the two columns of the path for the other direction. Unlink by deleting the row (`表条件削除する`).
22. **Steps from the difference.** `品目表 を db で 差分手順取得する` compares the table definition with the database and gives the steps that bring the database up to it: `表作成手順` when the table is not there, otherwise a `列追加手順` (default `DB無`) for each column the table lacks, and `空` when nothing is missing. It reads the columns from `pragma_table_info` in SQLite and `information_schema.columns` in PostgreSQL and MySQL. Columns the table has but the definition does not are left alone, because dropping loses data; write `列削除手順` yourself. Put the steps of several tables together with `+`, check them with `移行文群にする`, and apply them as a `移行` with `表移行する`, so the change is recorded with a version.

## API documentation

The API documentation is made from the comments in `台帳.suru`: the head comment of the file and the comment right above each public definition, written in English. It is published at https://orm.readthedocs.io/en/latest/.

```sh
kumu 文書                                                            # writes docs/api/台帳.md
pip install -r docs/requirements.txt && sphinx-build docs docs/_build   # HTML in docs/_build
```

`docs/` and `.readthedocs.yaml` were written by `kumu 文書 --雛形` (Suru 0.11.0 or later). On every build, Read the Docs downloads kumu 0.11.0, runs `kumu 文書 --出力 docs/api` and then Sphinx, so the generated pages are not committed. The editor hover shows the same descriptions.

## Tests

```sh
kumu 試験          # the SQL it builds, for the three dialects (no database)
kumu 点検
(cd 生成 && kumu 試験)   # 台帳生成
```

[結合試験/](結合試験/) runs the same tests (save, update, get, search, conditions, ordering and limits, relations, delete, rollback, migrations, NULL columns) on real databases: `kumu 試験` in 結合試験/SQLite, 結合試験/PostgreSQL (`PGHOST` etc.) and 結合試験/MySQL (`MYSQL_HOST` etc.). The shared test body is 結合試験/共通/台帳共通試験.suru.

## Future work

- Fetching the children together with the parents in one query (JOIN)
- Migrations: steps to undo a migration, and dropping or changing columns from the difference
- In 【表】: references (`参照列`) and `小数` columns

## License

[MIT](LICENSE)
