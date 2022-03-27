# /hotel-restaurant-reservation, park-restaurant-reservation
* それぞれホテルレストラン、パークレストランの空き状況を取得する
  * 使い方はいずれも同じ
  * 現状、時間帯は指定できない
  * APIをたたいた日付から2か月分の情報をDBから取得して返却する


# INPUT
* GETでアクセス
* パラメタ
  * key : `date` or `restaurant`
    * 返却するJsonについて、日付をキーにする場合は`date`, レストラン名称をキーにする場合は`restaurant`を指定する
    * これら以外の文字列を指定した場合（または`key`を指定しなかった場合）、すべての情報がリストとして返却される
  

# OUTPUT
下記の形式のJsonのリストを返却する。
* `date-str`: 対象の日付。YYYY-MM-DD 形式。
* `type-str`: レストランのタイプ。`hotel` または `park` のいずれか。
* `name`: レストランの名前
* `status`: 予約可能な場合true, そうでない場合false

# サンプルレスポンス
/hotel-restaurant-reservation?key=restaurant
```
{
    "シェフ・ミッキー": [
        {
            "date-str": "2022-03-27",
            "type-str": "hotel",
            "name": "シェフ・ミッキー",
            "status": false
        },
        {
            "date-str": "2022-03-28",
            "type-str": "hotel",
            "name": "シェフ・ミッキー",
            "status": false
        },
        {
            "date-str": "2022-03-29",
            "type-str": "hotel",
            "name": "シェフ・ミッキー",
            "status": true
        },
...
    ],
    "エンパイア・グリル": [
        {
            "date-str": "2022-03-27",
            "type-str": "hotel",
            "name": "エンパイア・グリル",
            "status": false
        },
        {
            "date-str": "2022-03-28",
            "type-str": "hotel",
            "name": "エンパイア・グリル",
            "status": false
        },
        {
            "date-str": "2022-03-29",
            "type-str": "hotel",
            "name": "エンパイア・グリル",
            "status": true
        },
...
]
```

/hotel-restaurant-reservation?key=date
```
{
    "2022-03-27": [
        {
            "date-str": "2022-03-27",
            "type-str": "hotel",
            "name": "シェフ・ミッキー",
            "status": false
        },
        {
            "date-str": "2022-03-27",
            "type-str": "hotel",
            "name": "エンパイア・グリル",
            "status": false
        },
        {
            "date-str": "2022-03-27",
            "type-str": "hotel",
            "name": "ハイピリオン・ラウンジ（期間限定ケーキセット限定）",
            "status": false
        },
...
    ],
    "2022-03-28": [
        {
            "date-str": "2022-03-28",
            "type-str": "hotel",
            "name": "シェフ・ミッキー",
            "status": true
        },
        {
            "date-str": "2022-03-28",
            "type-str": "hotel",
            "name": "エンパイア・グリル",
            "status": false
        },
        {
            "date-str": "2022-03-28",
            "type-str": "hotel",
            "name": "ハイピリオン・ラウンジ（期間限定ケーキセット限定）",
            "status": false
        },
...
]
          
```

/hotel-restaurant-reservation
```
[
    {
        "date-str": "2022-03-27",
        "type-str": "hotel",
        "name": "シェフ・ミッキー",
        "status": false
    },
    {
        "date-str": "2022-03-27",
        "type-str": "hotel",
        "name": "エンパイア・グリル",
        "status": false
    },
    {
        "date-str": "2022-03-27",
        "type-str": "hotel",
        "name": "ハイピリオン・ラウンジ（期間限定ケーキセット限定）",
        "status": false
    },
    {
        "date-str": "2022-03-27",
        "type-str": "hotel",
        "name": "ハイピリオン・ラウンジ（「キングダム ハーツ」スペシャルケーキセット限定）",
        "status": false
    },
    {
        "date-str": "2022-03-27",
        "type-str": "hotel",
        "name": "チックタック・ダイナー（ブレッドセレクション限定）",
        "status": false
    },
```