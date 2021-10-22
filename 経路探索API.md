# /search
* 経路探索を実行する
* 現在は巡回経路探索のみだが、のちのち普通の経路探索も実装する方針
* GETまたはPOSTでアクセスする

## INPUT(POST)
入力Jsonの仕様を下記に記載する。

（任意パラメタは[]で囲んでいる。それ以外は必須パラメタ。）
* `specified-time` : "hh:mm" 形式の文字列
  * 指定時刻
* `start-today` : "true" or "false"
  * 出発時刻が本日か否か
* `walk-speed` : "slow" or "normal" or "fast"
  * 個別経路の移動速度を指定する
* `start-spot-id` : int
  * スタートスポットIDを指定する
    * 将来的には緯度経度を指定して現在地からの探索もやりたいが、いったんスポットIDのみの指定にする
* `goal-spot-id` : int
  * ゴールスポットIDを指定する
* `optimize-spot-order` : "true" or "false"
  * スポットの訪問順序を最適化するか否かを指定する
    * `false` の場合、指定された順番でスポットを訪問する経路が返却される
* `spots` : list(object)
  * 経由するスポットの情報
  * 最低1つ以上指定しないとエラー
  * listの各オブジェクトの仕様は下記の通り
    * `spot-id` : int
      * スポットID
    * [`desired-arrival-time`] : "hh:mm" 形式の文字列
      * 到着時刻指定
      * スポットがattraction, greeting, restaurant, place の場合に指定可能
    * [`stay-time`] : int(分)
      * 滞在時間
      * スポットがrestaurant, shopの場合に指定可能
    * [`specified-wait-time`] : int(分)
      * 指定待ち時間
      * スポットがshowの場合に指定可能
      * ショーが開始する何分前に到着するかを指定する

サンプルリクエスト
```
{
	"start-today": "true",
	"specified-time": "9:30",
	"walk-speed": "slow",
	"start-spot-id": "100",
	"goal-spot-id": "30",
        "optimize-spot-order": "true",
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

## INPUT(GET)
リクエストパラメタの仕様を下記に記載する。<br>
なお、GETのリクエストパラメタはバックエンドの内部でPOSTのJsonに変換される。そのため、POSTでエラーになるリクエストはGETでもエラーになる。（例：show以外のスポットに `specified-wait-time` を指定するなど。）<br>
任意パラメタは[]で囲んでいる。それ以外は必須パラメタ。<br>
* start-spot-id : int 
  * スタート地点のスポットID
* goal-spot-id : int
  * ゴール地点のスポットID
* specified-time : hh:mm 形式の文字列
  * 出発時刻
* spot-ids : スポットID_スポットID_スポットID... の形式の文字列
  * 例：`1_4_5_6`
  * 並び替え対象となるスポットのID
* [walk-speed] : fast/normal/show の文字列
  * 歩く速さ
  * 指定されなかった場合は `normal` が設定される
* [optimize-spot-order] : true/false の文字列
  * スポットの並び順を最適化するか否か
  * 指定されなかった場合は `true` が設定される
* [start-today] : true/false の文字列
  * 出発時刻が本日か否か
  * 指定されなかった場合は `true` が設定される
* [desired-arrival-times] : hh:mm_hh:mm_hh:mm... の形式の文字列
  * スポットの到着希望時刻
  * hh:mmは空でもよい
    * 例：`__12:00_` （スポットが4地点あり、3番目の地点に12:00の時刻指定）
  * 指定されなかった場合は到着希望時刻が設定されない
* [stay-times] : int_int_int... の形式の文字列
  * スポットの滞在時間
  * int は空でもよい
    * 例: `60___60` （スポットが4地点あり、1番目と4番目の地点に60分の滞在時間指定）
  * 指定されなかった場合は滞在時間が設定されない
* [specified-wait-times] : int_int_int... の形式の文字列
  * 指定待ち時間
  * int は空でもよい
    * 例：`_60__` （スポットが4地点あり、2番目の地点に60分の指定待ち時間）
  * 指定されなかった場合は指定待ち時間が設定されない

サンプルリクエスト
```
# 下記リクエストは、POSTのサンプルリクエストと等価
?specified-time=9:30&start-spot-id=100&goal-spot-id=30&start-today=true&optimize-spot-order=true&walk-speed=normal&spot-ids=8_13_0_60&desired-arrival-times=11:00___&stay-times=___300&specified-wait-times=___

# デフォルト値を利用すると下記のようになる
?specified-time=9:30&start-spot-id=100&goal-spot-id=30&spot-ids=8_13_0_60&desired-arrival-times=11:00___&stay-times=___300
```

## OUTPUT
下記に記載しているのはすべて必須で返却される属性。
* `start-time`: "hh:mm" 形式の文字列
  * 出発地の出発時刻
* `goal-time`: "hh:mm" 形式の文字列
  * 目的地の到着時刻
* `park-open-time` : hh:mm形式の文字列
  * ディズニーパークの開園時刻
* `park-close-time` : hh:mm形式の文字列
  * ディズニーパークの閉演時刻
* `violate-desired-arrival-time` : bool
  * 個別経路のうち一つでも到着希望時刻を違反しているものがあれば `true`
* `violate-business-hours` : bool
  * スポットのうち一つでも営業時間前に到着 or 営業時間後に出発しているものがあれば `true@
* `spots` : array-like
  * スポットの情報が、巡回路の中でめぐる順番で返却される
  * 詳細な属性
    * `spot-id` : int
      * スポットID
    * `spot-name` : string
      * スポット名称
    * `short-spot-name` : string
      * スポットの短縮名称
    * `lat` : string
      * スポットの緯度（世界測地系、度）
    * `lon` : string
      * スポットの経度（世界測地系、度）
    * `type` : string
      * スポットの属性
      * attraction, restaurant, shop, place, show, greeting のいずれか
    * `play-time` : int
      * 該当スポットで実際にアトラクションなどに乗っている時間(秒)
    * `wait-time` : int
      * 待ち時間(分)
        * `/search` で指定された待ち時間種別(リアルタイム or 平均)による待ち時間が格納される
    * `stay-time` : int
        * 滞在時間(分)
    * `arrival-time`: hh:mm 形式の文字列
      * 該当スポットの到着時刻
    * `depart-time`: hh:mm 形式の文字列
      * 該当スポットの出発時刻
    * `specified-wait-time-result` : int
      * ユーザ指定の待ち時間(分)
        * ユーザが指定した時間を確保できなかった場合は、ありのままの数値が入る
        * 例：ユーザが場所取りに60分を指定していたとしても、経路がショーの開始時刻30分前に到着するものである場合、specified-wait-timeには30が入る。
    * `violate-business-hours`: bool
      * 該当スポットの営業時間外にスポットに発着した場合 true
    * `violate-desired-arrival-time` : bool
      * 目的地の到着希望時刻を破っている場合 true
* `subroutes` : array-like
  * 個別経路の情報が、巡回路の中でめぐる順番に返却される
  * 詳細な属性
    * `start-spot-id` : int
      * 個別経路のスタートのスポットID
    * `goal-spot-id` : int
      * 個別経路のゴールのスポットID
    * `start-time` : "hh:mm" 形式の文字列
      * 個別経路をスタートする時刻
    * `goal-time` : "hh:mm" 形式の文字列
      * 個別経路のゴール時刻
    * `distance` : int
      * 個別経路の距離(m)
    * `transit-time` : int
      * 個別経路の移動時間(秒)
    * `coords` : array-like
      * 個別経路の形状点列(lat, lon形式)
    * `surplus-wait-time` : int
      * 到着希望時刻よりも早くスポットに到着した場合に発生する余分な待ち時間(分)
      * 余分な待ち時間が発生しない場合0が格納される