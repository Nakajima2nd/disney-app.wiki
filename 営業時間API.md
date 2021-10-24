# /business-hours
* パークの営業時間を返す
* 裏でDBにアクセスしているのでやや重め
  * `/spot/list` とかをたたいた後なら、キャッシュが効くのですぐに結果が返ってくる

# INPUT
* GET
* リクエストパラメタなし

# OUTPUT
* `open-time` : "hh:mm" 形式の文字列
  * 開園時間
* `close-time` : "hh:mm" 形式の文字列
  * 閉演時間