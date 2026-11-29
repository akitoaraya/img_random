# Random Imgur

Imgur の画像IDをランダムに生成し、実在する画像だけを表示する静的サイト。

- **Reddit過去ログ方式**（デフォルト）：Redditの投稿アーカイブ [Arctic Shift](https://arctic-shift.photon-reddit.com/) から、指定期間（2013〜現在）のランダムな時刻に投稿された i.imgur.com の画像を取得
- **ランダムID方式**：7文字ID（2013年〜）/ 5文字ID（〜2012年頃）を完全ランダム生成（7文字はヒット率約0.1%）
- 存在しないIDは `removed.png`（161×81）にリダイレクトされるので、それを判定して除外
- サーバー不要。`index.html` をブラウザで開くか、GitHub Pages で公開するだけで動作

⚠ 完全ランダムのため不適切な画像が表示される可能性があります。
