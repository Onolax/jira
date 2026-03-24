# Exercise 04 — Concurrency, Async, Events & Messaging

**Project:** TaskFlow Pro (multi-tenant SaaS task management platform)
**This session:** Add async notifications, real-time WebSocket updates, Kafka event streaming, and scheduled reports
**Prerequisite:** Exercise 03 complete (secured REST API exists and passes tests)
**Total marks:** 100 | **Estimated time:** ~3.5 hours

---

## What You're Building Today

This session transforms TaskFlow Pro from a basic CRUD API into a reactive, event-driven platform. By the end you will have:

- A properly configured `ThreadPoolTaskExecutor` for async work
- Async email notification dispatch using `CompletableFuture` + `@Async`
- Spring Application Events (`TaskAssignedEvent`) published and consumed asynchronously
- `@TransactionalEventListener` ensuring notifications only send after DB commits
- Kafka producer emitting `TaskCreatedEvent` and `TaskUpdatedEvent`
- Kafka consumer building an idempotent audit log
- WebSocket STOMP endpoint pushing real-time task updates to subscribed clients
- A `@Scheduled` cron job generating weekly project summaries

Section A targets the concurrency and messaging internals that most developers get wrong in production — prepare to think carefully.

---

## Section A — Theory Questions
**35 marks | ~50 minutes**

---

**A1 — CompletableFuture: thenApply vs thenCompose (5 marks)**

`thenApply` and `thenCompose` both transform the result of a `CompletableFuture`. What is the precise difference?

Show the signature of each (as pseudo-code), and explain what happens when you use `thenApply` with a function that itself returns a `CompletableFuture<T>` — what type do you end up with, and why is this a problem?

Give a real use case where `thenCompose` is the correct choice and `thenApply` would produce broken behavior.

---

**A2 — allOf vs anyOf (3 marks)**

`CompletableFuture.allOf(...)` and `CompletableFuture.anyOf(...)` both take multiple futures.

- What type does each return and why does `allOf` return `CompletableFuture<Void>` specifically?
- What happens to exceptions: if one future in `allOf` fails, what happens to the others?
- Give a concrete use case for each in the context of a task management system (e.g., notification dispatch, parallel data loading)

---

**A3 — @Async Internal Proxy (4 marks)**

A developer writes this code:

```java
@Service
public class NotificationService {

    public void notifyAll(List<String> emails) {
        emails.forEach(email -> sendEmail(email)); // calls method in same class
    }

    @Async
    public CompletableFuture<Void> sendEmail(String email) {
        // ... send email ...
        return CompletableFuture.completedFuture(null);
    }
}
```

The developer runs the application and discovers `sendEmail` runs synchronously on the calling thread despite `@Async`. Explain precisely why, referencing Spring's proxy mechanism. How would you fix this without splitting the class?

---

**A4 — ThreadPoolTaskExecutor Configuration (5 marks)**

You configure a `ThreadPoolTaskExecutor` with:
- `corePoolSize = 5`
- `maxPoolSize = 20`
- `queueCapacity = 100`

Walk through exactly what happens as load increases:

1. First 5 tasks arrive simultaneously
2. 10 more tasks arrive while the first 5 are still running
3. 100 more tasks arrive while all previous are still running
4. Another 5 tasks arrive

What happens at step 4? What exception is thrown? How do you configure a `RejectedExecutionHandler` to handle this gracefully?

Also: what is the difference between `keepAliveSeconds` and why does it only affect threads above `corePoolSize`?

---

**A5 — Back-Pressure in Messaging (3 marks)**

Your Kafka consumer is processing `TaskCreatedEvent` messages. At peak load, producers publish 10,000 messages/minute but your consumer processes 2,000 messages/minute.

- Define back-pressure in this context
- What happens to Kafka consumer lag over time in this scenario?
- Name two configuration-level approaches to address this (hint: one involves concurrency, one involves consumer behavior)

---

**A6 — Idempotent Kafka Consumer (4 marks)**

Your audit log consumer must process each `TaskCreatedEvent` exactly once, even if Kafka delivers it multiple times (due to retries, rebalancing, or at-least-once delivery semantics).

- Explain why Kafka's default delivery guarantee is "at-least-once" rather than "exactly-once"
- Describe the idempotency key pattern: what do you store, where, and how do you use it before processing a message?
- What is `enable.idempotence=true` on the Kafka producer side, and does it solve the consumer-side duplication problem?

---

**A7 — STOMP over WebSocket (4 marks)**

Raw WebSocket gives you a full-duplex connection with no message format. STOMP adds a messaging protocol on top.

- What does STOMP stand for, and what are its three core concepts (roughly analogous to pub/sub)?
- What Spring Boot starter enables STOMP over WebSocket?
- In the STOMP model, what is the difference between destinations prefixed with `/app` vs `/topic`?
- When a task is updated, how does the server push a message to all clients subscribed to `/topic/tasks/42` without knowing who's subscribed?

---

**A8 — @TransactionalEventListener (7 marks)**

This is the most important question in this section. Read carefully.

You have a `TaskService` that assigns a task and publishes a `TaskAssignedEvent`:

```java
@Transactional
public void assignTask(Long taskId, Long userId) {
    Task task = taskRepository.findById(taskId).orElseThrow();
    task.setAssignee(userRepository.findById(userId).orElseThrow());
    taskRepository.save(task);
    eventPublisher.publishEvent(new TaskAssignedEvent(task));
}
```

And a listener:

```java
@EventListener
public void onTaskAssigned(TaskAssignedEvent event) {
    notificationService.sendEmail(event.getTask().getAssignee().getEmail());
}
```

**Problem:** The `assignTask` method fails after `publishEvent` but before the transaction commits (e.g., a constraint violation on a second operation). The email has already been sent. The DB has no record of the assignment.

- What is the exact sequence of events that causes this?
- How does `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)` fix this?
- What happens if the method is called outside of a transaction when using `@TransactionalEventListener`? What does `fallbackExecution = true` do?
- What limitation does `@TransactionalEventListener` introduce for the listener method's own database operations? How do you work around it?

---

## Section B — Project Exercises
**65 marks | ~150 minutes**

---

**B1 — ThreadPoolTaskExecutor Configuration (6 marks)**

In `taskflow-infrastructure`, create an `AsyncConfig` class:

```java
@Configuration
@EnableAsync
public class AsyncConfig implements AsyncConfigurer {

    @Bean("notificationExecutor")
    public TaskExecutor notificationExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(20);
        executor.setQueueCapacity(500);
        executor.setThreadNamePrefix("notif-");
        executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        executor.setWaitForTasksToCompleteOnShutdown(true);
        executor.setAwaitTerminationSeconds(30);
        executor.initialize();
        return executor;
    }

    @Override
    public AsyncUncaughtExceptionHandler getAsyncUncaughtExceptionHandler() {
        return (ex, method, params) ->
            log.error("Async exception in {}: {}", method.getName(), ex.getMessage(), ex);
    }
}
```

Checklist:
- [ ] `@EnableAsync` is present
- [ ] The executor bean is named `"notificationExecutor"` for selective targeting with `@Async("notificationExecutor")`
- [ ] `CallerRunsPolicy` is configured — be ready to explain why this is preferable to `AbortPolicy` for notifications
- [ ] `AsyncUncaughtExceptionHandler` is registered so async void method exceptions don't silently disappear

---

**B2 — Async Email Notification Service (10 marks)**

Create `EmailNotificationService`:

```java
@Service
public class EmailNotificationService {

    @Async("notificationExecutor")
    public CompletableFuture<Void> sendTaskAssignmentEmail(String recipientEmail, String taskTitle, String assignerName) {
        // Simulate email sending (log the details — no real SMTP needed)
        // Include: artificial delay (Thread.sleep 100-500ms to simulate I/O)
        // Log: thread name (should be "notif-N", not the main thread)
        // Return CompletableFuture.completedFuture(null) on success
    }

    @Async("notificationExecutor")
    public CompletableFuture<Void> sendWeeklyDigest(String recipientEmail, List<String> taskSummaries) {
        // Similar — log + artificial delay
    }
}
```

In `NotificationOrchestrationService`, use `CompletableFuture` composition:

```java
public CompletableFuture<Void> notifyAllProjectMembers(Project project, String eventDescription) {
    List<CompletableFuture<Void>> futures = project.getMembers().stream()
        .map(member -> emailService.sendTaskAssignmentEmail(...))
        .collect(toList());

    return CompletableFuture.allOf(futures.toArray(new CompletableFuture[0]))
        .exceptionally(ex -> {
            log.error("One or more notification emails failed: {}", ex.getMessage());
            return null; // don't propagate — best-effort delivery
        });
}
```

Checklist:
- [ ] Log output shows emails sent from `notif-N` threads, not the request thread
- [ ] `allOf` + `exceptionally` pattern means a single failure doesn't crash all notifications
- [ ] `CompletableFuture<Void>` is returned (not `void`) so callers can await if needed

---

**B3 — Spring Application Events (12 marks)**

Create the event and listeners:

**TaskAssignedEvent:**
```java
public class TaskAssignedEvent {
    private final Task task;
    private final User assignedBy;
    private final Instant occurredAt = Instant.now();
    // constructor, getters
}
```

**In TaskService** — publish the event after saving:
```java
@Transactional
public Task assignTask(Long taskId, Long userId, String assignedByEmail) {
    // ... update task ...
    taskRepository.save(task);
    // record in TaskAssignment table
    eventPublisher.publishEvent(new TaskAssignedEvent(task, assignedBy));
    return task;
}
```

**TaskAssignedEventListener:**
```java
@Component
public class TaskAssignedEventListener {

    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    @Async("notificationExecutor")
    public void onTaskAssigned(TaskAssignedEvent event) {
        emailNotificationService.sendTaskAssignmentEmail(
            event.getTask().getAssignee().getEmail(),
            event.getTask().getTitle(),
            event.getAssignedBy().getFirstName()
        );
        // Also push WebSocket notification (implemented in B5)
    }
}
```

Add a second listener `AuditEventListener` that:
- Uses `@EventListener` (NOT transactional — explain the difference in a comment)
- Logs every event type received with timestamp, user, and entity ID
- Stores a `AuditLog` record in the database (create a simple `AuditLog` entity with `eventType`, `entityId`, `actorEmail`, `occurredAt`)

Checklist:
- [ ] Email is only sent after transaction commits (test by causing a rollback and verifying no email is logged)
- [ ] `@Async` + `@TransactionalEventListener` together — be prepared to explain the ordering guarantee
- [ ] `AuditLog` is persisted for every task assignment

---

**B4 — Kafka Producer (8 marks)**

Add Kafka to `taskflow-infrastructure`:

**Dependencies:** `spring-kafka`

**KafkaProducerConfig:**
```java
@Configuration
public class KafkaProducerConfig {

    @Bean
    public ProducerFactory<String, Object> producerFactory() {
        Map<String, Object> config = new HashMap<>();
        config.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "${spring.kafka.bootstrap-servers}");
        config.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        config.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, JsonSerializer.class);
        config.put(ProducerConfig.ACKS_CONFIG, "all");        // wait for all replicas
        config.put(ProducerConfig.RETRIES_CONFIG, 3);
        config.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);
        return new DefaultKafkaProducerFactory<>(config);
    }

    @Bean
    public KafkaTemplate<String, Object> kafkaTemplate() {
        return new KafkaTemplate<>(producerFactory());
    }
}
```

**TaskEventPublisher:**
```java
@Component
public class TaskEventPublisher {

    private static final String TASK_EVENTS_TOPIC = "task-events";

    public void publishTaskCreated(Task task) {
        TaskCreatedEvent event = new TaskCreatedEvent(
            task.getId(), task.getTitle(), task.getProject().getId(),
            TenantContext.getTenantId(), Instant.now()
        );
        kafkaTemplate.send(TASK_EVENTS_TOPIC, String.valueOf(task.getId()), event)
            .whenComplete((result, ex) -> {
                if (ex != null) log.error("Failed to publish TaskCreatedEvent", ex);
                else log.debug("Published TaskCreatedEvent offset={}", result.getRecordMetadata().offset());
            });
    }

    // also: publishTaskUpdated, publishTaskDeleted
}
```

Call `taskEventPublisher.publishTaskCreated(task)` in `TaskService.createTask()` — outside the `@Transactional` boundary or using `@TransactionalEventListener`.

Checklist:
- [ ] Events appear in Kafka topic (verify with `kafka-console-consumer.sh` or the Docker Compose setup)
- [ ] Message key is the task ID (enables partition ordering per task)
- [ ] `acks=all` + `enable.idempotence=true` is configured on producer

---

**B5 — Kafka Consumer (Idempotent Audit Log) (8 marks)**

**KafkaConsumerConfig:**
```java
@Configuration
public class KafkaConsumerConfig {

    @Bean
    public ConsumerFactory<String, Object> consumerFactory() {
        Map<String, Object> config = new HashMap<>();
        config.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, "${spring.kafka.bootstrap-servers}");
        config.put(ConsumerConfig.GROUP_ID_CONFIG, "audit-log-service");
        config.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");
        config.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, false); // manual commit
        config.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
        config.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, JsonDeserializer.class);
        return new DefaultKafkaConsumerFactory<>(config);
    }
}
```

**AuditLogConsumer:**
```java
@Component
public class AuditLogConsumer {

    @KafkaListener(topics = "task-events", groupId = "audit-log-service", concurrency = "3")
    public void consume(ConsumerRecord<String, TaskCreatedEvent> record, Acknowledgment ack) {
        String idempotencyKey = record.topic() + ":" + record.partition() + ":" + record.offset();

        if (auditLogRepository.existsByIdempotencyKey(idempotencyKey)) {
            log.warn("Duplicate event detected, skipping: {}", idempotencyKey);
            ack.acknowledge();
            return;
        }

        // process: save audit log entry
        auditLogRepository.save(new AuditLog(
            idempotencyKey,
            record.value().getEventType(),
            record.value().getTaskId(),
            record.value().getTenantId(),
            Instant.ofEpochMilli(record.timestamp())
        ));

        ack.acknowledge(); // manual offset commit
    }
}
```

Checklist:
- [ ] `enable.auto.commit=false` and manual `ack.acknowledge()` — explain why in a comment
- [ ] Duplicate message (same partition+offset) is skipped, not double-inserted
- [ ] Consumer group ID is `"audit-log-service"` (other consumers could join same group to scale)

---

**B6 — WebSocket STOMP Endpoint (10 marks)**

**WebSocketConfig:**
```java
@Configuration
@EnableWebSocketMessageBroker
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {

    @Override
    public void configureMessageBroker(MessageBrokerRegistry config) {
        config.enableSimpleBroker("/topic", "/queue");
        config.setApplicationDestinationPrefixes("/app");
    }

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws")
            .setAllowedOriginPatterns("*")
            .withSockJS();
    }
}
```

**TaskWebSocketController:**
```java
@Controller
public class TaskWebSocketController {

    @MessageMapping("/tasks/{projectId}/subscribe")
    @SendTo("/topic/tasks/{projectId}")
    public TaskUpdateMessage subscribeToProject(@DestinationVariable Long projectId,
                                                 Principal principal) {
        return new TaskUpdateMessage("SUBSCRIBED", projectId, null, Instant.now());
    }
}
```

**Push updates from service layer:**

In `TaskAssignedEventListener.onTaskAssigned()`, add:

```java
simpMessagingTemplate.convertAndSend(
    "/topic/tasks/" + event.getTask().getProject().getId(),
    new TaskUpdateMessage("TASK_ASSIGNED", projectId, taskDto, Instant.now())
);
```

Also push on task creation and status change.

Checklist:
- [ ] Client connecting to `ws://localhost:8080/ws` with SockJS can subscribe to `/topic/tasks/1`
- [ ] Assigning a task via REST API triggers a WebSocket push to all subscribers of that project
- [ ] Demonstrate with a browser console: open WebSocket, subscribe, make API call, see message arrive

---

**B7 — @Scheduled Report Generation (6 marks)**

Enable scheduling with `@EnableScheduling`.

**ProjectReportService:**
```java
@Service
public class ProjectReportService {

    // Runs every Monday at 8:00 AM UTC
    @Scheduled(cron = "0 0 8 * * MON", zone = "UTC")
    public void generateWeeklyReports() {
        log.info("Starting weekly report generation at {}", Instant.now());

        List<Project> activeProjects = projectRepository.findAllByStatus(ProjectStatus.ACTIVE);
        activeProjects.forEach(project -> {
            WeeklyReport report = buildReport(project);
            weeklyReportRepository.save(report);
            notificationService.sendWeeklyDigest(project); // async
        });

        log.info("Completed weekly report generation for {} projects", activeProjects.size());
    }

    // Also: runs every 5 minutes to check for overdue tasks and update their status
    @Scheduled(fixedRate = 300_000)
    public void checkOverdueTasks() { ... }
}
```

Create a `WeeklyReport` entity with: `projectId`, `weekStart`, `weekEnd`, `totalTasks`, `completedTasks`, `openTasks`, `overdueTasks`, `generatedAt`.

Checklist:
- [ ] `@EnableScheduling` is on a configuration class (not on the main class)
- [ ] Cron expression is correct — verify with an online cron validator
- [ ] Scheduled method is NOT `@Async` (explain why scheduled methods are already run on a scheduler thread pool, and what `@Async` would do here)
- [ ] `checkOverdueTasks` is idempotent — running it twice doesn't double-update tasks

---

**B8 — Test Async Code (5 marks)**

Write `AsyncNotificationTest` in `taskflow-api`:

```java
@SpringBootTest
class AsyncNotificationTest {

    @Test
    void taskAssignment_shouldSendEmailAfterCommit() throws Exception {
        // Use CountDownLatch to wait for async completion
        CountDownLatch latch = new CountDownLatch(1);

        // Spy on emailService to capture invocation
        // Assign a task
        // Wait for latch (or timeout after 5 seconds)
        // Assert email was sent with correct details
    }

    @Test
    void concurrentEmailDispatch_shouldUseNotifThreads() throws Exception {
        // Dispatch 10 emails concurrently
        // Collect all CompletableFutures
        // Use allOf().get() to await all
        // Assert all completed without exception
    }

    @Test
    void kafkaEvent_publishedOnTaskCreation() throws InterruptedException {
        // Use @EmbeddedKafka
        // Create a task via service
        // Poll Kafka topic for the event
        // Assert event matches task details
    }
}
```

Checklist:
- [ ] Tests don't use `Thread.sleep(1000)` as the wait mechanism — use `CountDownLatch` or `CompletableFuture.get(timeout)`
- [ ] `@EmbeddedKafka` is used for Kafka tests (no real broker required)
- [ ] Async test failures produce a descriptive error, not a timeout

---

## Submission Checklist

Before presenting your work for review, verify:

- [ ] `mvn clean install` passes
- [ ] Docker Compose starts Kafka + Zookeeper (provide the `docker-compose.yml` snippet)
- [ ] You can demonstrate: create task → Kafka event in console → audit log in DB
- [ ] You can demonstrate: assign task → WebSocket push received in browser
- [ ] You can explain the difference between `@EventListener` and `@TransactionalEventListener` with a concrete failure scenario
- [ ] You can explain what happens to `TenantContext` (ThreadLocal) when `@Async` switches threads — and that your implementation handles this
- [ ] You can explain why `concurrency = "3"` on `@KafkaListener` is not the same as 3 consumer groups

---

*Present your answers and code when ready. The Kafka + WebSocket demos will be done live.*
