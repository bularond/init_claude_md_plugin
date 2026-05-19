# CLAUDE.md — Java Backend (Spring Boot)

## Project context
_Spring Boot HTTP service. Describe what it serves._

## Stack
- Java 21 LTS
- Spring Boot 3.4
- Gradle with Kotlin DSL (`build.gradle.kts`)
- Spring Web (MVC) — or Spring WebFlux for reactive
- Spring Data JPA + Hibernate + PostgreSQL (HikariCP pool)
- Flyway for migrations
- JUnit 5 + AssertJ + Mockito
- Testcontainers for integration tests (real Postgres, not H2)
- Spotless + `palantir-java-format` (or Google Java Format)
- MapStruct for DTO ↔ entity mapping
- Slf4j + Logback for logging

## Setup
```bash
./gradlew build -x test       # initial deps + compile
./gradlew flywayMigrate       # apply migrations
```

## Common tasks
```bash
./gradlew bootRun             # dev server, :8080
./gradlew test                # unit + integration
./gradlew test --tests '*UserServiceTest*'
./gradlew spotlessApply       # auto-format
./gradlew check               # lint + tests
./gradlew bootJar             # production fat jar
```

## Conventions
- **Constructor injection only.** No `@Autowired` on fields — they're untestable and hide dependencies. Use `final` fields + a generated constructor.
- **Records for DTOs**, classes for JPA entities (JPA needs a no-arg constructor and mutable fields).
- **Layering** — `controller/` → `service/` → `repository/`. Controllers handle HTTP only; services own business logic and transactions.
- **DTOs at the boundary** — never return JPA entities from controllers (LazyInitializationException, leaked internals).
- **Validation via Jakarta Bean Validation** — `@Valid` on request bodies, `@NotNull` / `@Size` on DTO fields.
- **Transactions on services**, not controllers or repositories. `@Transactional` at the service method level.
- **Avoid N+1** — use `@EntityGraph` or explicit JPQL with `JOIN FETCH`. Verify with Hibernate query logging in dev.
- **Profiles** — `application.yml`, `application-dev.yml`, `application-prod.yml`. Activate via `SPRING_PROFILES_ACTIVE`.
- **Secrets via env** — `${DB_PASSWORD}` in `application.yml`, never literal values.
- **Tests** — `@SpringBootTest` only when you need the full context; prefer `@WebMvcTest` / `@DataJpaTest` slices for speed.

## Where things live
- `src/main/java/<package>/` — application code.
- `src/main/resources/application.yml` — config.
- `src/main/resources/db/migration/` — Flyway `V1__init.sql`, etc.
- `src/test/java/` — tests, mirroring main package structure.
- `build.gradle.kts` — build config.

## Gotchas
- Hibernate lazy loading outside a transaction throws `LazyInitializationException` — fetch what you need inside the service.
- `@Transactional` on a private method does nothing (Spring AOP proxies public methods only). Same for self-calls within a class.
- `equals` / `hashCode` on JPA entities is a minefield — use ID-based with a stable generated ID, and beware of pre-persist comparisons.
- `OneToMany` with `CascadeType.ALL` + orphan removal can silently delete data on collection reassignment.
- Don't put business logic in `@PostConstruct` of beans you'd test in isolation — runs on every context load.
- Spring Boot 3 requires `jakarta.*` packages, not `javax.*`. Old tutorials lie.
- H2 in tests passes when Postgres production fails (dialect quirks). Use Testcontainers.
