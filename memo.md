# 20210101

* install nginx to ec2 instance  
```
sudo amazon-linux-extras install nginx1
```







# 20201229

EC2インスタンス作成  

certbot install, get cert  
```
sudo amazon-linux-extras install epel
yum install certbot

certbot certonly --manual --domain fukuda.tk --email tetsuyaf1100@gmail.com --agree-tos --manual-public-ip-logging-ok --preferred-challenges dns
```

freenom.com でTXTレコード編集  
```
dig -t txt _acme-challenge.fukuda.tk
```

httpd  
```
yum install httpd mod_ssl
vim /etc/httpd/conf.d/ssl.conf

ln -s /etc/letsencrypt/live live

vim /etc/letsencrypt/letsencrypt-renew.sh
chmod 700 /etc/letsencrypt/letsencrypt-renew.sh

crontab -e
0 3 * * * /etc/letsencrypt/letsencrypt-renew.sh

systemctl start httpd
systemctl enable httpd
```