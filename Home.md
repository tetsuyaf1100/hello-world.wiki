
docker-compose
```
curl -L https://github.com/docker/compose/releases/download/1.18.0-rc2/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose

chmod +x /usr/local/bin/docker-compose
```

mattermost
```
git clone https://github.com/mattermost/mattermost-docker.git
cd mattermost-docker
git pull
docker-compose build
docker-compose up -d
```

mattermost-preview
```
docker run --name mattermost-preview -d --publish 8065:8065 --add-host dockerhost:127.0.0.1 mattermost/mattermost-preview
```

mattermost docker-compose.yml
```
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
      - "62080:8065"
```






