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
  * イベントの所要時間[分]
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
* `description`: string
  * 対象スポットの説明文
  * 対象：すべてのスポット