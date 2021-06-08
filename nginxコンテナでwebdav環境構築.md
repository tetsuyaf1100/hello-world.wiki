```
ionelmc/webdav

mkdir /root/webdav
docker run --restart always --detach --name webdav --publish 7000:8080 \
           --env WEBDAV_USERNAME=myuser --env WEBDAV_PASSWORD=mypassword \
           --env UID=$UID --volume /root/webdav:/media ionelmc/webdav
```