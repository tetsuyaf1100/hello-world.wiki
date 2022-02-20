### glassfish
* install  
```
sudo su
yum install java-1.8.0-openjdk-devel
alternatives --config java
cd /opt
curl -OL http://mirror.kakao.com/eclipse/glassfish/glassfish-5.1.0.zip
unzip -d /opt glassfish-5.1.0.zip

useradd -p $(perl -e 'print crypt("glassfish", "\$6\$salt03")') glassfish
chown -R glassfish:glassfish glassfish5

vim glassfish5/glassfish/config/asenv.conf
#AS_JAVA="/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.312.b07-1.amzn2.0.2.x86_64/"

glassfish5/bin/asadmin start-domain
```
* access console  
```
ssh -L 4848:localhost:4848 ec2-user@xxx.xxx.xxx.xxx

http://localhost:4848
```
* path  
```
vim ~/.bashrc
export PATH=$PATH:/opt/glassfish5/bin
```

* sample  
```
/opt/glassfish5
wget https://javaee.github.io/glassfish/downloads/quickstart/hello.war
bin/asadmin deploy hello.war

http://xxx.xxx.xxx.xxx:8080/hello


```