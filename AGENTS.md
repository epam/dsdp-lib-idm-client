# AGENTS.md — ddm-idm-client

> Global code style, Javadoc rules, environment config policy, and Git conventions
> are defined in the [Global CLAUDE.md](../CLAUDE.md). This file covers what is
> specific to this library.

## Overview

This is a **single-module Maven library** (no Spring Boot `main()` entry point).
It wraps the Keycloak Admin REST API and exposes `IdmService` / `PublicIdmService`
interfaces for use by other services.

Call flow: `IdmServiceFactory` → `KeycloakAdminClient` → `KeycloakIdmService`

Consumers activate the library by:
1. Declaring the Maven dependency.
2. Setting the `keycloak.url` Spring property (`@ConditionalOnProperty` guard).
3. Using `@Import(IdmClientServiceConfig.class)` and autowiring `IdmServiceFactory`.
4. Adding `@EnableFeignClients` when `PublicIdmService` is needed.

## Build & Test Commands

```shell
# Full build: compile + unit tests + integration tests + coverage
mvn verify

# Build without tests
mvn package -DskipTests

# Unit tests only (src/test/java, no Spring context)
mvn test

# Integration tests only (src/it/java, WireMock-based Spring context)
mvn failsafe:integration-test

# Run a single unit test class
mvn test -Dtest=KeycloakAdminClientTest

# Run a single integration test class
mvn failsafe:integration-test -Dit.test=KeycloakAuthRestClientIT

# Checkstyle only
mvn checkstyle:check
```

## Architecture & Module Structure

```
src/main/java/.../integration/idm/
  client/       KeycloakAdminClient          # low-level Keycloak Admin REST wrapper
                PublicKeycloakAuthClient      # Feign client for public realm endpoint
  config/       IdmClientServiceConfig        # @Configuration, @ConditionalOnProperty
                IdmComponentScanConfiguration # @ComponentScan for MapStruct mapper
  exception/    KeycloakException             # RuntimeException wrapper for all Keycloak errors
  factory/      IdmServiceFactory             # creates IdmService / PublicIdmService per realm
  mapper/       IdmUsersMapper                # MapStruct: UserRepresentation → IdmUser
  model/        DTOs, request/response types, KeycloakSystemAttribute constants
  resource/     UsersExtendedResource         # JAX-RS interface for custom search endpoint
  service/      IdmService (interface)
                KeycloakIdmService (impl)
                PublicIdmService (interface)
                PublicKeycloakIdmService (impl)
```

There are **no controllers, repositories, Kafka topics, databases, or
`application.yml` in `src/main/resources`** — this is a library, not an app.

## Code Style

### General
- Java 21; Spring Boot 4.1 parent POM.
- 2-space indentation; max line length 120 characters.
- Follow Google Java Style Guide.
- **Never** use fully-qualified class names inline — always add an `import`.
- Use `var` for local variables where the type is obvious from context.
- Use `Stream.toList()` (Java 16+) instead of `.collect(Collectors.toList())`.

### Lombok
Use Lombok to eliminate boilerplate:
- `@Slf4j` — logger field (`log`)
- `@RequiredArgsConstructor` — constructor injection (never `@Autowired` on fields)
- `@Data`, `@Builder` — on model/DTO classes
- Never use `@FieldDefaults`; keep field visibility explicit.

### Javadoc — CRITICAL
- Every **public or package-private class/interface**: class-level Javadoc explaining
  purpose and responsibilities.
- Every **public or package-private method**: Javadoc with `@param`, `@return`,
  `@throws` as applicable.
- Non-obvious **fields** (units, constraints, edge cases): field-level Javadoc.
- **Never** use `//` to describe what a method or class does — use `/** */`.
- Use `//` only for short clarifications inside method bodies.
- Use `{@link}`, `{@code}`, `<p>`, `<pre>` tags for complex documentation.

### File Headers
Every source file must begin with the Apache 2.0 license header (see any existing
source file for the exact text).

### Error Handling
- All Keycloak `RuntimeException`s must be caught and re-thrown as `KeycloakException`.
- Use the private helpers `wrapKeycloakRequest` / `wrapKeycloakVoidRequest` in
  `KeycloakAdminClient` — do not duplicate the try/catch pattern.
- Throw `KeycloakException` (not raw `RuntimeException`) for domain-level errors
  (e.g., wrong user count, unexpected HTTP status from Keycloak).

### Tracing
- Annotate every public method in `KeycloakAdminClient` with `@NewSpan`
  (Micrometer distributed tracing). This is the boundary for trace spans.

### Logging
- Log at `INFO` level: before and after each significant Keycloak call.
- Include realm name and key identifiers (username, role) in log messages.
- Use parameterized SLF4J syntax: `log.info("...", param)` — never string concat.

### Models / DTOs
- Use `@Data` + `@Builder` + `@NoArgsConstructor` / `@AllArgsConstructor` as needed.
- Do not add business logic to model classes.
- `KeycloakSystemAttribute` holds string constants for Keycloak user attribute names.

### Environment / Config — CRITICAL
- **Never** hardcode default values for environment-specific config
  (URLs, credentials, realm names) in Java code or `application.yaml`.
- Use `${ENV_VAR}` without `:default` fallback.
- Exception: `src/it/resources/application-test.yml` may use hardcoded localhost values.

## Testing Conventions

### Unit Tests — `src/test/java/` — `*Test.java`
- JUnit 5 + Mockito (`@ExtendWith(MockitoExtension.class)`).
- No Spring context loaded.
- Instantiate the SUT manually in `@BeforeEach`.
- Use `@Mock` for collaborators; use `@Spy` when the real implementation is needed
  (e.g., `IdmUsersMapper` via `Mappers.getMapper()`).
- Use AssertJ (`assertThat(...)`) for all assertions.
- Declare test constants as `public static final` fields.
- Use `// given / // when / // then` inline comments inside test methods.

### Integration Tests — `src/it/java/` — `*IT.java`
- `@SpringBootTest` + `@ExtendWith(SpringExtension.class)`.
- `@ActiveProfiles("test")` — activates `src/it/resources/application-test.yml`.
- WireMock server configured via `WireMockConfig` `@Bean`; stopped with `@PreDestroy`.
- Stub Keycloak endpoints in `@BeforeEach`; load JSON fixtures from
  `src/it/resources/json/`.
- No `@AfterEach` teardown required — WireMock stubs are reset each `@BeforeEach`.
- No real Keycloak instance required.

### Coverage
JaCoCo coverage is enforced by `mvn verify`. Excluded from coverage:
`model/**`, `config/**`, `exception/**`, `factory/**`.

## Security

This is a library; it does not run its own security filter chain.
Consumers are responsible for obtaining credentials. The library uses Keycloak
service-account client credentials (`clientId` + `clientSecret`) passed to
`IdmServiceFactory.createIdmService(realm, clientId, clientSecret)`.

No JWT header handling inside this library.
