FROM maven:3.9-eclipse-temurin-17 AS build

WORKDIR /app
COPY pom.xml .
RUN mvn -B dependency:go-offline

COPY src ./src
RUN mvn -B package -DskipTests

FROM eclipse-temurin:17-jre

WORKDIR /app
COPY --from=build /app/target/words.jar .
COPY --from=build /app/target/dependency ./dependency
EXPOSE 8080
CMD ["java", "-jar", "words.jar"]
