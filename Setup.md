# 導入と設定

## 動作環境

現行ソースのビルド対象は **Paper 1.21.11 / Java 21** です。CoreProtect が必須で、コンパイル時の参照バージョンは **CoreProtect 24.1** です。`plugin.yml` の `api-version: 1.13` は、Minecraft 1.13 での動作を保証するものではありません。

## 導入手順

1. CoreProtect を導入し、CoreProtect 側で MySQL 接続と必要な操作のログ記録を設定します。SQLite を前提とした構成はこの Wiki の対象外です。
2. CoreProtectExtension の JAR をサーバーの `plugins` ディレクトリに置いて起動します。ソースから作る場合は `./gradlew shadowJar` を実行し、`build/libs` に生成された Shadow JAR を使います。
3. 利用者に必要な権限を付与します。権限の一覧は [コマンド一覧](Commands) を参照してください。
4. ゲーム内で `/cpe` を実行し、検索コマンドが表示されることを確認します。

CoreProtectExtension は CoreProtect の接続プール設定をコピーして接続するため、CoreProtectExtension 側にデータベース接続先や認証情報を別途記述する必要はありません。履歴が出ないときは、CoreProtect が対象の操作を記録しているか、検索条件が合っているかを確認してください。

## タイムゾーン

設定ファイルは `plugins/CoreProtectExtension/config.yml` です。ファイルがないか空の場合、プラグインの起動時に生成されます。

```yaml
timeZone: Asia/Tokyo
```

`timeZone` の既定値はサーバー JVM のデフォルトタイムゾーンです。結果に表示する日時と、`before`・`after` に UTC オフセットなしで入力した日時の解釈に使います。たとえば、運営チームが日本時間で調査するなら `Asia/Tokyo` を指定すると、`after="2026-05-01 12:00:00"` を日本時間の正午として扱えます。`+0900` のようにオフセットを明示した日時では、そのオフセットが使われます。設定を変更したらサーバーを再起動してください。

関連: [履歴検索の時刻指定](Lookup)
