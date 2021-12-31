# /ticket-reservation
* チケット予約情報を返却する
  * 現状ワンデーパスポートのみサポート
  * APIをたたいた日付から30日分の情報をDBから取得して返却する

# INPUT
* GETでアクセスする。パラメタなし

# OUTPUT
下記の形式のJsonのリストを返却する。
* `date_str` : 対象の日付
* `last_update` : 更新時刻
* `oneday-pass` : ワンデーパスポートの予約状況
  * `sea` : TDSの予約状況
  * `land` : TDLの予約状況
* weather : 
  * `chance_of_rain` : 降水確率（％）
  * `high-temperature` : 最高気温
  * `low-temperature` : 最低気温
  * `wind-speed` : 風速