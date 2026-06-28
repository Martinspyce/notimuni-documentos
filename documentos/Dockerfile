# --- Etapa 1: Build ---
FROM maven:3.9.7-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests -B

# --- Etapa 2: Runtime ---
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8088
ENTRYPOINT ["java", "-jar", "app.jar"]

ENTRYPOINT ["java", "-Dspring.datasource.url=jdbc:postgresql://postgres-documentos:5432/postgres", "-Dspring.datasource.username=postgres", "-Dspring.datasource.password=dtNyech43Sr3gJLQyflCYw1AVVWzXXmD93bwH6jUzz7NbSeJETjogvXrSm7s8bJP", "-jar", "app.jar"]
