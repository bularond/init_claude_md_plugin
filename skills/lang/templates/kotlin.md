# CLAUDE.md — Kotlin Backend

## Project context
_Backend service in Kotlin. Describe what it serves._

## Stack
- Kotlin 2.x
- JVM 21 LTS
- Framework: **Spring Boot 3.4** (mature ecosystem) **or Ktor** (lighter, more Kotlin-idiomatic). Pick one and commit.
- Gradle with Kotlin DSL (`build.gradle.kts`)
- DB: Postgres + **Exposed** (Kotlin-native DSL) or **jOOQ** (typed SQL). Avoid Hibernate if you can — it fights Kotlin's null safety.
- Flyway for migrations
- Kotlinx Coroutines for async (Ktor uses them natively; Spring supports via WebFlux or `kotlinx-coroutines-reactor`)
- Serialization: `kotlinx.serialization` (Ktor) or Jackson with `jackson-module-kotlin` (Spring)
- Tests: **Kotest** (Kotlin-native) + **MockK** + Testcontainers
- Formatting: `ktlint` (via Spotless or the standalone plugin)
- Logging: Slf4j + Logback, accessed via `kotlin-logging` for a Kotlin-friendly API

## Setup
```bash
./gradlew build -x test
./gradlew flywayMigrate
```

## Common tasks
```bash
./gradlew bootRun                  # Spring Boot
./gradlew run                      # Ktor (with the application plugin)
./gradlew test
./gradlew ktlintFormat             # or spotlessApply
./gradlew check
./gradlew shadowJar                # Ktor fat jar (with the shadow plugin)
```

## Conventions
- **Embrace nullable types.** `String?` means "might be null"; `String` means "never null". Don't `!!` to silence the compiler — fix the type.
- **Data classes for DTOs**, `value class` (`@JvmInline`) for typed IDs (`UserId`, `OrderId`) to avoid mixing them up.
- **Immutable by default.** `val` over `var`; `List` over `MutableList` in public APIs.
- **Coroutines for async.** `suspend fun` for I/O; never `Thread.sleep`. Launch on `Dispatchers.IO` for blocking JDBC; `Dispatchers.Default` for CPU.
- **Structured concurrency.** Every coroutine has a scope. Don't use `GlobalScope` — leaks.
- **Extension functions over utility classes.** `fun User.toDto(): UserDto = ...` reads better than `UserMapper.toDto(user)`.
- **Sealed classes / sealed interfaces** for typed errors and state machines, paired with exhaustive `when`.
- **No checked exceptions.** Kotlin doesn't have them; map JDBC / IO exceptions to your domain at the boundary.
- **Configuration** — `application.conf` (HOCON) for Ktor, `application.yml` for Spring. Validate with a typed config class at startup.

## Where things live
- `src/main/kotlin/<package>/` — code.
- `src/main/resources/` — config, migrations.
- `src/main/resources/db/migration/` — Flyway SQL.
- `src/test/kotlin/` — tests.
- `build.gradle.kts` — build config.

## Gotchas
- Spring's reflection-based DI works but loses some Kotlin type info. Annotate generic params or use `inline reified` wrappers.
- `data class` `equals` / `hashCode` includes all properties — for JPA entities (if you must), prefer non-data classes or exclude relations.
- `lateinit var` defers null checks to runtime — use it only for DI / test setup, never as a feature.
- Calling `suspend` functions from Java requires a `Continuation` — provide bridge methods if you have mixed-language callers.
- `kotlinx.coroutines.runBlocking` in production code is a smell; it blocks the calling thread.
- Jackson with Kotlin needs `jackson-module-kotlin` registered, or `data class` deserialization fails for fields without defaults.
- `object` declarations are singletons at the JVM-classloader level — useful, but think before sharing mutable state.
