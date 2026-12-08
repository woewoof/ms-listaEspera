# RedNorte — Waiting List Service

A Java microservice for managing healthcare waiting list records in the RedNorte academic project.

## Tech stack

- Java 21, Spring Boot 4.0.6
- Spring Data JPA, MySQL and Bean Validation
- Maven, Lombok and Swagger/OpenAPI

## Running locally

Install JDK 21, Maven and MySQL. Configure the datasource in the application's properties or with environment variables. Do not commit real credentials.

```bash
cd ms-listaEspera
mvn spring-boot:run
```

Default port: 8082.

Run tests with `mvn test` from the same directory.

## Related projects

- [RedNorte frontend](https://github.com/woewoof/ms-front)
- [BFF gateway](https://github.com/woewoof/bff)

Collaborative academic project at Duoc UC. The setup commands have not been independently run.
