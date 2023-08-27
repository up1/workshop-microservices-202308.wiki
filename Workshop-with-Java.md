## Workshop with Java
  * Java 17
  * Apache Maven
  * Deploy WAR file to Apache Tomcat

## 1. Build WAR file
```
$mvnw clean package
```

## 2. Build and run with Docker compose

Dockerfile
```
FROM tomcat:10.1.13-jre17-temurin-jammy
WORKDIR /app
COPY ./target/*.war /usr/local/tomcat/webapps/demo.war
EXPOSE 8080
```

docker-compose.yml
```
version: "3"
services:
  java:
    build: ./api_java
    ports:
      - 8080:8080
```

Build image
```
$docker compose build java
```

Create container
```
$docker compose up -d java

$docker compose ps
$docker compose logs --follow
```

Testing API
* http://localhost:8080/demo/hi


