FROM maven:3.9.6-eclipse-temurin-17 AS build
WORKDIR /app
COPY pom.xml /parent-pom.xml
RUN mvn install:install-file -Dfile=/parent-pom.xml -DgroupId=org.example -DartifactId=SpringMicroservices -Dversion=1.0-SNAPSHOT -Dpackaging=pom
COPY microservice-student/pom.xml .
COPY microservice-student/src ./src
RUN mvn clean package -DskipTests

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8090
ENTRYPOINT ["java", "-jar", "app.jar"]
