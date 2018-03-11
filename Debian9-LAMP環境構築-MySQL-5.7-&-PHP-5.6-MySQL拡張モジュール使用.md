MySQL拡張モジュールを使用した古いプログラムの動作環境を構築するためのメモ

1. パッケージのアップデートの確認
```
$ su -
# apt update
# apt list --upgratable
# apt upgrade
```
2. Debian9 LAMP環境構築

2.1. mysqlインストール
Debian9からMySQLはMariaDBに置き換えられたらしい。
MySQL拡張モジュールからMariaDBには接続できないようなので、Mysql 5.7をインストールできるようにする。

参考リンク  
https://dev.mysql.com/doc/mysql-apt-repo-quick-guide/en/#repo-qg-apt-repo-manual-setup  
https://dbahire.com/how-to-install-mysql-server-on-debian-stretch/

```
$ su -
# wget -O /tmp/RPM-GPG-KEY-mysql https://repo.mysql.com/RPM-GPG-KEY-mysql
# apt-key add /tmp/RPM-GPG-KEY-mysql

# nano /etc/apt/sources.list.d/mysql.list
# deb http://repo.mysql.com/apt/debian/ stretch mysql-5.7
# deb-src http://repo.mysql.com/apt/debian/ stretch mysql-5.7

# apt update
# apt install mysql-server
```

2.2. php インストール
非公式リポジトリからインストールする方法もあるが、誰が運用しているリポジトリかわからない物を使用するのは不安だ。  
https://stackoverflow.com/questions/46378017/install-php5-6-in-debian-9

ソースからビルドするしかないかな。  
http://jp2.php.net/downloads.php#v5.6.34  
http://jp2.php.net/ChangeLog-5.php  
http://www.phppro.jp/phpmanual/install_linux.php  
http://phpinternalsbook-ja.com/build_system/building_php.html  

2.3. apache インストール
```
$ su -
# apt install apatche2
```