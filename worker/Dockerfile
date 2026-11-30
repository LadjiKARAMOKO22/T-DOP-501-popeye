FROM maven:3.9-eclipse-temurin-25 AS build

WORKDIR /app

COPY pom.xml .

RUN mvn --batch-mode dependency:go-offline

COPY src ./src

RUN mvn --batch-mode package

FROM eclipse-temurin:25-jre

WORKDIR /app

RUN useradd --system --no-create-home appuser

COPY --from=build /app/target/worker-jar-with-dependencies.jar ./worker.jar

USER appuser

EXPOSE 80

CMD ["java", "-jar", "worker.jar"]
