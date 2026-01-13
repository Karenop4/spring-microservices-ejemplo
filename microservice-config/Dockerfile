FROM maven:3.9.6-eclipse-temurin-17 AS build
WORKDIR /app
COPY pom.xml /parent-pom.xml
RUN mvn install:install-file -Dfile=/parent-pom.xml -DgroupId=org.example -DartifactId=SpringMicroservices -Dversion=1.0-SNAPSHOT -Dpackaging=pom
COPY microservice-config/pom.xml .
COPY microservice-config/src ./src
# NOTE: use maven.test.skip to skip both running AND compiling tests; avoids resolving test-only deps during image build
RUN mvn -Dmaven.test.skip=true clean package

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8888
ENTRYPOINT ["java", "-jar", "app.jar"]
