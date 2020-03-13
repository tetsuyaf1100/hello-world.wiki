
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