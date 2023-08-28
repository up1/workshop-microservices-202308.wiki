## Workshop with Python
  * Python 3
  * FastAPI
  * Deploy with Docker

## 1. Build and run with Docker compose

Dockerfile
```
FROM python:3.9.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 8000
CMD python main.py
```

docker-compose.yml
```
version: "3"
services:
  python:
    build: ./python_fastapi
    ports:
      - 8000:8000
```

Build image
```
$docker compose build python
```

Create container
```
$docker compose up -d python

$docker compose ps
$docker compose logs --follow
```

Testing API
* http://localhost:8000
* http://localhost:8000/chain

## Distributed Tracing 
* OpenTelemetry
* Jaeger

Build
```
$docker compose -f docker-compose-python.yml build
```

Create containers
```
$docker compose -f docker-compose-python.yml up -d cassandra
$docker compose -f docker-compose-python.yml ps

$docker compose -f docker-compose-python.yml up -d cassandra-schema
$docker compose -f docker-compose-python.yml ps

$docker compose -f docker-compose-python.yml up -d jaeger-collector
$docker compose -f docker-compose-python.yml ps

$docker compose -f docker-compose-python.yml up -d otel-collector
$docker compose -f docker-compose-python.yml ps

$docker compose -f docker-compose-python.yml up -d  jaeger-query
$docker compose -f docker-compose-python.yml ps

$docker compose -f docker-compose-python.yml up -d
$docker compose -f docker-compose-python.yml ps
```


Go to jeager UI
* http://localhost:16686/

Testing API
* http://localhost:8000/chain

### Reference Websites
* https://github.com/blueswen/fastapi-jaeger

