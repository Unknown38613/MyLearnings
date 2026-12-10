# Spring Boot Roadmap for SDE-1 Interviews

> **How to read this file:** All original content is unchanged. Gap-fill content appears only in blocks titled **"Additions (gap-fill)"** at the end of each module, plus a new **Module 9** and a closing section on what to skip.

---

## **Module 1: Spring Framework fundamentals**

Must master

This is probably the most important module because practically everything in Spring Boot builds on it.

| Topic                  | What you should understand                                  |
| ---------------------- | ----------------------------------------------------------- |
| Spring Framework       | What problem does Spring solve?                             |
| IoC                    | Inversion of Control                                        |
| DI                     | Dependency Injection and how it works                       |
| Beans                  | What is a Spring Bean?                                      |
| ApplicationContext     | What does it manage?                                        |
| Bean lifecycle         | How a bean is created, initialized and destroyed            |
| Component Scanning     | How Spring discovers classes                                |
| Constructor Injection  | Why it is generally preferred                               |
| Bean Scopes            | Singleton, Prototype, Request, Session                      |
| Stereotype annotations | `@Component`, `@Service`, `@Repository`, `@Controller`      |
| Configuration          | `@Configuration`, `@Bean`                                   |
| AOP                    | What is aspect-oriented programming and where is it useful? |

**You must be able to answer these questions:**

1. What is the difference between Spring and Spring Boot?
2. What is IoC? How does DI implement it?
3. What happens when you annotate a class with `@Component`?
4. What is the difference between `@Component`, `@Service` and `@Repository`?
5. What is a Spring Bean?
6. How does Spring create and manage beans?
7. Why is constructor injection preferred over field injection?
8. What is the difference between `@Bean` and `@Component`?
9. What happens when two beans of the same type exist?
10. What is the difference between singleton and prototype scope?

You should also understand AOP at a conceptual level, including proxies and common applications such as transactions.

Official reference: [Spring IoC Container and Beans](https://docs.spring.io/spring-framework/reference/6.2/core/beans/introduction.html?utm_source=chatgpt.com).

### Additions (gap-fill)

**The one idea that ties AOP, `@Transactional`, `@Async` and `@Cacheable` together: proxies.**

| Topic                          | What to understand                                                                                                                                                       |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Detailed bean lifecycle order  | Instantiate → inject dependencies → `*Aware` callbacks → BeanPostProcessor (before init) → `@PostConstruct` → BeanPostProcessor (after init, **proxy created here**) → ready → `@PreDestroy` |
| BeanPostProcessor              | The extension point Spring uses to wrap beans in proxies                                                                                                                  |
| JDK dynamic proxy vs CGLIB     | JDK proxies need an interface; CGLIB subclasses the class. Spring Boot defaults to CGLIB                                                                                  |
| Proxy limitations              | Self-invocation bypasses the proxy; private methods and final classes/methods can't be intercepted. Same failure modes for `@Transactional`, `@Async`, `@Cacheable`       |
| `@Primary` / `@Qualifier`      | The concrete answers to question 9                                                                                                                                         |
| Circular dependencies          | Constructor injection fails fast on a cycle; Spring Boot 2.6+ prohibits circular references by default                                                                    |
| Prototype inside singleton     | The prototype is injected only once. Fixes: `ObjectProvider`, `@Lookup`, scoped proxy                                                                                     |
| Prototype destruction          | Spring does not call destroy callbacks on prototype beans                                                                                                                  |

**Additional questions:**

11. At which point in the lifecycle is a proxy created, and by what?
12. Why does a `@Transactional` method called from the same class not start a transaction? How would you fix it?
13. What happens if you inject a prototype bean into a singleton bean?
14. How do you resolve a circular dependency, and why is the real fix usually a redesign?

---

## **Module 2: Spring Boot fundamentals**

Must master

| Topic                      | What to understand                              |
| -------------------------- | ----------------------------------------------- |
| Spring Boot                | Why it exists                                   |
| `@SpringBootApplication`   | What it combines internally                     |
| Auto-configuration         | How Spring Boot configures things automatically |
| Starters                   | Why we use starter dependencies                 |
| Embedded servers           | Tomcat and application startup                  |
| `application.properties`   | External configuration                          |
| YAML                       | Alternative configuration format                |
| Profiles                   | Dev, test and production configurations         |
| Maven                      | Dependencies, lifecycle, packaging              |
| `@ConfigurationProperties` | Type-safe configuration                         |

The most important concept here is auto-configuration.

For example:

When you add a Spring Web dependency, Spring Boot can automatically configure the web application infrastructure based on the libraries present on the classpath.

But what if you define your own configuration?

What if a required dependency is missing?

What if two configurations conflict?

These are the types of follow-up questions you should understand.

Also understand:

- `@SpringBootApplication` = `@SpringBootConfiguration` + `@EnableAutoConfiguration` + `@ComponentScan`.
- How `java -jar` starts an executable Spring Boot application.
- Why Spring Boot applications can run without deploying WAR files to an externally managed Tomcat server.

Official references: [Auto-configuration](https://docs.spring.io/spring-boot/reference/using/auto-configuration.html?utm_source=chatgpt.com) and [Starters and dependency management](https://docs.spring.io/spring-boot/reference/using/build-systems.html?utm_source=chatgpt.com).

### Additions (gap-fill)

**The mechanism behind the three follow-up questions above is conditional annotations.**

| Topic                              | What to understand                                                                                                    |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `@ConditionalOnClass`              | Auto-config activates only if a class is on the classpath (answers "what if a dependency is missing?")                |
| `@ConditionalOnMissingBean`        | Auto-config backs off if you define your own bean (answers "what if you define your own configuration?")              |
| `@ConditionalOnProperty`           | Feature toggles via properties                                                                                         |
| Where auto-configs are registered  | `META-INF/spring/...AutoConfiguration.imports` (Boot 2.7+; older versions used `spring.factories`)                     |
| Debugging auto-config              | Run with `--debug` to print the conditions evaluation report                                                           |
| Excluding auto-config              | `@SpringBootApplication(exclude = ...)`                                                                                |
| Property precedence                | Command-line args > environment variables > profile-specific files > `application.properties` (simplified order)      |
| Spring Boot 3 baseline             | Java 17 minimum; `javax.*` → `jakarta.*` namespace migration                                                           |

**Additional questions:**

- You added `spring-boot-starter-data-jpa` but defined your own `DataSource`. Which one is used and why?
- How would you find out why an auto-configuration did or did not apply?
- The same property is set in `application.properties` and as an environment variable. Which wins?

---

## **Module 3: REST APIs using Spring MVC**

Must master — hands-on

This is where you should start writing code.

| Topic               | What to understand           |
| ------------------- | ---------------------------- |
| `@RestController`   | REST controller              |
| `@RequestMapping`   | Mapping requests             |
| `@GetMapping`       | GET endpoint                 |
| `@PostMapping`      | POST endpoint                |
| `@PutMapping`       | PUT endpoint                 |
| `@PatchMapping`     | PATCH endpoint               |
| `@DeleteMapping`    | DELETE endpoint              |
| `@PathVariable`     | Extracting URL parameters    |
| `@RequestParam`     | Extracting query parameters  |
| `@RequestBody`      | Reading request bodies       |
| `ResponseEntity`    | Controlling HTTP responses   |
| DTO                 | Data Transfer Object         |
| `@Valid`            | Validating input             |
| `@ControllerAdvice` | Global exception handling    |
| `@ExceptionHandler` | Handling specific exceptions |

You must understand this complete execution flow:

**Client**

Sends HTTP request

**DispatcherServlet**

Receives and dispatches the request

**Controller**

Handles HTTP request

**Service**

Business logic

**Repository**

Database operations

**Database**

Stores or retrieves data

Response travels back through the application to the client.

You should be able to explain what happens at every layer.

Also practise writing APIs that handle:

- Invalid input.
- Resource not found.
- Duplicate records.
- Unexpected server errors.
- Proper HTTP status codes.

Official references: [Spring MVC request mapping](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-requestmapping.html?utm_source=chatgpt.com) and [Spring MVC validation](https://docs.spring.io/spring-framework/reference/6.2/web/webmvc/mvc-controller/ann-validation.html?utm_source=chatgpt.com).

### Additions (gap-fill)

**The detailed request pipeline (fills the gap between DispatcherServlet and Controller):**

```
Client
  → Servlet Filters (incl. Spring Security filter chain)
  → DispatcherServlet
  → HandlerMapping        (which controller method handles this URL?)
  → HandlerInterceptor.preHandle
  → HandlerAdapter        (invokes the method, resolves arguments)
  → HttpMessageConverter  (JSON → DTO via Jackson for @RequestBody)
  → Controller → Service → Repository → Database
  → HttpMessageConverter  (return value → JSON)
  → HandlerInterceptor.postHandle / afterCompletion
  → Filters → Client
```

| Topic                              | What to understand                                                                                       |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Filter vs Interceptor vs AOP       | Filter: servlet level, before Spring MVC. Interceptor: Spring MVC level, knows the handler. AOP: any bean method |
| HttpMessageConverter               | How JSON becomes a Java object and back                                                                   |
| `ProblemDetail`                    | Standard error response body (RFC 7807/9457), built into Spring 6 / Boot 3                                |
| Thread-per-request model           | Each request runs on one Tomcat worker thread (default max 200). See Module 9                             |
| HTTP method semantics              | GET, PUT and DELETE are idempotent; POST is not; PATCH is not guaranteed to be                            |
| API versioning                     | URI (`/v1/...`) vs header-based; know the trade-off                                                       |
| Pagination contract                | Returning page metadata (`Page<T>` / `Pageable`)                                                          |

**Additional questions:**

- Where would you put request logging: a filter, an interceptor, or an aspect? Why?
- Where does validation of `@Valid @RequestBody` fail, and which exception reaches your `@ControllerAdvice`?
- Why is PUT idempotent but POST is not?

---

## **Module 4: Spring Data JPA and Hibernate**

Must master — hands-on

This is another area where interviewers frequently ask conceptual questions.

| Topic             | What to understand                |
| ----------------- | --------------------------------- |
| JPA               | Java Persistence API              |
| Hibernate         | JPA implementation                |
| Spring Data JPA   | Simplifies repository development |
| `@Entity`         | Maps Java class to database table |
| `@Id`             | Primary key                       |
| `@GeneratedValue` | ID generation                     |
| `JpaRepository`   | Repository functionality          |
| `@Query`          | Custom queries                    |
| JPQL              | Querying entities                 |
| Native SQL        | Querying database tables          |
| `@OneToOne`       | One-to-one relationship           |
| `@OneToMany`      | One-to-many relationship          |
| `@ManyToOne`      | Many-to-one relationship          |
| `@ManyToMany`     | Many-to-many relationship         |
| Lazy vs Eager     | Loading related entities          |
| Cascading         | Propagating entity operations     |
| Pagination        | Fetching records in pages         |
| N+1 problem       | Why unnecessary queries happen    |

**Particularly important interview questions:**

- Difference between JPA, Hibernate and Spring Data JPA.
- Difference between `findById()` and `getReferenceById()`.
- What is the persistence context?
- What is lazy loading?
- What is the N+1 query problem?
- How do you solve N+1?
- Difference between `CascadeType.REMOVE` and `orphanRemoval`.
- What is the owning side of a relationship?
- What happens when you save an entity?
- Why should we use DTOs instead of returning entities directly?

Do not just memorize relationship annotations. Understand how tables and foreign keys relate to one another.

Official references: [Spring Data JPA query methods](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html?utm_source=chatgpt.com).

### Additions (gap-fill)

| Topic                                  | What to understand                                                                                                   |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Entity states                          | Transient, managed, detached, removed                                                                                 |
| Dirty checking                         | A managed entity's changes are written at flush/commit without calling `save()`                                       |
| Flush vs commit                        | Flush sends SQL; commit makes it permanent. Default flush mode is AUTO                                                |
| `LazyInitializationException`          | Accessing a lazy association after the persistence context is closed                                                  |
| `spring.jpa.open-in-view`              | Enabled by default (Boot logs a warning); keeps the session open into the view layer. Know why many teams disable it |
| Connection pooling (HikariCP)          | Boot's default pool; default max pool size is 10                                                                      |
| `GenerationType.IDENTITY` and batching | IDENTITY disables Hibernate's JDBC batch inserts; SEQUENCE allows it                                                  |
| Projections                            | Fetch only the columns you need (interface or DTO projections)                                                        |
| Schema migrations                      | Flyway/Liquibase vs `ddl-auto`; why `ddl-auto=update` is avoided in production                                        |

**Additional questions:**

- You loaded an entity, changed a field, and never called `save()`. Did the database change? Why?
- What causes `LazyInitializationException`, and what are three ways to fix it?
- Why might bulk inserts be slow even with batching configured?

---

## **Module 5: Transactions and database fundamentals**

Must master

| Topic                   | What to understand                                              |
| ----------------------- | --------------------------------------------------------------- |
| ACID                    | Transaction properties                                          |
| `@Transactional`        | How Spring manages transactions                                 |
| Transaction propagation | REQUIRED, REQUIRES_NEW, etc.                                    |
| Isolation levels        | READ_UNCOMMITTED, READ_COMMITTED, REPEATABLE_READ, SERIALIZABLE |
| Rollback                | When transactions roll back                                     |
| Dirty Read              | Reading uncommitted data                                        |
| Non-repeatable Read     | Different values in repeated reads                              |
| Phantom Read            | New rows appearing in repeated queries                          |
| Optimistic Locking      | Version-based conflict detection                                |
| Pessimistic Locking     | Locking database records                                        |

Pay special attention to:

1. What happens when an exception occurs inside a transaction?
2. Why does `@Transactional` sometimes appear not to work?
3. What happens if a method calls another transactional method within the same class?
4. Difference between REQUIRED and REQUIRES_NEW.
5. What is the difference between optimistic and pessimistic locking?

One important detail: Spring's default transactional behavior rolls back on unchecked exceptions and errors, but not generally on checked exceptions. Also, Spring's usual proxy-based transaction handling has a self-invocation limitation.

Official reference: [Using @Transactional](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html?utm_source=chatgpt.com).

### Additions (gap-fill)

| Topic                              | What to understand                                                                                       |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `rollbackFor`                      | Making checked exceptions trigger rollback                                                                |
| `readOnly = true`                  | A hint that lets Hibernate skip dirty checking/flush for read paths                                       |
| Default isolation                  | `Isolation.DEFAULT` means the database's default (PostgreSQL: READ COMMITTED; MySQL InnoDB: REPEATABLE READ) |
| `@Version`                         | How optimistic locking is implemented; `OptimisticLockException` on conflict                              |
| Non-public methods                 | `@Transactional` on a private method is silently ignored (proxy limitation from Module 1)                  |
| Remote calls inside a transaction  | Calling an external API while holding a DB transaction holds a connection and can't be rolled back        |
| Exception swallowed in a catch     | If you catch the exception inside the method, the proxy never sees it and doesn't roll back               |

**Additional questions:**

- A method catches an exception and logs it. Does the transaction roll back?
- Why is calling a payment gateway inside `@Transactional` a bad idea?
- An inner REQUIRED method throws and is caught by the outer method. What happens at commit? (Hint: `UnexpectedRollbackException`.)

---

## **Module 6: Spring Security**

Important

Don't attempt to become a security expert. Understand the standard authentication flow.

| Topic                           | Priority   |
| ------------------------------- | ---------- |
| Authentication vs Authorization | Must       |
| Spring Security architecture    | Must       |
| Security Filter Chain           | Must       |
| Password hashing                | Must       |
| BCrypt                          | Must       |
| JWT                             | Must       |
| Access token flow               | Must       |
| Stateless authentication        | Must       |
| Roles and authorities           | Must       |
| 401 vs 403                      | Must       |
| CORS                            | Basic      |
| CSRF                            | Basic      |
| OAuth2                          | Conceptual |

For JWT, understand this complete flow:

1. User sends username and password.
2. Application authenticates the user.
3. Application generates a signed JWT.
4. Client stores and sends the token in subsequent requests.
5. Security filters validate the token.
6. Application establishes the authenticated security context.
7. Authorization checks whether the user can access the requested resource.

You should be able to explain how this works without relying on a tutorial.

### Additions (gap-fill)

| Topic                              | Priority   | What to understand                                                                     |
| ---------------------------------- | ---------- | -------------------------------------------------------------------------------------- |
| Where the JWT filter sits          | Must       | Custom `OncePerRequestFilter` added before `UsernamePasswordAuthenticationFilter`       |
| `SecurityContextHolder`            | Must       | Where the authenticated user lives for the current request thread                      |
| Refresh tokens                     | Must       | Short-lived access token + longer-lived refresh token; rotation                        |
| Logout / revocation with JWT       | Must       | Stateless tokens can't be "deleted"; options are short expiry, denylist, token version |
| Method security                    | Important  | `@PreAuthorize` with `@EnableMethodSecurity` (Spring Security 6)                        |
| Why CSRF is disabled for JWT APIs  | Basic      | CSRF exploits cookies sent automatically; a header-based bearer token isn't            |

**Additional questions:**

- How do you log a user out if JWTs are stateless?
- Why is CSRF protection usually disabled for a stateless JWT API but not for a session-based app?

---

## **Module 7: Microservices architecture**

Must understand conceptually

This is where I don't want you wasting time trying to implement 10 different services.

First understand the architectural concepts.

| Topic                       | What you should understand                    |
| --------------------------- | --------------------------------------------- |
| Monolith vs Microservices   | Differences and trade-offs                    |
| Service decomposition       | How to split services                         |
| API Gateway                 | Single entry point                            |
| Service Discovery           | How services find each other                  |
| Load Balancing              | Distributing requests                         |
| Inter-service communication | REST vs messaging                             |
| Synchronous communication   | Request-response                              |
| Asynchronous communication  | Events and messages                           |
| Centralized configuration   | Managing service configuration                |
| Fault tolerance             | Handling failures                             |
| Circuit Breaker             | Preventing repeated calls to failing services |
| Retry                       | Retrying failed operations safely             |
| Timeout                     | Preventing indefinite waits                   |
| Bulkhead                    | Isolating resource failures                   |
| Distributed transactions    | Transactions across services                  |
| Saga Pattern                | Coordinating distributed business operations  |
| Eventual Consistency        | Temporary differences across services         |
| Idempotency                 | Safe handling of repeated requests            |
| Database per service        | Data ownership                                |

I would particularly focus on these scenarios:

**Scenario 1:** Payment service is down. What happens when Order Service calls it?

**Scenario 2:** Order Service sends the same payment request twice. How do you prevent duplicate payment?

**Scenario 3:** Inventory Service successfully reserves stock, but Payment Service fails. How do you handle the inconsistency?

**Scenario 4:** One service receives 10,000 requests. How do you distribute traffic?

These questions test whether you understand microservices rather than merely knowing their names.

For implementation-level understanding, know the basics of Spring Cloud, service discovery and Resilience4j. You do not need to build a full Eureka infrastructure immediately.

References: [Spring Cloud common abstractions](https://docs.spring.io/spring-cloud-commons/reference/spring-cloud-commons/common-abstractions.html?utm_source=chatgpt.com) and [Spring Cloud Circuit Breaker](https://docs.spring.io/spring-cloud-commons/reference/spring-cloud-circuitbreaker.html?utm_source=chatgpt.com).

### Additions (gap-fill)

**Saga alone doesn't complete Scenario 3. You also need the dual-write problem and its fix.**

| Topic                              | What to understand                                                                                                           |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Dual-write problem                 | "Update my DB and publish an event" can't be atomic across two systems; one can succeed while the other fails                 |
| Transactional outbox               | Write the event to an outbox table in the same local transaction; a relay (poller or CDC such as Debezium) publishes it      |
| Choreography vs orchestration      | Two ways to run a saga: services react to events vs a central coordinator directs steps                                       |
| Compensating transactions          | The "undo" steps a saga runs on failure (e.g. release reserved stock)                                                         |
| Idempotency key implementation     | Client sends a unique key; server stores key + result under a unique constraint and returns the stored result on repeat     |
| Kafka basics                       | Topics, partitions, consumer groups; ordering is guaranteed only within a partition; at-least-once means consumers must be idempotent |
| HTTP clients                       | `RestTemplate` (maintenance mode), `RestClient` (Boot 3.2+), `WebClient` (reactive), OpenFeign (declarative)                  |
| Retry + idempotency                | Retrying a non-idempotent call can create duplicates; retry needs backoff and idempotency                                     |
| Distributed tracing                | Trace/correlation IDs propagated across services; Micrometer Tracing (replaced Spring Cloud Sleuth in Boot 3)                 |

**Additional questions:**

- Order Service saves the order and then publishes `OrderCreated`, but the publish fails. How do you guarantee the event is eventually sent?
- Kafka redelivers a message after a consumer crash. How do you make sure the payment isn't processed twice?
- Why is retry without a timeout and circuit breaker dangerous?

> **Note:** Much of this module overlaps with HLD prep (messaging queue, payments, rate limiter). Learn the concepts once in HLD; add only the Spring-specific parts (Resilience4j, Feign/RestClient) here.

---

## **Module 8: Testing and production fundamentals**

Important

| Topic                 | What to understand                 |
| --------------------- | ---------------------------------- |
| JUnit 5               | Writing tests                      |
| Mockito               | Mocking dependencies               |
| `@Mock`               | Creating mock objects              |
| `@InjectMocks`        | Injecting mocked dependencies      |
| `@WebMvcTest`         | Controller-layer tests             |
| `@DataJpaTest`        | Repository-layer tests             |
| `@SpringBootTest`     | Application integration tests      |
| MockMvc               | Testing MVC requests               |
| Profiles              | Environment-specific configuration |
| Logging               | SLF4J and Logback basics           |
| Actuator              | Health and monitoring              |
| Docker                | Containerizing an application      |
| Environment variables | External configuration             |
| Basic CI/CD           | Build, test and deployment flow    |

You should know the difference between unit testing and integration testing.

Also understand why we should not expose sensitive Actuator endpoints publicly.

References: [Spring Boot testing](https://docs.spring.io/spring-boot/3.5/reference/testing/spring-boot-applications.html?utm_source=chatgpt.com) and [Spring Boot Actuator](https://docs.spring.io/spring-boot/3.5/reference/actuator/endpoints.html?utm_source=chatgpt.com).

### Additions (gap-fill)

| Topic                         | What to understand                                                                                      |
| ----------------------------- | ------------------------------------------------------------------------------------------------------- |
| `@Mock` vs `@MockitoBean`     | Plain Mockito mock vs a mock that replaces a bean in the Spring context. `@MockitoBean` (Spring 6.2) replaces the deprecated `@MockBean` (deprecated in Boot 3.4) |
| Test slices                   | Why `@WebMvcTest` / `@DataJpaTest` load only part of the context, and why that makes them faster         |
| Testcontainers                | Testing against a real database in Docker instead of H2; `@ServiceConnection` (Boot 3.1+)                 |
| H2 vs real database           | SQL dialect and behavior differences that hide bugs                                                       |
| MDC and correlation IDs       | Adding a request ID to every log line so one request can be traced                                        |
| Micrometer                    | Metrics facade behind Actuator (`/actuator/metrics`, Prometheus export)                                   |
| Graceful shutdown             | Finishing in-flight requests before the app stops                                                          |

**Additional questions:**

- Why might a repository test pass on H2 but fail in production on PostgreSQL?
- What is the difference between `@Mock` and `@MockitoBean`, and when do you need each?

---

## **Module 9 (new): Concurrency, async and caching in Spring**

Important

This module had no home in the original roadmap. It also links Spring to Java concurrency prep.

| Topic                                  | What to understand                                                                                                        |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Thread-per-request model               | Each HTTP request runs on one Tomcat worker thread (default max 200)                                                       |
| Singleton bean thread safety           | Singletons are shared across all request threads; they must be stateless (no mutable instance fields)                      |
| Request threads vs DB connections      | 200 threads competing for a 10-connection Hikari pool means requests wait for connections                                   |
| `@Async` + `@EnableAsync`              | Runs a method on another thread; same proxy limitations as `@Transactional`                                                 |
| Async executor                         | Boot auto-configures a `ThreadPoolTaskExecutor` (core size 8, unbounded queue by default); know why an unbounded queue is risky |
| `@Async` return types                  | `void` vs `CompletableFuture<T>`; exceptions in `void` methods are not propagated to the caller                             |
| `@Async` and transactions              | The async method runs in a new thread, so it does not share the caller's transaction                                        |
| `@Scheduled`                           | Fixed rate vs fixed delay vs cron; runs on a single thread by default; multiple instances will all run the job              |
| Virtual threads (conceptual)           | Boot 3.2+ with Java 21: `spring.threads.virtual.enabled=true`; why they help blocking I/O workloads                         |
| `@Cacheable` / `@CacheEvict` / `@CachePut` | Declarative caching; same proxy limitations                                                                                |
| Cache backends                         | In-memory (Caffeine) vs distributed (Redis); stale data and invalidation trade-offs                                         |

**Questions you should be able to answer:**

1. Is a Spring singleton bean thread-safe? What makes it safe or unsafe?
2. Two concurrent requests update the same counter stored in a singleton field. What goes wrong and how do you fix it?
3. Why does `@Async` sometimes run synchronously?
4. An `@Async void` method throws an exception. Who sees it?
5. Your app runs on 3 instances with a `@Scheduled` job. How many times does it run, and how do you make it run once? (ShedLock or a DB lock, conceptually.)
6. When would you use a local cache vs Redis?

---

## What you can safely skip for SDE-1

| Topic                                 | Why                                                          |
| ------------------------------------- | ------------------------------------------------------------ |
| WebFlux / reactive in depth           | Know *when* reactive helps; implementation is rarely asked   |
| Spring Batch                          | Niche                                                        |
| Spring Cloud Config Server setup      | Conceptual understanding of centralized config is enough     |
| Building a full Eureka infrastructure | Conceptual service discovery is enough                       |
| GraalVM native images                 | Rarely asked                                                 |
| HATEOAS                               | Rarely used or asked                                         |

---

## Where Spring is actually asked

- **Google, Microsoft, Amazon SDE-1:** Spring is rarely asked directly. It comes up when the interviewer digs into a resume project, so be ready to defend the design choices in your own projects.
- **Java-backend product companies (e.g. fintech, food delivery, e-commerce):** Spring is asked directly, and the questions focus on mechanisms (proxies, transactions, JPA behavior, threading) rather than annotation names.
- **Highest-return areas from the additions:** the proxy mechanism (Module 1), the request pipeline (Module 3), JPA entity states (Module 4), transaction pitfalls (Module 5), the outbox pattern (Module 7), and Module 9.
