### 前提条件
Amazon Linux AMI (EC2)   
ec2-user  

### パッケージを最新にする
```
$ sudo yum update -y
```

### dockerをインストール
```
$ sudo yum install -y docker
```

### dockerサービス起動
```
$ sudo systemctl start docker
$ sudo systemctl status docker
```

### ec2-user を docker グループに追加
```
$ sudo su
# grep -i docker /etc/group
# gpasswd -a ec2-user docker
# grep -i docker /etc/grout
# exit
```

### docker-compose インストール
```
$ sudo su
$ curl -L --fail https://github.com/docker/compose/releases/download/1.22.0/run.sh > /usr/local/bin/docker-compose
$ chmod +x /usr/local/bin/docker-compose
$ exit

## /usr/local/bin をPATHに追加
$ vim .bash_profile
$ . .bash_profile
```



