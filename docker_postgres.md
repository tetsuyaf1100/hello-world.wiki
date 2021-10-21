### docker postgres

```
docker run --name postgres -e POSTGRES_PASSWORD=postgres -p 15432:5432 -d postgres

psql -U postgres -h localhost -p 15432

```