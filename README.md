# discussions-service

Java 21 + Spring Boot REST API for AnonCircles. Auth (JWT `engage-auth`), circles, memberships, threads, messages on PostgreSQL.

## Run locally

```bash
# 1. Start Postgres
docker compose up -d

# 2. Copy env template and fill in secrets
cp .env.example .env

# 3. Boot the service (uses Maven Wrapper, no local Maven needed)
./mvnw spring-boot:run
```

Service listens on `http://localhost:4001`. Liveness: `GET /actuator/health`.

## Layout

```
src/main/java/com/anoncircles/discussions/
  controller/   REST controllers (auth, circles, threads, messages)
  service/      Business logic, @Transactional boundaries
  repository/   JdbcTemplate-based repositories
  domain/       Entity records
  dto/          Request/response records
  security/     EngageAuthFilter, security config
  config/       DatasourceConfig and other @Configuration classes
  exception/    Domain exceptions + @ControllerAdvice
  lib/          Pure helpers (JWT, handles, password)
```

Migrations: `src/main/resources/db/migration/` (Flyway runs on boot).
