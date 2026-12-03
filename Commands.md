# コマンド一覧

## 用途から探す

- **条件を指定して履歴を探す** → [`lookup`](Lookup)
- **自分の出し入れ・ドロップ・拾得だけを調べる** → [`lookup-self`](Lookup)
- **目の前のチェストを調べる** → [`inspect`](Inspect)
- **使い方をゲーム内で見る** → `/cpe` または `/cpe help <コマンド名>`
- **DB に接続できるか確認する** → 管理者向けの `sql-query`
- **未登録扱いになったユーザーをもう一度検索する** → `clear-cache`

## 一覧と使用例

`/cpe` の別名は `/coe` です。すべてのサブコマンドの実行には、入口の権限 `coreprotectextension.command` と、表の個別権限が必要です。引数なしの `/cpe` は、送信者が個別権限を持つサブコマンドを表示します。

| サブコマンド | 使用例 | 説明 | 個別権限 |
| --- | --- | --- | --- |
| `help`（`?`） | `/cpe help lookup` | 指定したサブコマンドの名前・説明・書式を表示する。 | `coreprotectextension.command.help` |
| [`lookup`](Lookup) | `/cpe lookup action=-container radius=10 after=2h` | 近くのコンテナから直近2時間に取り出されたアイテムを調べる。プレイヤー専用。 | `coreprotectextension.command.lookup` |
| [`lookup-self`](Lookup) | `/cpe lookup-self action=-item after=1h` | 自分が直近1時間に落としたアイテムを調べる。プレイヤー専用。 | `coreprotectextension.command.lookup-self` |
| [`inspect`](Inspect)（`i`） | `/cpe i` | 右クリックでコンテナ履歴を調べるモードを切り替える。プレイヤー専用。 | `coreprotectextension.command.inspect` と `coreprotectextension.inspect` |
| `sql-query` | `/cpe sql-query SELECT 1 AS connection_test` | CoreProtect の DB に SQL を実行し、結果を表示する。 | `coreprotectextension.command.sql-query` |
| `clear-cache` | `/cpe clear-cache` | ユーザーの検索結果と「見つからなかった」という結果のキャッシュを消す。 | `coreprotectextension.command.clear-cache` |

### `sql-query` の取り扱い

入力した SQL を JDBC の `executeQuery` に渡します。プラグイン側で SQL の内容を検査したり、読み取り専用に制限したりはしません。アクセスできる範囲は DB アカウントの権限に依存するため、このコマンドの権限は信頼できる管理者にだけ付与してください。結果は行番号・列名・型・値とともに先頭50行まで表示され、51行目以降は残りの件数だけ表示されます。表示上限はクエリの取得件数を制限しません。

### `clear-cache` を使う場面

たとえば、プレイヤーが CoreProtect のログに載る前に `user=` で検索すると、見つからなかった結果がキャッシュされます。そのプレイヤーのログが記録された後も検索できないときは、`/cpe clear-cache` を実行してから検索し直してください。CoreProtect の履歴やワールド名のキャッシュは消しません。
