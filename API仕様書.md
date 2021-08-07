# /search
経路探索を実行する。

## INPUT
POSTでアクセスする。入力Jsonの仕様を下記に記載する。

（任意パラメタは[]で囲んでいる。それ以外は必須パラメタ。）
* **wait-time-mode** : "real" or "mean"
  * リアルタイム待ち時間を使用するか、平均待ち時間を使用するかを指定する
* **specified-time** : "hh:mm" 形式の文字列
  * 指定時刻
* **walk-speed** : "slow" or "normal" or "fast"
  * 個別経路の移動速度を指定する
* **start-spot-id** : int
  * スタートスポットIDを指定する
    * 将来的には緯度経度を指定して現在地からの探索もやりたいが、いったんスポットIDのみの指定にする
* **goal-spot-id** : int
  * ゴールスポットIDを指定する
* **spots** : list(object)
  * 経由するスポットの情報
  * 最低1つ以上指定しないとエラー
  * listの各オブジェクトの仕様は下記の通り
    * **spot-id** : int
      * スポットID
    * [**desired-arrival-time**] : "hh:mm" 形式の文字列
      * 到着時刻指定
      * スポットがattraction, greeting, restaurant, place の場合に指定可能
    * [**stay-time**] : int(分)
      * 滞在時間
      * スポットがrestaurant, shopの場合に指定可能
    * [**specified-wait-time**] : int(分)
      * 指定待ち時間
      * スポットがshowの場合に指定可能
      * ショーが開始する何分前に到着するかを指定する

サンプルリクエスト
```
{
	"wait-time-mode": "real",
	"specified-time": "9:30",
	"walk-speed": "slow",
	"start-spot-id": "100",
	"goal-spot-id": "30",
	"spots": [
		{
			"spot-id": 8,
			"desired-arrival-time": "11:00"
		},
		{
			"spot-id": 13
		},
		{
			"spot-id": 0
		},
		{
			"spot-id": 60,
			"stay-time": 300
		}
	]
}
```
## OUTPUT
* Todo:記載する

# /spot/list
スポットの情報を返却する。

## INPUT
入力パラメタなし。GETでアクセスする。

## OUTPUT
### 全体的な構成
* 下記の6つのスポットタイプがkeyになっており、valueがそれぞれのスポット一覧のリストになっている
  * attraction, restaurant, shop, place, show, greeting
### 属性一覧
* `spot-id` : int
  * 
* `name`
* `short-name`
* `lat`
* `lon`
* `play-time`
* `url`
* `menu-url`
* `can-reserve`
* `area`
* `menu-type`
* `speed-thrill`
* `enable`
* `wait-time`
* `mean-wait-time`
* `sp-status`
* `budget-day`
* `budget-night`
* `seats` : string
* `start-time`
* `character`