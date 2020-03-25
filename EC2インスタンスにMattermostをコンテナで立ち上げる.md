### 前提条件
docker   

### mattermost-preview
```
docker run -v mattermost-mysql:/var/lib/mysql -v mattermost:/mm/mattermost \
--name mattermost-preview -d --publish 8065:8065 --add-host dockerhost:127.0.0.1 mattermost/mattermost-preview
```
