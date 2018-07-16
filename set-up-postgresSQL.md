1.

.envに

DB_CONNECTION=

DB_HOST=

DB_PORT=

DB_DATABASE=

DB_USERNAME=

DB_PASSWORD=

みたいなのがあるので

DB_CONNECTION=pgsql

DB_HOST=127.0.0.1

DB_PORT=5432

DB_DATABASE=oicbook（任意のDB名。例はoicbook）

DB_USERNAME=postgres（これではない可能性がある）

DB_PASSWORD=ユーザーのパスワード

と書く。

2.

postgresSQLにシェルでアクセスして、

.envに書いたユーザー名でログインし、

DB_DATABASEのとこで決めたDB名のDBを作成する。

3.

php artisan migrate で成功したらOK
