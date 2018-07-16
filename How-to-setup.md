まず、cmdを開きます。
プロジェクトを作りたい場所にcdします。

git clone https://github.com/elipmoc/OiCBook.git
します。

するとプロジェクトが出来上がります。

cd OiCBook

laravelだけ入ってないので、

composer install

して、laravelを各自インストールします。

このcomposer installは何かと言うと、

composer.jsonファイルに書かれていて、かつまだそれが用意されていないファイルをインストールして、依存を解決してくれるすげーコマンドです。

composer.jsonというのは、プロジェクトに必要なファイルが記されたファイルです。

composer installが終わったら

php artisan key:generateで暗号化キーの作成。

そしてvscodeでプロジェクトを開いて、いつもどおりphp artisan serveして確認してください。

