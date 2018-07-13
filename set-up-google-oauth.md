## 1. 
composer update する。

これはgoogle oauthのライブラリをインストールするためにやる必要があります。

すでにインストールされていれば不要です。

## 2.
http://curl.haxx.se/ca/cacert.pem

からcacert.pemをダウンロードし、phpフォルダに入れる。

php.iniを開いて、

;curl.cainfo

と書かれた場所を

curl.cainfo = "cacert.pemのパス"(例:　"C:\php\cacert.pem")

と書き換える

## 3
共有ドライブにあるプロジェクト用のアカウントを見て、ログインする。

ログインしたらここにアクセスし、クライアントID、クライアント シークレットを確認する

https://console.cloud.google.com/apis/credentials/oauthclient/949038812330-34s4ssp4u4hprg657tchs5binkk5mhed.apps.googleusercontent.com?project=gentle-voltage-209614&authuser=4&hl=ja

## 4 
.envに以下を追記する

GOOGLE_OAUTH_CLIENT_ID=確認したクライアントID

GOOGLE_OAUTH_CLIENT_SECRET=確認したクライアント シークレット

## 5
php artisan serveする

http://localhost:8000/oauth

にアクセスする
