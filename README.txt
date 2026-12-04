# お皿配布システム（試作版）

## この版でできること
- 親端末（`?mode=parent`）の「お皿配布」ボタンから通知データを送信
- 子端末（`?mode=child`）でページを開いている間、リアルタイムに文字表示・音を鳴らす
- 子端末では最初に「通知音を有効にする」をタップする

## 重要な制限
この試作版はRealtime Databaseのリアルタイム接続を使うため、子端末のページが開いている間の通知用です。
ブラウザを閉じた状態やバックグラウンドでの確実な通知には、Firebase Cloud Messagingとサーバー側送信処理（Cloud Functions等）の追加が必要です。
この試作版をそのまま公開・運用しないでください。次の手順でデータベースルールを設定してからテストしてください。

## Firebase側の準備
1. Authenticationで「匿名」ログインを有効にする。
2. Realtime Databaseのルールは最初は読み書き拒否のままにする。
3. このアプリをHTTPSでホストする（Firebase Hosting等）。
4. 親URLは `https://公開先/?mode=parent`、子URLは `https://公開先/?mode=child`。

## セキュリティ
親端末UIDを取得してから、そのUIDだけに書き込みを許可するRealtime Databaseルールを設定します。UIDが分かる前に`.write: true`や`.read: true`にしないでください。
