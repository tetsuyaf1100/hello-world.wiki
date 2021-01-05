* install  
```
yum install postgresql-server
psql --version

postgresql-setup initdb
systemctl enable postgresql.service
systemctl start postgresql.service
```

* setting
```
vim /var/lib/pgsql/data/pg_hba.conf

■ 変更前
# "local" is for Unix domain socket connections only
local   all             all                                     peer

■ 変更後
# "local" is for Unix domain socket connections only
local   all             all                                     trust

```