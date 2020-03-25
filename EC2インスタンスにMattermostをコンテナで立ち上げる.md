### 前提条件
docker  
docker-compose  

### Mattermost-preview
mattermost-preview dockerの場合
```
docker run --name mattermost-preview -d --publish 8065:8065 --add-host dockerhost:127.0.0.1 mattermost/mattermost-preview
```

mattermost-preview docker-compose.ymlの場合
```
mkdir mattermost
cd $_
vim docker-compose.yml

cat docker-compose.yml
version: "2"

services:
  mattermost:
    restart: unless-stopped
    image: docker.io/mattermost/mattermost-preview:5.9.0
    container_name: mattermost_test
    environment:
      - no_proxy=127.0.0.1,localhost
    volumes:
      - ./mattermost-mysql:/var/lib/mysql
      - ./mattermost-conf:/mm/mattermost/config
      - ./mattermost-logs:/mm/mattermost/logs
      - ./mattermost-data:/mm/mattermost/mattermost-data
    ports:
      - "8065:8065"

docker-compose up -d
```






