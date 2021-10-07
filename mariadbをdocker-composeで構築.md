### mariadbをdocker composeで構築
* command  
```
mkdir mariadb10.5
cd mariadb10.5/
mkdir db_data
vim docker-compose.yml

docker-compose up -d
docker-compose ps
ls db_data/

docker-compose exec db bash
```
* docker-compose.yml  
```
version: '3'
services:
    db:
        image: mariadb:10.5
        volumes:
          - ./db_data:/var/lib/mysql
        ports:
            - "13306:3306"
        restart: always
        environment:
          MYSQL_ROOT_PASSWORD: root_password
volumes:
    db_data:
```

