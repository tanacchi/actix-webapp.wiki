```sh
$ docker run --rm --name test-postgres2 -e POSTGRES_USER=prochart -e POSTGRES_PASSWORD=postgres postgres:13.2
```

```sh
$ docker cp  ./sql/schema.sql test-postgres2:/docker-entrypoint-initdb.d/schema.sql
```

```sh
$ docker exec test-postgres2 psql -U prochart -f docker-entrypoint-initdb.d/schema.sql
```

- [初期設定](https://qiita.com/sibakenY/items/407b721ad1bd0975bd00)
- [プロジェクトの設定](https://github.com/actix/examples/tree/master/async_pg)

## CoreAPI のデータベースのセットアップ

プロジェクトのルート直下に以下を `.env` として保存  
   '<>' 内は各自で設定
  ```ini
  SERVER_ADDR=0.0.0.0:8080
  PG.USER=<username>
  PG.PASSWORD=<password>
  PG.HOST=localhost
  PG.PORT=5432
  PG.DBNAME=testing_db
  PG.POOL.MAX_SIZE=16
  ```
