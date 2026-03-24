# Exercise 05 — Testing, Production Readiness & Observability

**Project:** TaskFlow Pro (multi-tenant SaaS task management platform)
**This session:** Comprehensive testing, observability stack, containerization, and production hardening
**Prerequisite:** Exercises 01–04 complete (full application exists)
**Total marks:** 100 | **Estimated time:** ~4 hours

---

## What You're Building Today

This final session takes TaskFlow Pro from "it works on my machine" to "it's ready to deploy and monitor". By the end you will have:

- `@WebMvcTest` slice tests for all controllers
- `@DataJpaTest` with Testcontainers against a real Postgres instance
- A full integration test: POST task → Kafka event → audit log consumed
- A custom Actuator health indicator checking Redis and Kafka connectivity
- Custom Micrometer metrics: task creation counter per tenant, API response timer per endpoint
- Structured JSON logging with correlation IDs propagated into async threads
- Resilience4j circuit breaker around the external notification service
- Multi-stage Dockerfile + complete Docker Compose wiring all services
- A Redis-backed rate limiting filter
- A load test script and documented bottleneck findings

This session is intentionally the hardest. It requires understanding how all previous pieces fit together.

---

## Section A — Theory Questions
**30 marks | ~45 minutes**

---

**A1 — Test Doubles: @Mock, @MockBean, @Spy, @SpyBean (7 marks)**

Explain the precise difference between all four:

- `@Mock` (Mockito) vs `@MockBean` (Spring) — why does `@MockBean` replace the bean in the application context and what does that mean for other beans that depend on it?
- `@Spy` vs `@Mock` — what is the default behavior of an unstubbed method call on each?
- `@SpyBean` vs `@MockBean` — when would you use `@SpyBean`?
- A developer uses `@Mock UserRepository` in a `@SpringBootTest`. The test passes but the real database is hit anyway. Explain why and what they should have used instead.
- When is using real objects (no mocking) the better choice, even if it makes tests slower?

---

**A2 — Test Slice Annotations (6 marks)**

`@WebMvcTest`, `@DataJpaTest`, `@DataRedisTest`, and `@SpringBootTest` all start Spring contexts of different sizes.

- What does `@WebMvcTest` load? What does it explicitly NOT load (name at least 4 things)?
- Why does `@WebMvcTest` make tests faster than `@SpringBootTest`? Be precise — what is the mechanism?
- `@DataJpaTest` auto-configures a transaction that rolls back after each test. Why is this the default? When would you explicitly set `@Transactional(propagation = NOT_SUPPORTED)` in a JPA test?
- You have a `@Service` that your `@WebMvcTest` controller depends on. You can't `@Autowire` the real service. What do you do?

---

**A3 — Testcontainers (4 marks)**

A junior developer argues "H2 is good enough for testing JPA — why bring in Testcontainers?"

Make the strongest possible counter-argument. Give at least two specific examples where H2 produced a false-positive test result (tests passed, production broke). Then explain:

- How does Testcontainers start a real database in a test?
- What is the `@Container` + `@DynamicPropertySource` pattern and why is `@DynamicPropertySource` necessary?
- What is the trade-off between test speed and test fidelity with Testcontainers?

---

**A4 — MDC and Correlation ID Propagation (4 marks)**

You add a correlation ID to `MDC` (Mapped Diagnostic Context) in a servlet filter:

```java
MDC.put("correlationId", UUID.randomUUID().toString());
```

Your log statements in the request thread show the correlation ID. But logs from `@Async` methods show no correlation ID.

- Explain precisely why the correlation ID is missing in async threads
- Give the correct implementation to propagate MDC into async thread pool tasks (hint: there is a Logback `MDCAdapter` approach and a `TaskDecorator` approach — describe the `TaskDecorator` one)
- What is the standard HTTP header name for correlation IDs that should be read from incoming requests (and passed to downstream calls)?

---

**A5 — Circuit Breaker States (5 marks)**

Resilience4j implements the circuit breaker pattern with three states. Describe:

- Each state's name, what triggers the transition INTO it, and what happens to calls while in that state
- What is the difference between `CLOSED → OPEN` threshold configuration options: count-based vs time-based sliding window?
- What is the `HALF_OPEN` state and why is it necessary (what problem would arise without it)?
- Your notification service circuit breaker opens after 5 failures. The circuit is now OPEN. A new task assignment comes in. What does the end user experience, and what code pattern lets you provide a fallback?

---

**A6 — Micrometer Metric Types (4 marks)**

Micrometer defines several metric primitives. Explain the difference between:

- **Counter** — what it measures, why it can only go up, give one TaskFlow Pro example
- **Gauge** — what it measures, what makes it different from a counter, give one TaskFlow Pro example
- **Timer** — what it measures, what statistical values it exposes (p50, p95, p99), give one TaskFlow Pro example
- **DistributionSummary** — how it differs from a timer, give one TaskFlow Pro example

Then: which Prometheus metric type does a Micrometer `Timer` map to, and why does this matter for querying in Grafana?

---

## Section B — Project Exercises
**70 marks | ~180 minutes**

---

**B1 — @WebMvcTest Controller Tests (14 marks)**

Write slice tests for `TaskController` and `AuthController`. Do NOT use `@SpringBootTest`.

**TaskControllerTest:**
```java
@WebMvcTest(TaskController.class)
@Import(SecurityConfig.class) // import your security config so auth is enforced
class TaskControllerTest {

    @Autowired MockMvc mockMvc;
    @MockBean TaskService taskService;
    @MockBean JwtService jwtService;
    @MockBean UserDetailsServiceImpl userDetailsService;

    @Test
    void createTask_withoutToken_returns401() throws Exception { ... }

    @Test
    void createTask_withViewerRole_returns403() throws Exception { ... }

    @Test
    void createTask_withMemberRole_returns201() throws Exception { ... }

    @Test
    void createTask_withInvalidBody_returns400WithViolations() throws Exception { ... }

    @Test
    void getTask_notFound_returnsProblemDetails() throws Exception {
        // given: taskService.findById throws EntityNotFoundException
        // then: response is 404, Content-Type is application/problem+json
        // then: body has "type", "title", "status", "detail" fields
    }
}
```

Write similar coverage for at least 3 endpoints in `AuthController` (register, login, refresh).

Checklist:
- [ ] Tests use `MockMvc.perform(...)` with JSON request/response assertions
- [ ] JWT is passed as a `Authorization: Bearer <token>` header — generate a valid test token in `@BeforeEach`
- [ ] `@MockBean TaskService` stubs are set up with `given(...).willReturn(...)` (BDD style)
- [ ] Response body is asserted with `jsonPath()` — not just the status code

---

**B2 — @DataJpaTest with Testcontainers (10 marks)**

Add Testcontainers to `taskflow-infrastructure`:

```xml
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>postgresql</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>junit-jupiter</artifactId>
    <scope>test</scope>
</dependency>
```

**TaskRepositoryIntegrationTest:**
```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@Testcontainers
class TaskRepositoryIntegrationTest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15")
        .withDatabaseName("taskflow_test")
        .withUsername("test")
        .withPassword("test");

    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }

    @Autowired TaskRepository taskRepository;
    @Autowired OrganizationRepository organizationRepository;
    // ...

    @Test
    void softDelete_taskIsExcludedFromDefaultQueries() { ... }

    @Test
    void specification_filtersByStatusAndAssignee() { ... }

    @Test
    void optimisticLocking_concurrentUpdate_throwsException() { ... }

    @Test
    void pagination_returnsCorrectPageAndTotalCount() { ... }
}
```

Checklist:
- [ ] `@AutoConfigureTestDatabase(replace = NONE)` — understand why this is required with Testcontainers
- [ ] Flyway runs migrations against the Testcontainer Postgres (not H2)
- [ ] Container is `static` — shared across all tests in the class for performance
- [ ] Optimistic locking test manually corrupts the version number to simulate concurrent edit

---

**B3 — Full Integration Test: Task → Kafka → Audit Log (8 marks)**

Write an end-to-end test using `@SpringBootTest` with `@EmbeddedKafka`:

```java
@SpringBootTest
@EmbeddedKafka(partitions = 1, topics = {"task-events"})
@Testcontainers
class TaskCreationIntegrationTest {

    @Autowired TaskService taskService;
    @Autowired AuditLogRepository auditLogRepository;
    @Autowired KafkaTemplate<String, Object> kafkaTemplate;

    @Test
    void createTask_shouldPublishKafkaEvent_andAuditLogIsStored() throws Exception {
        // 1. Create a task via service
        Task task = taskService.createTask(...);

        // 2. Wait for Kafka consumer to process (use CountDownLatch or poll with timeout)
        // Wait at most 10 seconds
        boolean consumed = latch.await(10, TimeUnit.SECONDS);
        assertThat(consumed).isTrue();

        // 3. Assert audit log was saved
        List<AuditLog> logs = auditLogRepository.findByEntityId(task.getId());
        assertThat(logs).hasSize(1);
        assertThat(logs.get(0).getEventType()).isEqualTo("TASK_CREATED");

        // 4. Assert idempotency: manually re-publish the same Kafka message
        // Verify audit log still has only 1 entry
    }
}
```

Checklist:
- [ ] Test waits for async Kafka consumption rather than using a fixed `Thread.sleep`
- [ ] Idempotency is verified: duplicate Kafka message does not create duplicate audit log
- [ ] Test uses `@EmbeddedKafka` (no external Kafka needed)
- [ ] Postgres Testcontainer is used (not H2) for the audit log assertion

---

**B4 — Custom Actuator Health Indicator (6 marks)**

Create custom health indicators that appear at `/actuator/health`:

**RedisHealthIndicator:**
```java
@Component("redis")
public class RedisHealthIndicator implements HealthIndicator {

    @Override
    public Health health() {
        try {
            String pong = redisTemplate.execute(connection -> connection.ping());
            return Health.up()
                .withDetail("ping", pong)
                .withDetail("server", redisProperties.getHost() + ":" + redisProperties.getPort())
                .build();
        } catch (Exception ex) {
            return Health.down()
                .withDetail("error", ex.getMessage())
                .build();
        }
    }
}
```

**KafkaHealthIndicator:**
- Check Kafka by listing topics using `AdminClient`
- Return `UP` with topic count if successful
- Return `DOWN` with error message if broker is unreachable

**TaskflowCompositeHealth:**
- Create a custom health group in `application.yml` that includes only your custom indicators
- Expose at `/actuator/health/taskflow`

Checklist:
- [ ] `management.endpoint.health.show-details=always` in dev profile
- [ ] `GET /actuator/health` shows both custom indicators in the response
- [ ] Stopping Redis causes the health endpoint to return `DOWN` (test this manually)

---

**B5 — Custom Micrometer Metrics (8 marks)**

Create `TaskMetricsService`:

```java
@Component
public class TaskMetricsService {

    private final Counter taskCreatedCounter;
    private final Timer taskApiTimer;
    private final MeterRegistry registry;

    public TaskMetricsService(MeterRegistry registry) {
        this.registry = registry;
        this.taskCreatedCounter = Counter.builder("taskflow.tasks.created")
            .description("Number of tasks created")
            .tag("tenant", "unknown") // will be overridden per-call
            .register(registry);
        // Timer is built lazily per endpoint
    }

    public void recordTaskCreated(String tenantId) {
        registry.counter("taskflow.tasks.created", "tenant", tenantId).increment();
    }

    public Timer.Sample startTimer() {
        return Timer.start(registry);
    }

    public void recordApiDuration(Timer.Sample sample, String endpoint, int statusCode) {
        sample.stop(Timer.builder("taskflow.api.duration")
            .tag("endpoint", endpoint)
            .tag("status", String.valueOf(statusCode))
            .publishPercentiles(0.5, 0.95, 0.99)
            .register(registry));
    }
}
```

Add a `MetricsInterceptor` (implements `HandlerInterceptor`) that:
- Starts a timer in `preHandle`
- Records duration and status code in `afterCompletion`
- Registers with `InterceptorRegistry` in `WebMvcConfig`

Call `taskMetricsService.recordTaskCreated(tenantId)` in `TaskService.createTask()`.

Expose metrics via Actuator: `management.endpoints.web.exposure.include=health,metrics,prometheus`

Checklist:
- [ ] `GET /actuator/metrics/taskflow.tasks.created` shows the counter
- [ ] `GET /actuator/metrics/taskflow.api.duration` shows p50/p95/p99 percentiles
- [ ] Counter is tagged by `tenant` (you can see per-tenant breakdown)
- [ ] `GET /actuator/prometheus` exposes Prometheus-format metrics

---

**B6 — Structured JSON Logging + Correlation ID (6 marks)**

Configure Logback for structured JSON output:

Add `logstash-logback-encoder` dependency:
```xml
<dependency>
    <groupId>net.logstash.logback</groupId>
    <artifactId>logstash-logback-encoder</artifactId>
    <version>7.4</version>
</dependency>
```

Create `logback-spring.xml`:
```xml
<configuration>
    <springProfile name="prod">
        <appender name="JSON" class="ch.qos.logback.core.ConsoleAppender">
            <encoder class="net.logstash.logback.encoder.LogstashEncoder">
                <customFields>{"service":"taskflow-api","version":"1.0.0"}</customFields>
            </encoder>
        </appender>
        <root level="INFO">
            <appender-ref ref="JSON"/>
        </root>
    </springProfile>
    <springProfile name="dev">
        <!-- standard pattern for readability in dev -->
    </springProfile>
</configuration>
```

**CorrelationIdFilter** (extends `OncePerRequestFilter`):
```java
// 1. Read X-Correlation-ID header (or generate UUID if absent)
// 2. MDC.put("correlationId", correlationId)
// 3. MDC.put("tenantId", TenantContext.getTenantId())
// 4. Set response header X-Correlation-ID
// 5. In finally: MDC.clear()
```

**MDC propagation to async threads** via `TaskDecorator`:
```java
public class MdcTaskDecorator implements TaskDecorator {
    @Override
    public Runnable decorate(Runnable runnable) {
        Map<String, String> contextMap = MDC.getCopyOfContextMap();
        return () -> {
            try {
                if (contextMap != null) MDC.setContextMap(contextMap);
                runnable.run();
            } finally {
                MDC.clear();
            }
        };
    }
}
```

Register `MdcTaskDecorator` on the `notificationExecutor` bean.

Checklist:
- [ ] Every log line in `prod` profile is valid JSON with `correlationId` field
- [ ] Async notification logs include the same `correlationId` as the originating request
- [ ] `X-Correlation-ID` is present in every response header

---

**B7 — Resilience4j Circuit Breaker (6 marks)**

Add Resilience4j:
```xml
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-spring-boot3</artifactId>
</dependency>
```

Configure in `application.yml`:
```yaml
resilience4j:
  circuitbreaker:
    instances:
      notificationService:
        sliding-window-type: COUNT_BASED
        sliding-window-size: 10
        failure-rate-threshold: 50
        wait-duration-in-open-state: 30s
        permitted-number-of-calls-in-half-open-state: 3
        record-exceptions:
          - java.io.IOException
          - java.util.concurrent.TimeoutException
```

Apply to `SmtpNotificationService.sendEmail()`:
```java
@CircuitBreaker(name = "notificationService", fallbackMethod = "sendEmailFallback")
public CompletableFuture<Void> sendEmail(String to, String subject, String body) { ... }

public CompletableFuture<Void> sendEmailFallback(String to, String subject, String body, Exception ex) {
    log.warn("Circuit open: queuing email for {} for later retry. Cause: {}", to, ex.getMessage());
    // Store in a DB table for later retry (or just log in this exercise)
    return CompletableFuture.completedFuture(null);
}
```

Checklist:
- [ ] Circuit breaker metrics are visible at `/actuator/metrics/resilience4j.circuitbreaker.state`
- [ ] Simulating 5+ failures (mock the SMTP call to throw IOException) opens the circuit
- [ ] After `wait-duration-in-open-state`, circuit moves to HALF_OPEN and allows test calls through
- [ ] Fallback method is called when circuit is OPEN (verify in logs)

---

**B8 — Docker + Docker Compose (8 marks)**

**Multi-stage Dockerfile:**
```dockerfile
# Stage 1: Build
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /workspace
COPY pom.xml .
COPY taskflow-domain/pom.xml taskflow-domain/
COPY taskflow-infrastructure/pom.xml taskflow-infrastructure/
COPY taskflow-api/pom.xml taskflow-api/
RUN mvn dependency:go-offline -B
COPY . .
RUN mvn clean package -DskipTests

# Stage 2: Runtime
FROM eclipse-temurin:21-jre-alpine
RUN addgroup -S spring && adduser -S spring -G spring
USER spring:spring
WORKDIR /app
COPY --from=builder /workspace/taskflow-api/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", \
  "-XX:+UseContainerSupport", \
  "-XX:MaxRAMPercentage=75.0", \
  "-Djava.security.egd=file:/dev/./urandom", \
  "-jar", "app.jar"]
```

**docker-compose.yml:**
```yaml
version: '3.8'
services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: taskflow
      POSTGRES_USER: taskflow
      POSTGRES_PASSWORD: taskflow
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U taskflow"]
      interval: 10s

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]

  zookeeper:
    image: confluentinc/cp-zookeeper:7.5.0
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181

  kafka:
    image: confluentinc/cp-kafka:7.5.0
    depends_on: [zookeeper]
    ports:
      - "9092:9092"
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1

  app:
    build: .
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
      kafka:
        condition: service_started
    ports:
      - "8080:8080"
    environment:
      SPRING_PROFILES_ACTIVE: prod
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/taskflow
      SPRING_DATASOURCE_USERNAME: taskflow
      SPRING_DATASOURCE_PASSWORD: taskflow
      SPRING_REDIS_HOST: redis
      SPRING_KAFKA_BOOTSTRAP_SERVERS: kafka:9092
      TASKFLOW_JWT_SECRET: ${JWT_SECRET}

  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"

volumes:
  postgres_data:
```

Create `prometheus.yml`:
```yaml
scrape_configs:
  - job_name: 'taskflow'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['app:8080']
    scrape_interval: 15s
```

Checklist:
- [ ] `docker compose up --build` starts all services successfully
- [ ] Application health check at `http://localhost:8080/actuator/health` shows UP
- [ ] Prometheus at `http://localhost:9090` shows TaskFlow targets as UP
- [ ] Image size is under 200MB (multi-stage build removes JDK from runtime image)
- [ ] Non-root user is used in the container (`spring:spring`)

---

**B9 — Rate Limiting Filter (4 marks)**

Implement a simple rate limiting filter using Redis:

```java
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class RateLimitingFilter extends OncePerRequestFilter {

    private static final int MAX_REQUESTS_PER_MINUTE = 60;

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) throws IOException, ServletException {
        String tenantId = request.getHeader("X-Tenant-ID");
        if (tenantId == null) {
            chain.doFilter(request, response);
            return;
        }

        String key = "rate:limit:" + tenantId + ":" + getCurrentMinuteBucket();
        Long count = redisTemplate.opsForValue().increment(key);
        redisTemplate.expire(key, 90, TimeUnit.SECONDS);

        response.setHeader("X-RateLimit-Limit", String.valueOf(MAX_REQUESTS_PER_MINUTE));
        response.setHeader("X-RateLimit-Remaining", String.valueOf(Math.max(0, MAX_REQUESTS_PER_MINUTE - count)));

        if (count > MAX_REQUESTS_PER_MINUTE) {
            response.setStatus(HttpStatus.TOO_MANY_REQUESTS.value());
            response.setContentType("application/problem+json");
            response.getWriter().write(buildRateLimitProblemDetails(tenantId));
            return;
        }

        chain.doFilter(request, response);
    }

    private String getCurrentMinuteBucket() {
        return String.valueOf(System.currentTimeMillis() / 60_000);
    }
}
```

Checklist:
- [ ] Rate limit is per-tenant (not per-IP)
- [ ] `X-RateLimit-Remaining` header is present on every response
- [ ] Exceeding limit returns 429 with Problem Details body
- [ ] TTL on the Redis key is slightly longer than one minute (90s) — explain why in a comment

---

**B10 — Load Test + Bottleneck Documentation (4 marks)**

Run a load test against the running Docker Compose stack:

Using `wrk` (if available) or Apache Bench:
```bash
# Install wrk: sudo apt install wrk
# Run 30-second load test with 12 threads, 400 concurrent connections
wrk -t12 -c400 -d30s --latency http://localhost:8080/actuator/health

# For authenticated endpoints, use a script:
# wrk -t12 -c400 -d30s -s auth_task.lua http://localhost:8080/api/tasks
```

Document in a `LOAD_TEST_RESULTS.md` file:
- Requests/sec achieved
- p50, p95, p99 latency
- Error rate
- Which endpoint was the bottleneck
- One specific observation from Prometheus metrics that explains a bottleneck
- One concrete change you would make to improve throughput

Checklist:
- [ ] Load test was actually run (show the wrk output)
- [ ] At least one bottleneck is identified with evidence from metrics (not guessing)
- [ ] `LOAD_TEST_RESULTS.md` is in the repository root

---

## Final Submission Checklist

This is your capstone review. Before presenting:

**Code completeness:**
- [ ] All 5 exercise deliverables are committed and buildable
- [ ] `docker compose up --build` runs the full stack without manual intervention
- [ ] `mvn test` passes with no failures

**Live demo capability:**
- [ ] Register a new user → receive JWT → create a task → see Kafka event in logs → see audit log in DB
- [ ] Open a browser WebSocket connection → assign a task via API → see real-time push arrive
- [ ] Stop Redis → `GET /actuator/health` shows Redis DOWN → restart Redis → health recovers
- [ ] Trigger rate limiting by making 61 rapid requests → see 429

**Conceptual readiness (be prepared to answer live):**
- [ ] Explain why your `@TransactionalEventListener` approach is safe under rollback
- [ ] Explain what `@DataJpaTest` loads vs `@SpringBootTest` — and why it matters for CI speed
- [ ] Explain the circuit breaker state machine without notes
- [ ] Explain why ThreadLocal is dangerous in async contexts and how you mitigated it
- [ ] Explain the N+1 problem and your fix — be ready to show the SQL logs

---

## Reflection Questions

After completing all five exercises, write brief answers to these:

1. Which exercise exposed the largest gap in your existing knowledge?
2. Which Spring mechanism surprised you the most when you understood it deeply?
3. If you were explaining `@TransactionalEventListener` to a new developer, what analogy would you use?
4. What would you add to TaskFlow Pro if you had another weekend?

---

*Congratulations on completing TaskFlow Pro. Present your work when ready. The depth of your answers matters as much as the code itself.*
