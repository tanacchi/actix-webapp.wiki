```sh
$ docker run --rm --name test-postgres2 -e POSTGRES_USER=prochart -e POSTGRES_PASSWORD=postgres postgres:13.2
```

```sh
$ docker cp  ./sql/schema.sql test-postgres2:/docker-entrypoint-initdb.d/schema.sql
```

```sh
$ docker exec test-postgres2 psql -U prochart -f docker-entrypoint-initdb.d/schema.sql
```