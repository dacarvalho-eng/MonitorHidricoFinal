FROM ubuntu:latest AS build

RUN apt-get update
RUN apt-get install openjdk-17-jdk -y
COPY . .

RUN apt-get install maven -y
RUN mvn clean install

FROM openjdk:17-jdk-shipilev/openjdk
EXPOSE 8081

COPY --from=build /target/monitor-0.0.1-SNAPSHOT.jar monitor.jar

ENTRYPOINT ["java","-jar","/monitor.jar"]