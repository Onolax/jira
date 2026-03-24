# Exercise 03 — REST API, Security & Validation

**Project:** TaskFlow Pro (multi-tenant SaaS task management platform)
**This session:** Implement the full secured REST API — auth, RBAC, validation, multi-tenancy, documentation
**Prerequisite:** Exercise 02 complete (all entities, migrations, and repositories exist)
**Total marks:** 100 | **Estimated time:** ~3 hours

---

## What You're Building Today

This session makes the application actually reachable from the outside world, and locks it down correctly. By the end you will have:

- A `SecurityFilterChain` with stateless JWT authentication
- Register/login endpoints issuing access + refresh tokens
- Role-based method security (`ADMIN` vs `MEMBER` vs `VIEWER`)
- Multi-tenancy: every request carries a tenant ID in a header, resolved into a `ThreadLocal`
- Custom Bean Validation constraint (`@UniqueEmail`)
- A global `@RestControllerAdvice` returning RFC 7807 Problem Details on all errors
- OpenAPI/Swagger documentation with JWT bearer scheme
- Full integration tests using `MockMvc`

Section A targets the internal mechanics. These are interview-level questions — don't skip them.

---

## Section A — Theory Questions
**40 marks | ~60 minutes**

---

**A1 — HTTP Request Lifecycle in Spring MVC (6 marks)**

Trace an incoming `POST /api/tasks` request from the moment the OS delivers bytes to the JVM socket, all the way to your `@PostMapping` method returning a response. Include:

- Where the Servlet container (Tomcat) hands off to Spring
- What `DispatcherServlet.doDispatch()` does
- How `HandlerMapping` and `HandlerAdapter` are selected
- Where `@RequestBody` deserialization happens (name the converter type)
- Where response serialization happens on the way back out
- Where Spring Security's filter chain runs relative to the `DispatcherServlet`

---

**A2 — Spring Security Filter Chain (7 marks)**

Spring Security is built entirely on servlet filters. Explain:

- What `SecurityFilterChain` is and how it differs from the old `WebSecurityConfigurerAdapter` approach
- Name five of the built-in filters in the default chain and what each one does (e.g., `UsernamePasswordAuthenticationFilter`, `ExceptionTranslationFilter`, etc.)
- Where does your custom `JwtAuthenticationFilter` fit in the chain relative to `UsernamePasswordAuthenticationFilter`?
- What happens if a request passes your JWT filter but the user doesn't have the required role — which filter handles the authorization failure, and what HTTP status code is returned?
- What is the `SecurityContextHolder` and what threading model does it use by default? What does this mean for async methods?

---

**A3 — JWT vs Session Authentication (5 marks)**

Compare JWT (stateless) vs traditional session-based (stateful) authentication for a multi-tenant SaaS API:

- What does the server store in each approach?
- What is the primary operational advantage of JWT at scale? What is its primary security disadvantage?
- How does token revocation work (or not work) with JWT? Describe one common mitigation strategy that keeps JWT mostly stateless.
- What is the purpose of a refresh token and why do you use a short-lived access token alongside it?

---

**A4 — Method-Level Security Annotations (5 marks)**

Spring has three ways to secure methods: `@PreAuthorize`, `@Secured`, and `@RolesAllowed`.

- What is the functional difference between them?
- What must you add to your `@Configuration` class to enable method-level security?
- `@PreAuthorize("hasRole('ADMIN') and #orgId == authentication.principal.organizationId")` — explain every token in this expression, including how Spring evaluates `authentication.principal.organizationId`
- What happens if you put `@PreAuthorize` on a method inside a `@Service` and call that method from within the same class? Why?

---

**A5 — Bean Validation Internals (5 marks)**

You annotate a request DTO with `@Valid` on the controller method parameter.

- What triggers the validation?
- What exception is thrown when validation fails, and where in the MVC lifecycle is it thrown?
- What is `BindingResult` and how does it change the failure behavior?
- You want a custom constraint `@UniqueEmail` that hits the database to check uniqueness. Where in the validation lifecycle does this custom validator run? Is there a transaction active at that point? If not, what does that mean for your implementation?

---

**A6 — RFC 7807 Problem Details (4 marks)**

Most junior developers return error responses that look like:

```json
{ "error": "User not found", "code": 404 }
```

RFC 7807 defines a standard error body. Describe:

- The five standard fields in an RFC 7807 Problem Details response
- What `Content-Type` header should be returned with a problem details response?
- Why is standardization of error responses important for API consumers?
- Spring 6+ has built-in support for Problem Details — name the class/annotation that enables it

---

**A7 — CORS (4 marks)**

A browser-based frontend at `http://localhost:3000` calls your API at `http://localhost:8080`. CORS blocks it.

- Why does the browser block this even though both are on localhost?
- What is a preflight request and when does the browser send one?
- Spring provides three ways to configure CORS. Name all three and explain when you'd use each.
- Can CORS be bypassed by a non-browser client (e.g., curl, Postman, mobile app)? Why or why not?

---

**A8 — Multi-Tenancy Request Resolution (4 marks)**

TaskFlow Pro is a multi-tenant SaaS. Every request must be scoped to a specific organization.

- Describe three common strategies for conveying the tenant identity in an HTTP request (subdomain, header, JWT claim). What are the tradeoffs of each?
- Why is `ThreadLocal` the standard mechanism for storing request-scoped context in synchronous Spring MVC? What is its danger in async contexts?
- If you store the tenant ID in a `ThreadLocal` in a filter, and then your service method calls `@Async`, does the child thread see the tenant ID? Why not, and how do you fix it?

---

## Section B — Project Exercises
**60 marks | ~120 minutes**

---

**B1 — SecurityFilterChain + JWT Filter (15 marks)**

Set up Spring Security in `taskflow-api`:

**Security Configuration:**
```
- Disable CSRF (stateless API)
- Stateless session management (SessionCreationPolicy.STATELESS)
- Permit: POST /api/auth/**, GET /actuator/health
- Require authentication for all other endpoints
- Add your JwtAuthenticationFilter before UsernamePasswordAuthenticationFilter
- Configure CORS: allow origins from taskflow.cors.allowed-origins, all methods, all headers
```

**JwtAuthenticationFilter** (extends `OncePerRequestFilter`):
```
- Extract Bearer token from Authorization header
- Validate token (signature + expiry)
- If valid: load UserDetails, set Authentication in SecurityContextHolder
- If invalid/missing: do nothing (let downstream filters handle 401)
- Do NOT throw exceptions from this filter for invalid tokens — why not?
```

**JwtService:**
```
- generateAccessToken(UserDetails user, String tenantId) — 1 hour expiry, embeds email + role + tenantId
- generateRefreshToken(String email) — 24 hour expiry
- extractEmail(String token)
- extractTenantId(String token)
- isTokenValid(String token, UserDetails userDetails)
- Use io.jsonwebtoken (JJWT) library — HS256 algorithm, secret from AppProperties
```

**UserDetailsServiceImpl:**
```
- Implements UserDetailsService
- Loads User from UserRepository by email
- Returns a CustomUserDetails that also holds organizationId and role (needed for @PreAuthorize expressions)
```

Checklist:
- [ ] `POST /api/auth/login` works without a token
- [ ] `GET /api/tasks` returns 401 without a token
- [ ] `GET /api/tasks` returns 200 with a valid token
- [ ] Expired token returns 401 (not 500)

---

**B2 — Auth Endpoints (8 marks)**

Implement `AuthController` at `/api/auth`:

**POST /api/auth/register**
```
Request body: { email, password, firstName, lastName, organizationSlug }
- If org exists by slug: add user as MEMBER
- If org doesn't exist: create org + user as ADMIN
- Hash password with BCrypt
- Return: 201 + { accessToken, refreshToken, user: { id, email, role } }
```

**POST /api/auth/login**
```
Request body: { email, password }
- Authenticate via AuthenticationManager
- Return: 200 + { accessToken, refreshToken, expiresIn: 3600 }
- Return 401 with problem details if credentials invalid
```

**POST /api/auth/refresh**
```
Request body: { refreshToken }
- Validate refresh token
- Issue new access token (do NOT issue new refresh token)
- Return 401 if refresh token is expired or invalid
```

Checklist:
- [ ] Passwords are NEVER returned in any response
- [ ] Tokens are generated by `JwtService`
- [ ] Login failure returns Problem Details JSON (not Spring's default `/error` redirect)

---

**B3 — Role-Based Access Control (8 marks)**

Enable method security with `@EnableMethodSecurity`. Apply `@PreAuthorize` rules:

**OrganizationController (`/api/organizations`):**
- `GET /{id}` — any authenticated user in that org
- `PUT /{id}` — ADMIN only
- `DELETE /{id}` — ADMIN only, also verify `#orgId == authentication.principal.organizationId`

**ProjectController (`/api/projects`):**
- `GET /` — MEMBER or ADMIN (list projects in tenant)
- `POST /` — ADMIN or MEMBER (anyone can create a project)
- `DELETE /{id}` — ADMIN or the project owner

**TaskController (`/api/tasks`):**
- `POST /` — any authenticated user
- `PUT /{id}` — task assignee OR project ADMIN
- `DELETE /{id}` — ADMIN only

Create a custom `@interface` `@RequiresTenantAccess` meta-annotation that wraps `@PreAuthorize("@tenantSecurityService.hasAccess(authentication, #tenantId)")` — demonstrate how Spring SpEL can delegate to a bean.

Checklist:
- [ ] VIEWER cannot create tasks (returns 403)
- [ ] MEMBER cannot delete an organization (returns 403)
- [ ] Accessing another tenant's resource returns 403 (not 404 — think about why this matters)

---

**B4 — Custom Validator: @UniqueEmail (5 marks)**

Create a custom Bean Validation constraint:

```java
@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = UniqueEmailValidator.class)
public @interface UniqueEmail {
    String message() default "Email address is already registered";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}
```

`UniqueEmailValidator` implements `ConstraintValidator<UniqueEmail, String>`:
- Inject `UserRepository`
- In `isValid`: return `!userRepository.existsByEmail(value)`
- Handle `null` input gracefully (return true — `@NotNull` handles null separately)

Apply `@UniqueEmail` to the `email` field in `RegisterRequest` DTO.

Checklist:
- [ ] Registering with a duplicate email returns 400 with a validation error (not 500 from a DB constraint violation)
- [ ] The validator is a Spring-managed bean (so DI works)
- [ ] You understand why this validator is not idempotent under concurrent requests (race condition) — add a comment

---

**B5 — Global Exception Handler (8 marks)**

Create `GlobalExceptionHandler` annotated with `@RestControllerAdvice`:

Handle these exceptions with appropriate HTTP status codes and RFC 7807 Problem Details bodies:

| Exception | Status | Problem Type URI |
|---|---|---|
| `MethodArgumentNotValidException` | 400 | `/problems/validation-error` |
| `ConstraintViolationException` | 400 | `/problems/validation-error` |
| `EntityNotFoundException` | 404 | `/problems/not-found` |
| `AccessDeniedException` | 403 | `/problems/forbidden` |
| `ObjectOptimisticLockingFailureException` | 409 | `/problems/conflict` |
| `JwtException` | 401 | `/problems/unauthorized` |
| `Exception` (catch-all) | 500 | `/problems/internal-error` |

For validation errors, include a `violations` field in the response body listing each field and its error message.

Problem Details body structure:
```json
{
  "type": "/problems/validation-error",
  "title": "Validation Failed",
  "status": 400,
  "detail": "One or more fields failed validation",
  "instance": "/api/auth/register",
  "violations": [
    { "field": "email", "message": "Email address is already registered" }
  ]
}
```

Checklist:
- [ ] No `@ExceptionHandler` exists anywhere else in the codebase — all error handling is centralized
- [ ] `Content-Type: application/problem+json` is set on all error responses
- [ ] Stack traces are NEVER returned in responses (configure `server.error.include-stacktrace=never`)

---

**B6 — Multi-Tenancy: TenantContext + TenantFilter (8 marks)**

Implement request-scoped tenant isolation:

**TenantContext:**
```java
public class TenantContext {
    private static final ThreadLocal<String> currentTenant = new ThreadLocal<>();
    public static void setTenantId(String tenantId) { ... }
    public static String getTenantId() { ... }
    public static void clear() { ... }
}
```

**TenantFilter** (extends `OncePerRequestFilter`, ordered BEFORE `JwtAuthenticationFilter`):
```
- Read header: X-Tenant-ID (configured in AppProperties)
- If present: set in TenantContext
- If absent: do NOT reject — some endpoints (auth/register) don't require it
- Always call TenantContext.clear() in a finally block after the filter chain
```

**TenantValidator** (a `@Component`):
```
- Called from service layer on protected operations
- Reads TenantContext.getTenantId()
- Verifies the current user (from SecurityContextHolder) belongs to that organization
- Throws AccessDeniedException if not
```

Apply `TenantValidator.validate()` at the top of every service method that operates on tenant-scoped data.

Checklist:
- [ ] Accessing org A's tasks with org B's JWT + X-Tenant-ID: orgA → 403
- [ ] `TenantContext.clear()` is always called even if an exception occurs mid-request
- [ ] You understand why you can't use `@RequestScope` for the tenant context (it's a Spring bean, not a plain class) — document the tradeoff

---

**B7 — OpenAPI Documentation (4 marks)**

Add `springdoc-openapi-starter-webmvc-ui` and configure:

**OpenAPI bean:**
```
- Title: "TaskFlow Pro API"
- Version: "1.0.0"
- Description includes multi-tenancy note
- SecurityScheme: HTTP Bearer (JWT) named "bearerAuth"
- Apply security globally (all endpoints require bearerAuth by default)
- Exempt: /api/auth/** from security requirement
```

Annotate controllers with `@Tag`, endpoints with `@Operation` and `@ApiResponse` for at minimum:
- Register endpoint: document 201, 400 (validation), 409 (duplicate)
- Task creation: document 201, 400, 401, 403

Checklist:
- [ ] Swagger UI loads at `http://localhost:8080/swagger-ui.html`
- [ ] Clicking "Authorize" and entering a JWT allows testing protected endpoints from the UI
- [ ] All response schemas are documented (not just status codes)

---

**B8 — Integration Tests (4 marks)**

Write `AuthControllerTest` and `TaskControllerTest` using `@SpringBootTest(webEnvironment = RANDOM_PORT)` + `TestRestTemplate`, or `@SpringBootTest` + `MockMvc`:

**AuthControllerTest:**
- Register → should return 201 + tokens
- Register with duplicate email → should return 400 with violations list
- Login with wrong password → should return 401 with problem details

**TaskControllerTest:**
- Create task without token → 401
- Create task with VIEWER role token → 403
- Create task with MEMBER token → 201
- Cross-tenant access: user from org A calls tasks for org B → 403

Checklist:
- [ ] Tests use `@Sql` or `@BeforeEach` to set up database state
- [ ] Tokens are generated by calling the real login endpoint (not hardcoded)
- [ ] Tests are isolated — each test starts from a clean state

---

## Submission Checklist

Before presenting your work for review, verify:

- [ ] `mvn clean install` passes
- [ ] Application starts, Swagger UI is accessible
- [ ] You can demonstrate the full auth flow: register → login → access protected endpoint → token expires → refresh
- [ ] You can explain why throwing an exception from inside `JwtAuthenticationFilter` causes unexpected behavior
- [ ] You can explain the difference between `AuthenticationException` and `AccessDeniedException` and which Spring Security handler catches each
- [ ] You can explain why `SecurityContextHolder` is thread-local and what you must do before passing work to another thread

---

*Present your answers and code when ready. Be prepared to demonstrate the multi-tenant isolation live.*
