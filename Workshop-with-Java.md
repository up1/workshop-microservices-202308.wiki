## Workshop with Java
  * Java 17
  * Apache Maven
  * Deploy WAR file to Apache Tomcat

## 1. Build
```
$mvnw clean package
```

## 2. Build and run with Docker

Dockerfile
```
FROM tomcat:10.1.13-jre17-temurin-jammy
WORKDIR /app
COPY ./target/*.war /usr/local/tomcat/webapps/demo.war
EXPOSE 8080
```