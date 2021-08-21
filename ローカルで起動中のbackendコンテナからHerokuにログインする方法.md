### 概要
* ローカルからHerokuの資産(DBなど)にアクセスするためには `heroku login` コマンドを使ってherokuにログインする必要がある
* 認証情報をローカルに配置しておけば`make`コマンドでログインできるようにしたので、手順を記載する
  * 基本的にローカルでの開発時にherokuにログインする必要はないため、こちらの作業は必須ではない

### 手順
1. `/backend/scripts/.env` ファイルを作成し、下記のようにHerokuの認証情報を記載する。
```
HEROKU_EMAIL=*******@example.com
HEROKU_PASSWORD=**********
```

2. backendコンテナが起動している状態で `make backend-login` コマンドを実行

これでherokuにログインできたので、あとはbackendコンテナに入ってherokuコマンドを実行すればOK

例：
```
# バックエンドコンテナに入る
make backend-sh 

# コンフィグ情報を出力
heroku config -a disney-app-api 
```