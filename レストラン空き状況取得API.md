# /restaurant-reservation
* レストラン空き状況を取得する
  * 現状、時間帯は指定できない
  * APIをたたいた日付から2か月分の情報をDBから取得して返却する

# INPUT
* GETでアクセスする。パラメタなし。

# OUTPUT
下記の形式のJsonのリストを返却する。
* `date-str`: 対象の日付。YYYY-MM-DD 形式。
* `type-str`: レストランのタイプ。`hotel` または `park` のいずれか。
* `name`: レストランの名前
* `status`: 予約可能な場合true, そうでない場合false