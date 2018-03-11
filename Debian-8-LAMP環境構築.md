MySQLモジュールを実行可能な環境をDebianで作ろうと思ったらDebian 9からはphp7とMariaDBしかインストールできないじゃないか。

しょうがないから、Debian 8でLAMP環境を構築するインストール手順を書いておく。  
Debian 8のサポート期間はもうすぐ切れるから1年ぐらいしかもたない手順だ。

1. Debian 8インストーラの入手
https://www.debian.org/releases/jessie/debian-installer/  

3. パッケージのアップデート
```
su -
apt update
apt list --upgradable
apt upgrade
```

4. MySQL 5.5のインストール
```
su -
apt install mysql-server
```

5. PHP 5.6とApatch2のインストール  
PHP 5.6のインストールと一緒にApache2もインストールされたようだ。
```
apt install php5
```
