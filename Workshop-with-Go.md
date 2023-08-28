# Working with Go
* Echo :: web framework
* Working with Docker and Docker compose
* Database :: PostgreSQL
* Testing

## Start Database
Start database
```
$docker compose build
$docker compose up -d db
$docker compose ps

NAME                       IMAGE               COMMAND                  SERVICE             CREATED              STATUS              PORTS
04-hello-postgresql-db-1   postgres            "docker-entrypoint.s…"   db                  About a minute ago   Up About a minute   0.0.0.0:5432->5432/tcp
```

## Start API server with Docker compose
```
$docker compose build
$docker compose up -d api
```

Testing API
* http://localhost:1323/hello


