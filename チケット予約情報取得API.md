# /ticket-reservation
* チケット予約情報を返却する
  * 現状ワンデーパスポートのみサポート
  * APIをたたいた日付から30日分の情報をDBから取得して返却する
* 合わせて舞浜の天気情報を返却する
  * 情報はこちらから取得：https://tenki.jp/leisure/3/15/80/100001/10days.html
  * 現在日時から10日後までをサポートしている。それ以降は無効値が返却される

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
  * `date-str`: 日付。無効値は空文字列。
  * `day-str`: 曜日。無効値は空文字列。
  * `weather-str`: 天気を表す文字列。（例：`晴`）。無効値は空文字列。
  * `high-temp` : 最高気温。無効値は-9999。
  * `low-temp` : 最低気温。無効値は-9999。
  * `chance-of-rain` : 降水確率（％）。無効値は-9999。
  * `wind-speed` : 風速。無効値は-9999。