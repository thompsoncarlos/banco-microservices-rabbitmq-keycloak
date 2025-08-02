# Emissão de Cartões Bancários: Microservices, Mensageria e Conteiner: 

Este projeto faz parte do curso Domine Microservicos e Mensageria com Spring Cloud e Docker, atualizado para Spring Boot 3 e JDK 21 LTS, focado em microservices com Java, Spring Cloud e Docker.

<img src="./img/spring_eurekaserver.png" width="500px" height="300px">

## Tópicos

- Módulos Spring Cloud/Boot
- Arquitetura de microservices
- Service Discovery (Eureka)
- API Gateway
- Balanceamento de carga
- Comunicação síncrona (OpenFeign) e assíncrona
- Mensageria com RabbitMQ
- Authorization Server com Keycloak
- Imagens e containers Docker
- Réplicas de microservices

## Links Úteis

- [Curso Udemy: Domine Microservicos e Mensageria com Spring Cloud e Docker](https://www.udemy.com/share/106DbA3@_oNRC0QZz7A2DGMpIup1LAjR68MRx4FkBPJomCwUtVIkxCzPZbtPAEcarliQdM0p/)
- [Discovery Server Eureka](https://cloud.spring.io/spring-cloud-netflix/multi/multi_spring-cloud-eureka-server.html)
- [Spring Initializer](https://start.spring.io/)
- [Spring Cloud Gateway](https://spring.io/projects/spring-cloud-gateway)
- [Spring Doc / OpenAPI](https://springdoc.org/)
- [RabbitMQ](https://www.rabbitmq.com/)
- [Keycloak](https://www.keycloak.org/getting-started/getting-started-docker)
- [Docker Hub](https://hub.docker.com/)

## Comandos Docker Úteis

### RabbitMQ
```sh
docker run --name cursomsrabbitmq -it --rm -p 5672:5672 -p 15672:15672 rabbitmq:3.9-management
```

### Keycloak
```sh
docker run --name cursomskeycloak -p 127.0.0.1:8081:8080 -e KEYCLOAK_ADMIN=admin -e KEYCLOAK_ADMIN_PASSWORD=admin quay.io/keycloak/keycloak:18.0.0 start-dev
```

### Dockerfile Exemplo
```dockerfile
FROM maven:3.8.5-openjdk-11 as build
WORKDIR /app
COPY . .
RUN mvn clean package -DskipTests

FROM openjdk:11
WORKDIR /app
COPY --from=build ./app/target/*.jar ./app.jar
EXPOSE 8761
ENTRYPOINT java -jar app.jar
```

### Buildar e Executar Imagem Docker

- Buildar imagem:
  ```sh
  docker build --tag mscourse-eurekaserver-image .
  ```
- Remover imagem:
  ```sh
  docker image rm mscourse-eurekaserver-image
  ```
- Listar imagens:
  ```sh
  docker images
  ```
- Rodar container:
  ```sh
  docker run --name mscourse-eurekaserver-container -p 8761:8761 mscourse-eurekaserver-image
  ```
- Remover container:
  ```sh
  docker container rm mscourse-eurekaserver-container
  ```
- Criar rede Docker:
  ```sh
  docker network create mscourse-network
  ```
- Rodar Keycloak e RabbitMQ na rede:
  ```sh
  # Keycloak
  docker run --name thompson-keycloak -p 8081:8080 -e KEYCLOAK_ADMIN=admin -e KEYCLOAK_ADMIN_PASSWORD=admin --network thompson-network quay.io/keycloak/keycloak:18.0.0 start-dev
  # RabbitMQ
  docker run --name thompson-rabbitmq -p 5672:5672 -p 15672:15672 --network thompson-network rabbitmq:3.9-management
  ```

---


