# Exercise 01 — Spring Core & Architecture

**Project:** TaskFlow Pro (multi-tenant SaaS task management platform)
**This session:** Initialize the multi-module Maven project, configure profiles, wire up core beans
**Total marks:** 100 | **Estimated time:** ~3 hours

---

## What You're Building Today

You're laying the structural foundation of TaskFlow Pro. By the end of this session you will have:

- A working multi-module Maven project (`taskflow-api`, `taskflow-domain`, `taskflow-infrastructure`)
- Profile-based configuration (dev uses H2, prod config targets Postgres)
- Type-safe configuration properties bound to a POJO
- A custom `BeanPostProcessor` that instruments every bean initialization
- A conditional bean that only registers under specific conditions
- An `ApplicationListener` reacting to the context refresh event

If any of this feels abstract right now, Section A will force you to confront the internals before you write a line of project code.

---

## Section A — Theory Questions
**40 marks | ~60 minutes**
Write your answers in a separate notes file or on paper. No looking things up until you've made a genuine attempt.

---

**A1 — Bean Lifecycle (8 marks)**

Describe, in order, every significant phase a Spring bean goes through from the moment the `ApplicationContext` starts scanning to the moment `context.close()` is called. Your answer must include:

- Where `@PostConstruct` fits relative to property injection
- Where `BeanPostProcessor.postProcessBeforeInitialization` and `postProcessAfterInitialization` run
- What happens to prototype-scoped beans differently from singleton-scoped beans at `context.close()`
- What `@Lazy` defers, and what it does NOT defer

My Answer: A bean lifecycle runs through 6 stages: 
1. Container instantiated in the first stage: settings are loaded, spring enviornment is initialized.
2. Bean Registration: Beans are constucted using their default constructors or factory if exists. spring finds these constructors using java reflections. if the bean has any autowired they are kept null (done in next phase), consturctor injections are first completed before actually constructing the bean.
3. Dependency injection: things like autowired, value, resource are done at this stage. dependencies are injected at this stage for the beans who require other beans.
4. Bean initialization: beanpostprocessor can be run before any init method calls. then postconstruct is called which is the modern way of init() method in spring, in this we verify for any settings, cache init, database connection init etc. after this if any custom init exists then that is ran by the bean, if any beanpostprocessor exists that needs to run after init then those are run here, like connection verficiation.
5. in this stage beans stay in bean factory that runs the applications tasks.
6. bean destroy: when the application context closes, the bean.destroy() method is called to destory instances of bean in factory. @predestroy is used to do this. if any custom destory methods exists then those are used here.
---

**A2 — Stereotype Annotations (5 marks)**

`@Component`, `@Service`, `@Repository`, and `@Controller` are all meta-annotated with `@Component`. If they're functionally equivalent for component scanning, why do they exist as separate annotations? Give at least two concrete, behavioral differences — not just "it's for semantics".

My Answer: These beans are actually sterotype bean annotations, that help spring in scanning which class does what job. repository bean allows catching of database related exceptions and throwing them automatically. service annotes that this class contains the business logic, controller is used to tell this class contains api endpoints and is mostly used alongside requestmapping(), annotes the class as spring mvc controller and wraps methods results as http responses. basically we can swap these with @component, but they provide more understanding visibility and bit more of handling of classes for spring.

---

**A3 — From `main()` to First Request (6 marks)**

Trace the exact sequence of events from `SpringApplication.run(...)` being called to the point where your first `@GetMapping` method executes. Hit every major waypoint: context creation, bean instantiation order, embedded server startup, DispatcherServlet initialization, and request binding.

My answer: Application settings are loaded, yaml files are read. then application context is created, for a web server it creates a webservercontext.then refresh() method is called, here all the bean postprocessors are run and singleton beans are created out of them, onrefresh() starts the embeddded server like tomcat, jetty. spring registers a special bean call dispatcherservlet, which sits in front of all controller. when requests come this servlet assigns the request to whichever restcontroller is handling that request.

---

**A4 — ApplicationContext Refresh Phases (4 marks)**

`AbstractApplicationContext.refresh()` has 12 method calls in its body. You don't need to name all 12, but explain what happens during:

1. `invokeBeanFactoryPostProcessors`
2. `registerBeanPostProcessors`
3. `finishBeanFactoryInitialization`
4. `finishRefresh`

What could go wrong in each phase if you misconfigure something?

My Answer: invokeBeanFactoryPostProcessesor: is used to change any settings related to postprocessor's interface. here before bean object is created, settings are taken care of. Here problems like circular dependencies are created if some classes are dependingg on each other leading to never ending loop of this method.
registerBeanPostProcessor: this is where bpp are found out and ordered in a list manner for later executing these bpps. 
FinishBeanFactoryInitialization: actual singleton bean creation, instansiation, dependency injections is done in this phase. autowired errors occur here, primary & qualifier error occur here.
finshRefresh: a system call that refreshcontext() is completed and system is ready for work. embedded server is started here, bean lifecycle is created here.
---

**A5 — @Autowired Resolution Order (5 marks)**

Spring resolves an `@Autowired` injection point through a specific decision tree. Describe that tree in order. Then answer: if you have two beans of the same type, neither annotated with `@Primary`, and you don't use `@Qualifier` — what happens at startup? What is the exception type and what does the message say?

My Answer:  spring finds bean in context when encountering autowired. first it filters directly, then looks for qualifier to fitler, still multiple then primary annotation, still mutliple then filters by name, still mutliple then spring fails to start and throws nouniquebeanexception which is wrapped around by unsatisfiedependencyexception.

---

**A6 — @ConfigurationProperties vs @Value (4 marks)**

You have 15 related config properties for your email service (host, port, username, password, retry count, timeout, template paths, etc.). Why is `@ConfigurationProperties` strictly better than 15 `@Value` annotations for this use case? Name at least 3 concrete advantages. Also name one situation where `@Value` is actually the right choice.

My Answer: configurationproperties are greatly helpful when we want to create immutable objects of properties which have same prefixes, for example in a email service most things will be with a email prefix which allows us to create a pojo that can store our values just with a single annotation. Value are helpful when prefixes are different. Configuration properties have very good cooverage and can be converted to any datatype, their datsize controlled, and they have relaxed binding and can find any format of "host_name" for example be it camel case, snake case, etc.

---

**A7 — Profile Loading (4 marks)**

Explain exactly how Spring resolves which profile is active. Cover:

- The precedence order when `spring.profiles.active` is set in multiple places (env var, JVM arg, `application.properties`)
- What `spring.profiles.default` does
- What happens if a property exists in both `application.properties` and `application-dev.properties` when the `dev` profile is active
- What `@Profile("!prod")` means

---

**A8 — BeanPostProcessor vs BeanFactoryPostProcessor (4 marks)**

These two interfaces sound similar but operate at completely different phases. Explain:

- What each one operates on (hint: they're different objects)
- Which one runs first and why
- Give one real-world example of each being used in the Spring framework itself (not a contrived toy example — name actual Spring classes that implement these)

My answer: bean postprocessors are ran in bean init phase when bean are already created mapping their settings, or any other stuff that needs configuring before calling bean init method. beanfactorypostprocessor does the same thing but on bean instances instead, bean objects do not exist at this moment and they are used to define any key settings or config. beanfactory runs first as it runs on bean definations before they are created. beanfactory are used in spring framework in propertysourceplaceholder and configurationclassproperties, where it finds the beans and registers their definations.while bpp are used in places like adding vendor specific exceptions in annotations like repository, and AOP to create proxies around annoted classes.

---

## Section B — Project Exercises
**60 marks | ~120 minutes**

Work in IntelliJ or VS Code. Commit after each exercise. The code you write here is the foundation every subsequent exercise builds on — take it seriously.

---

**B1 — Multi-Module Maven Project (10 marks)**

Create a Maven project with the following structure:

```
taskflow-pro/
├── pom.xml                  (parent)
├── taskflow-domain/
│   ├── pom.xml
│   └── src/
├── taskflow-infrastructure/
│   ├── pom.xml
│   └── src/
└── taskflow-api/
    ├── pom.xml
    └── src/
```

Requirements:

Done - Parent POM uses `<packaging>pom</packaging>` and declares all three as `<modules>`
Done - Parent POM manages dependency versions via `<dependencyManagement>` — child POMs must not hardcode versions
Done - `taskflow-domain` has zero Spring dependencies (pure Java — entities, value objects, domain events)
Done - `taskflow-infrastructure` depends on `taskflow-domain` and has JPA/database dependencies
Done - `taskflow-api` depends on both and has Spring Web/Security dependencies The application must start with `mvn spring-boot:run` from `taskflow-api`

Checklist:
- [ ] `mvn clean install` succeeds from root
- [ ] Correct module dependency direction (api → infrastructure → domain, no cycles)
- [ ] `spring-boot-starter-parent` or `spring-boot-dependencies` BOM is used correctly

---

**B2 — @ConfigurationProperties (8 marks)**

Create a configuration class `AppProperties` that binds all properties under the prefix `taskflow`:

```yaml
taskflow:
  jwt:
    secret: your-secret-key
    access-token-expiry: 3600
    refresh-token-expiry: 86400
  cors:
    allowed-origins:
      - http://localhost:3000
      - http://localhost:4200
  multi-tenancy:
    header-name: X-Tenant-ID
    default-tenant: default
```

Requirements:

- Use `@ConfigurationProperties(prefix = "taskflow")` with nested static classes or records
- Enable validation: `jwt.secret` must not be blank, `jwt.access-token-expiry` must be positive
- Register with `@EnableConfigurationProperties` or `@ConfigurationPropertiesScan`
- Write `application-dev.yml` and `application-prod.yml` with appropriate values

Checklist:
- [ ] Injecting `AppProperties` into a `@RestController` and returning it as JSON works
- [ ] Binding validation fails fast at startup if secret is blank
- [ ] No raw `@Value` annotations used for these properties

---

**B3 — Custom BeanPostProcessor (10 marks)**

Implement `LoggingBeanPostProcessor` that:

- Implements `BeanPostProcessor` and is annotated `@Component`
- In `postProcessBeforeInitialization`: logs `"[INIT] Initializing bean: {beanName} of type {className}"`
- In `postProcessAfterInitialization`: logs `"[READY] Bean ready: {beanName} (took {elapsed}ms)"`
- Filters out Spring infrastructure beans (beans whose names start with `org.springframework` or `spring`)
- Measures elapsed time between before and after per bean

Checklist:
- [ ] Output is visible on startup in the logs
- [ ] Spring's own infrastructure beans are filtered out
- [ ] The post-processor itself does NOT appear in its own logs (why not? — be ready to explain)

---

**B4 — Conditional Bean Registration (8 marks)**

Create a `NotificationService` interface with two implementations:

- `SmtpNotificationService` — should only register when the property `taskflow.notifications.provider=smtp`
- `NoOpNotificationService` — should register when the property is missing or any other value

Use `@ConditionalOnProperty` for this. Additionally, create a custom condition:

- `@Conditional(CloudEnvironmentCondition.class)` that checks if the environment variable `CLOUD_PROVIDER` is set (not blank)
- If `CLOUD_PROVIDER` is set, register a `CloudMetadataBean` that logs the provider name on `@PostConstruct`

Checklist:
- [ ] Switching the property switches the active implementation
- [ ] Only one `NotificationService` bean exists in the context at any time
- [ ] `CloudMetadataBean` appears only when `CLOUD_PROVIDER` env var is set

---

**B5 — ApplicationListener (6 marks)**

Implement `StartupListener` that:

- Implements `ApplicationListener<ContextRefreshedEvent>`
- On context refresh, logs the total number of beans registered in the `ApplicationContext`
- Logs the names of all beans that implement `BeanPostProcessor`
- Handles the fact that `ContextRefreshedEvent` can fire multiple times in some configurations (guard against duplicate logging)

Checklist:
- [ ] Bean count is logged once on startup
- [ ] `BeanPostProcessor` bean names are listed
- [ ] Running in a test context does not double-log (add a flag or check)

---

**B6 — Profile-Based DataSource (10 marks)**

Create a `@Configuration` class `DataSourceConfig` that:

- Under `@Profile("dev")`: registers a `DataSource` bean pointing at H2 in-memory with `spring.h2.console.enabled=true`
- Under `@Profile("prod")`: registers a `DataSource` bean reading from `taskflow.datasource.*` properties (host, port, name, username, password) — do not hardcode values
- Under `@Profile("dev")`: also registers a `CommandLineRunner` that logs "DEV MODE: H2 console at http://localhost:8080/h2-console"

Checklist:
- [ ] Starting with `-Dspring.profiles.active=dev` gives H2
- [ ] Starting with `-Dspring.profiles.active=prod` gives the Postgres config (need not connect — just correct bean type)
- [ ] No `DataSource` bean exists if neither profile is active (make this explicit)

---

**B7 — Integration Test (8 marks)**

Write a `@SpringBootTest` integration test class `CoreConfigurationTest` that:

- Activates the `dev` profile with `@ActiveProfiles("dev")`
- Asserts that `AppProperties` is correctly loaded and `jwt.secret` is not blank
- Asserts that exactly one `NotificationService` bean is in the context
- Asserts that the `DataSource` bean is of the H2 type (check the JDBC URL contains `h2`)
- Uses `@Autowired ApplicationContext` to verify bean presence

Checklist:
- [ ] All assertions pass with `mvn test`
- [ ] Test fails if you remove `@ActiveProfiles("dev")` (because `DataSource` won't exist) — document this behavior in a comment

---

## Submission Checklist

Before presenting your work for review, verify:

- [ ] `mvn clean install` passes from the root directory
- [ ] Application starts on `dev` profile without errors
- [ ] All 4 `@Component` / lifecycle theory answers are written in your notes
- [ ] You can explain why `postProcessAfterInitialization` receives a potentially proxied bean, not the original
- [ ] You can explain what happens if your `BeanPostProcessor` itself depends on a bean that hasn't been created yet

---

*Present your answers and code when ready. No partial credit for "I know it but can't explain it."*
