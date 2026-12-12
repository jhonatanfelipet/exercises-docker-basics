FROM amazoncorretto:8-alpine-jdk
EXPOSE 8080
WORKDIR /app

COPY .mvn/ .mvn
COPY mvnw pom.xml ./

RUN chmod +x mvnw

COPY src ./src
RUN ./mvnw package 

ENTRYPOINT ["java", "-jar", "./target/docker-example-1.1.3.jar"]
