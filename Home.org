* 実装メモ

** 環境
macOS 10.13.6（17G14019)

** 準備
*** nginxをインストールする
$ brew install nginx

MacとLinuxのファイル置き場は異なります。
ご注意してください。

■ファイルを確認する。
/usr/local/bin/nginx
/usr/local/Cellar/nginx
/usr/local/etc/nginx
/usr/local/opt/nginx
/usr/local/var/homebrew/linked/nginx
/usr/local/var/log/nginx

■静的な資源は
/usr/local/var/www

■Defaultページ
暗黙的ページ
$ ls /usr/local/var/www/index.html 
/usr/local/var/www/index.html

■Configファイル
/usr/local/etc/nginx/nginx.conf

■起動
$ sudo nginx

http://localhost:8080
で/usr/local/var/www/index.html　の情報を確認できます。

■停止
$ sudo nginx -s stop

■再起動
$ sudo nginx -s reload


** ソース管理
** Dockerインストール
** Dockerでコンパイル
** DockerでAPPを立ち上げ
** Dockerコマンド
取得済みのイメージを確認する
=$ docker images=

コンテナが作成されプロセスを監視する
=$docker ps=

コンテナ作成
=$ docker run --name my-nginx -d -p 8080:80 nginx:latest=

-d・・・バックグラウンドでDockerコンテナを実行
-p・・・ポート指定
--name・・・コンテナに名前をつける

** 参照リンク
https://github.com/neuland/micro-frontends/tree/master/2-composition-universal