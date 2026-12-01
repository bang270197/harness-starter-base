# Architecture — overview

*Example stub. Describe how this service is actually built; the owning agent reads this first.*

- **Shape:** a layered Spring Boot REST service — `controller` → `service` → `repository`. Controllers handle HTTP and validation only; business logic lives in services; repositories (Spring Data JPA) own persistence.
- **Packages:** one package per bounded context under `com.example.app/<context>/` (e.g. `todo`), each with `controller`, `service`, `repository`, `domain`, `dto` sub-packages. Cross-cutting code (error handling, security, config) lives in `com.example.app/common/`.
- **Data:** PostgreSQL. Schema changes go through **Flyway** migrations in `src/main/resources/db/migration/` (`V<n>__<description>.sql`), versioned and forward-only. Never edit an applied migration; add a new one. Hibernate `ddl-auto` is `validate`, never `update`.
- **API surface:** JSON over REST. Request/response bodies are **DTOs** (Java records), never JPA entities. DTOs are the contract.
- **Auth:** token-based (Spring Security, stateless); permissions enforced at the controller/route boundary with method security.
- **Errors:** a single `@RestControllerAdvice` maps exceptions to a typed error body (`code`, `message`, `details`) and the right HTTP status.
- **Config:** `application.yml` with profiles (`dev`, `test`, `prod`); secrets come from environment variables, documented in `.env.example`; never commit secrets.
- **Build & run:** `./mvnw verify` builds and runs all tests; `./mvnw spring-boot:run` starts the service on `:8080`; `GET /actuator/health` is the smoke endpoint.

*Last updated: 2026-01-01 — keep this stamp current in the same edit that changes content.*
