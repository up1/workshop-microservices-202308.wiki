## Workshop with Service Discovery
  * [Consul](https://www.consul.io/)
  * Deploy with Docker

## 1. Run with Docker compose

docker-compose.yml
```
version: "3"
services:
  consul:
    image: consul:1.15.4
    ports:
      - 8500:8500
    volumes:
      - ./data:/consul/config
```

Config services

Java.json
```
{
    "service": {
        "name": "java",
        "tags": [
            "java"
        ],
        "address": "java",
        "port": 8080,
        "check": {
            "id": "java",
            "name": "Consul DNS TCP on port 8080",
            "tcp": "java:8080",
            "interval": "10s",
            "timeout": "1s"
        }
    }
}
```

Create container
```
$docker compose up -d consul

$docker compose ps
$docker compose logs --follow
```

Access to Web UI
* http://localhost:8500


## Monitoring Uptime of service with [Kuma](https://github.com/louislam/uptime-kuma)

docker-compose.yml
```
version: "3"
services:
  uptime-kuma:
    image: louislam/uptime-kuma:1
    ports:
      - 127.0.0.1:3001:3001
    volumes:
      - ./kuma_data:/app/data
```

Run
```
$docker compose up uptime-kuma
```

Access to Web UI
* http://localhost:3001
