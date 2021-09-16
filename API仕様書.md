# /search
* 経路探索を実行する
* 現在は巡回経路探索のみだが、のちのち普通の経路探索も実装する方針

## INPUT
POSTでアクセスする。入力Jsonの仕様を下記に記載する。

（任意パラメタは[]で囲んでいる。それ以外は必須パラメタ。）
* `specified-time` : "hh:mm" 形式の文字列
  * 指定時刻
* `start-today` : 文字列(`true` or `false`)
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
	"wait-time-mode": "real",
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
    * `arrival-time`: hh:mm 形式の文字列
      * 該当スポットの到着時刻
    * `depart-time`: hh:mm 形式の文字列
      * 該当スポットの出発時刻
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
      * 到着希望時刻よりも早くスポットに到着した場合に発生する余分な待ち時間(秒)
      * 余分な待ち時間が発生しない場合0が格納される

# /spot/list
* スポットの情報を返却する
* 動的な情報はGAS APIで取得するためやや動作が重い
  * 連続してAPIが叩かれた場合一定期間内であればキャッシュが効くので動作が軽くなる

## INPUT
GETでアクセスする。入力パラメタなし。

## OUTPUT
### 全体的な構成
* 下記の6つのスポットタイプがkeyになっており、valueがそれぞれのスポット一覧のリストになっている
  * attraction, restaurant, shop, place, show, greeting
### 属性一覧
* `spot-id` : int
  * スポットのユニークなID
    * showについては時間帯が異なるものにも同じスポットIDが割り当てられているため注意
  * 対象：すべてのスポット
* `name` : string
  * スポットの名称
  * 対象：すべてのスポット
* `short-name` : string
  * スポットの短縮名称
  * 対象：すべてのスポット
* `lat` : string
  * スポットの緯度（世界測地系、度）
  * 対象：すべてのスポット
* `lon` : string
  * スポットの経度（世界測地系、度）
  * 対象：すべてのスポット
* `play-time` : int
  * イベントの所要時間[秒]
  * 対象：attraction, show, greeting
* `url` : string
  * 対象スポットの公式URL
  * 対象：placeの一部のスポット（ミッキー広場、アクアスフィア）を除くすべてのスポット
* `menu-url` : string
  * 対象レストランの公式メニューURL
  * 対象：restaurant
* `can-reserve` : string(`true` or `false`)
  * 該当レストランが予約可能か否か（`true`であれば予約可）
  * 対象：restaurant
* `area` : string
  * 該当スポットが存在するエリア。下記のいずれかが入る
    * メディテレーニアンハーバー
    * アメリカンウォーターフロント
    * アラビアンコースト
    * ミステリアスアイランド
    * ロストリバーデルタ
    * マーメイドラグーン
    * ポートディスカバリー
  * 対象：すべてのスポット
  * 備考
    * いったんこのような形式にしているが、今後この属性をキーにするなどフロントの仕様に合わせてJsonの構造を変化させる可能性あり
* `menu-type` : array-like
  * 該当のレストランで提供しているメニューの形式・種類
  * 対象：restaurant
* `speed-thrill` : string(`true` or `false`)
  * 該当のアトラクションがスピードやスリル系かのフラグ
  * 対象：attraction
* `enable` : string(`true` or `false`)
  * 該当のスポットが営業中かどうかのフラグ
    * `false`の場合、該当スポットの営業が終日中止であることを表す
  * 対象：attraction, restaurant, show, greeting
* `wait-time` : int
  * 該当スポットのリアルタイム待ち時間(分)
  * 営業時間外や、システム調整などで一時サービスが停止している場合は `-1` が入る
  * 対象：attractioin, restaurant, greeting
* `mean-wait-time` : int
  * 該当スポットの平均待ち時間(分)
    * 過去1週間の有効待ち時間(0と-1を除いた待ち時間値)の平均値
  * 対象：attraction, restaurant, greeting
* `timespan-mean-wait-time` : dict(str -> int)
  * 該当スポットの時間帯ごとの平均待ち時間(分)
    * 過去1週間の有効待ち時間(0と-1を除いた待ち時間値)の平均値
  * 対象：attraction, restaurant, greeting
* `sp-status` : string
  * 該当スポットのスタンバイパスのステータス
    * スタンバイパスがそもそも発行されないアトラクションの場合は「SP情報なし」という文字列が入る
  * 対象：attraction
* `status` : attraction
  * 該当アトラクションのステータス
  * スクレイピング先のステータス文言を引っ張ってきているだけなので、いまいち仕様が不透明（使えたら使うというイメージでいる）
  * 対象：attraction, restaurant, greeting
* `budget-day` : string
  * 該当レストランの昼間予算
  * 対象：restaurant
* `budget-night` : string
  * 該当レストランのディナー予算
  * 対象：restaurant
* `seats` : string
  * 該当レストランの座席数
    * 座席がない場所（ワゴン販売など）の場合 `None` という値が入る
  * 対象：restaurant
* `start-time` : string
  * 該当スポットの開始時刻（ショーの場合はショーの開始時刻）
  * 対象：attraction, restaurant, show, greeting
    * 備考：閉演中はこの値が空文字列になっている場合があるため注意
* `end-time` : string
  * 該当スポットの終了時刻
  * 対象：attraction, restaurant, show, greeting
* `character` : string
  * 該当のグリーティングで会えるキャラクター
  * 対象：greeting
* `next-start-time` : hh:mm形式の文字列
  * 次のショーが何時に始まるか
  * 対象：show
* `start-time-list`: array-like(hh:mm形式の文字列)
  * 該当ショーの開始時刻一覧
  * 対象：show
    * 備考：閉演時間中は空のリストが返ってくるので注意