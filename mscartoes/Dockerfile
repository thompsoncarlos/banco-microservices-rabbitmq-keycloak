FROM maven:3.8.5-openjdk-11 as build
WORKDIR /app
COPY . .
RUN mvn clean package -DskipTests

FROM openjdk:11
WORKDIR /app
COPY --from=build ./app/target/*.jar ./app.jar
ENTRYPOINT java -jar -Dspring.profiles.active=production app.jar

ARG RABBITMQ_SERVER=thompson-rabbitmq
ARG EUREKA_SERVER=localhost

# Run with Production Profile
# ENTRYPOINT java -jar -Dspring.profiles.active=production app.jar

# Run with Local Profile
# ENTRYPOINT java -jar app.jar