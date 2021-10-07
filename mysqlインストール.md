wip

### mysqlインストール
公式
https://dev.mysql.com/doc/refman/5.6/ja/linux-installation-yum-repo.html

* リポジトリ追加  
```
yum localinstall https://dev.mysql.com/get/mysql80-community-release-el7-3.noarch.rpm
```
* リポジトリ確認  
```
ll /etc/yum.repos.d/mysql*
```

* インストール  
```
yum info mysql-community-server
yum install mysql-community-server
```

* 起動  
```
mysqld --version
systemctl start mysqld
systemctl status mysqld
systemctl enable mysqld
```

* login  
```
cat /var/log/mysqld.log | grep root
mysql -u root -p

ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password;

```

### mysql削除
```
systemctl stop mysqld
rpm -qa | grep -i mysql
yum remove mysql*

rm -rf /var/lib/mysql
rm /etc/my.cnf
```

### passwordなしでログイン
```
■ mysqldを停止
# systemctl stop mysqld
■ MYSQLD_OPTSでパスワード認証を無効化
# systemctl set-environment MYSQLD_OPTS="--skip-grant-tables"
■ mysqldを起動
# systemctl start mysqld

mysql -u root

■ mysqldを停止
# systemctl stop mysqld
■ MYSQLD_OPTSの設定を元に戻す
# systemctl set-environment MYSQLD_OPTS=""
■ mysqldを起動
# systemctl start mysqld
```




