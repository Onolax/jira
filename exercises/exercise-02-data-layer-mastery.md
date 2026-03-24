# Exercise 02 — Data Layer Mastery

**Project:** TaskFlow Pro (multi-tenant SaaS task management platform)
**This session:** Design and implement the full data model — entities, migrations, repositories, caching
**Prerequisite:** Exercise 01 complete (`taskflow-pro` multi-module project exists and starts)
**Total marks:** 100 | **Estimated time:** ~3.5 hours

---

## What You're Building Today

You're implementing the persistence layer that the rest of the application depends on. By the end of this session you will have:

- Six JPA entities with correct relationships, fetch strategies, cascade rules, and auditing
- Four Flyway migration scripts that build the schema incrementally
- Spring Data JPA repositories with custom JPQL, Specification-based filtering, and `@EntityGraph`
- Redis caching on read-heavy operations with explicit eviction on mutations
- Soft delete pattern so records are never permanently removed
- Integration tests using `@DataJpaTest` with a real (in-memory) schema

Section A is designed to expose the corners of JPA/Hibernate that AI-assisted devs consistently skip. These are exactly the questions that trip people up in senior interviews.

---

## Section A — Theory Questions
**35 marks | ~50 minutes**

---

**A1 — Entity State Machine (8 marks)**

Describe all four Hibernate entity states: Transient, Persistent, Detached, Removed.

For each state:
- Define what it means for the entity's relationship to the Hibernate Session/persistence context
- Show a minimal code example that puts an entity into that state

Then answer: what happens when you call `entityManager.merge(detachedEntity)`? Walk through what Hibernate does internally — does it issue a SELECT first? What if the entity doesn't exist in the DB?

---

**A2 — Fetch Strategy Failures (5 marks)**

`FetchType.LAZY` is the recommended default, yet it causes a well-known runtime exception in certain situations. Name the exception, describe exactly what triggers it, and give two different solutions (not both involving `FetchType.EAGER`).

Also: `FetchType.EAGER` has its own failure mode. Describe a scenario where using `EAGER` on a collection causes a query result to silently multiply — what is this phenomenon called and why does it happen?

---

**A3 — The N+1 Problem (6 marks)**

You have a `Project` entity with a `@OneToMany` list of `Task` entities (lazily loaded). You write:

```java
List<Project> projects = projectRepository.findAll();
projects.forEach(p -> System.out.println(p.getTasks().size()));
```

- How many SQL queries execute? (express as a formula)
- What tool/configuration would you enable to detect this in logs?
- Give three distinct solutions. At least one must involve JPQL, at least one must involve `@EntityGraph`.

---

**A4 — CascadeType Danger (4 marks)**

You have a `User` entity with `@OneToMany(cascade = CascadeType.ALL) List<Task> tasks`.

A developer calls `userRepository.delete(user)`. What happens to the tasks?

Now the developer adds a new task to the list and calls `userRepository.save(user)`. What happens?

Which `CascadeType` is the most dangerous in a multi-tenant system and why? What is the one cascade type you'd almost never use on a `@ManyToMany` relationship?

---

**A5 — @Transactional Internals (5 marks)**

When Spring encounters `@Transactional` on a method, it doesn't modify your class. What does it actually do? Name the mechanism.

Then explain:
- What happens if a `@Transactional` method calls another `@Transactional` method within the same class (same instance)?
- What is the default propagation behavior and what does it mean?
- What is the difference in behavior between `@Transactional(rollbackFor = Exception.class)` and the default?
- Under what condition does Spring NOT roll back a transaction even when an exception is thrown?

---

**A6 — Optimistic Locking (4 marks)**

Your `Task` entity has a `@Version Long version` field. Two API requests read the same task simultaneously (both get version = 5), and both try to update it.

- Walk through exactly what SQL Hibernate generates for the update
- What exception is thrown when the second update fails?
- Where in your application layer should you catch this exception and what should you do (hint: think about user-facing API behavior)?
- What is pessimistic locking and when would you choose it over optimistic?

---

**A7 — Specification API (3 marks)**

A junior developer suggests writing a separate repository method for every combination of filters users might apply to tasks (by status, by assignee, by due date, by priority — that's 15 combinations).

Explain why `Specification<T>` is the right answer, how specifications compose, and what interface your repository must extend to use them.

---

## Section B — Project Exercises
**65 marks | ~150 minutes**

---

**B1 — Entity Design (18 marks)**

In `taskflow-domain`, create the following six entities. All entities should extend a `BaseEntity` with:
- `@Id @GeneratedValue(strategy = GenerationType.SEQUENCE)` — use a named sequence per entity
- `@CreatedDate`, `@LastModifiedDate` (JPA Auditing)
- `@CreatedBy`, `@LastModifiedBy` using `AuditorAware<String>` (return the current user's email)
- `@Version Long version` for optimistic locking
- `deletedAt` timestamp for soft delete (null = not deleted)

**Organization**
```
- id, name (not null, unique), slug (not null, unique), plan (enum: FREE/PRO/ENTERPRISE)
- createdAt, updatedAt (from BaseEntity)
- @OneToMany users, projects
```

**User**
```
- id, email (unique, not null), passwordHash, firstName, lastName
- role (enum: ADMIN/MEMBER/VIEWER)
- @ManyToOne Organization (not null) — fetch LAZY
- @ManyToMany projects (the projects this user is a member of)
- enabled (boolean, default true)
```

**Project**
```
- id, name, description, status (enum: ACTIVE/ARCHIVED/DELETED)
- @ManyToOne Organization — fetch LAZY
- @ManyToMany members (Users)
- @OneToMany tasks — fetch LAZY, cascade PERSIST+MERGE (NOT ALL — explain why in a comment)
```

**Task**
```
- id, title (not null), description, priority (enum: LOW/MEDIUM/HIGH/CRITICAL)
- status (enum: TODO/IN_PROGRESS/IN_REVIEW/DONE)
- dueDate (LocalDate), estimatedHours (BigDecimal)
- @ManyToOne Project — fetch LAZY
- @ManyToOne User assignee — fetch LAZY, nullable
- @OneToMany comments — fetch LAZY, cascade ALL, orphanRemoval=true
```

**Comment**
```
- id, content (not null, max 2000 chars), edited (boolean)
- @ManyToOne Task — fetch LAZY
- @ManyToOne User author — fetch LAZY
```

**TaskAssignment** (audit table for task assignment history)
```
- id, assignedAt (Instant), unassignedAt (Instant, nullable)
- @ManyToOne Task
- @ManyToOne User assignee
- @ManyToOne User assignedBy
```

Checklist:
- [ ] All relationships have explicit `fetch` type specified (no implicit defaults)
- [ ] Bidirectional relationships have correct `mappedBy` on the inverse side
- [ ] `@EqualsAndHashCode` does NOT use the collection fields (explain why in a comment)
- [ ] JPA Auditing is enabled via `@EnableJpaAuditing` and `AuditorAware` bean is registered

---

**B2 — Flyway Migrations (10 marks)**

Create migration scripts in `taskflow-infrastructure/src/main/resources/db/migration/`:

**V1__create_organizations.sql** — organizations table with constraints
**V2__create_users.sql** — users table, FK to organizations, unique index on email
**V3__create_projects_and_tasks.sql** — projects, tasks, comments, project_members join table, task_assignments
**V4__seed_dev_data.sql** — insert one organization, two users (ADMIN + MEMBER), one project, three tasks in various states

Requirements:
- All foreign keys must have explicit `ON DELETE RESTRICT` or `ON DELETE CASCADE` — choose deliberately and add a comment explaining your choice
- Add indexes on columns you'll query frequently: `tasks.status`, `tasks.assignee_id`, `tasks.project_id`, `users.email`, `users.organization_id`
- V4 must only run in dev (use Flyway's `locations` config to separate it, or use a `dev` profile to conditionally set `spring.flyway.locations`)

Checklist:
- [ ] `spring.flyway.validate-on-migrate=true` is set — Flyway hashes match entity mappings
- [ ] All migrations are repeatable and idempotent (won't break on re-run from clean state)
- [ ] V4 does NOT run in prod profile

---

**B3 — Repositories (15 marks)**

Create repository interfaces in `taskflow-infrastructure`:

**OrganizationRepository** extends `JpaRepository<Organization, Long>`:
- `findBySlug(String slug)` — auto-derived
- `existsBySlugAndIdNot(String slug, Long id)` — for uniqueness check on update

**UserRepository** extends `JpaRepository<User, Long>`, `JpaSpecificationExecutor<User>`:
- `findByEmail(String email)` returns `Optional<User>`
- `findAllByOrganizationIdAndEnabledTrue(Long orgId, Pageable pageable)` — auto-derived with pagination
- Custom JPQL: `findWithProjectsByEmail` — join fetch the user's projects to avoid N+1 when loading a user's dashboard

**TaskRepository** extends `JpaRepository<Task, Long>`, `JpaSpecificationExecutor<Task>`:
- Auto-derived: `findAllByProjectIdAndDeletedAtIsNull(Long projectId, Pageable pageable)`
- Custom JPQL: find all tasks assigned to a user in a given organization, ordered by priority then dueDate
- `@EntityGraph` variant of `findById` that eagerly fetches `assignee` and `project` in one query (name it `findByIdWithDetails`)
- Native query: count tasks grouped by status for a given project (returns `List<Object[]>` or use a projection interface)

**TaskSpecification** (static factory class):
- `hasStatus(TaskStatus status)` — nullable filter
- `hasAssignee(Long userId)` — nullable filter
- `dueBefore(LocalDate date)` — nullable filter
- `hasPriority(TaskPriority priority)` — nullable filter
- Demonstrate combining these in a test: tasks that are `IN_PROGRESS`, assigned to user 1, due before end of month

Checklist:
- [ ] `Pageable` results include total element count (use `Page<T>`, not `Slice<T>`, and explain the difference)
- [ ] `@EntityGraph` query generates a single SQL statement (verify with `spring.jpa.show-sql=true`)
- [ ] Specification filters correctly handle `null` inputs (skip the predicate, don't add `WHERE x = null`)

---

**B4 — N+1 Fix Demo (5 marks)**

Write a small `@Service` class `TaskDashboardService` with two methods:

1. `getDashboardNaive(Long projectId)` — fetches all tasks, then accesses `task.getAssignee().getEmail()` for each → intentionally triggers N+1
2. `getDashboardOptimized(Long projectId)` — uses `@EntityGraph` or JPQL `JOIN FETCH` to load everything in one query

Add `spring.jpa.show-sql=true` and `spring.jpa.properties.hibernate.format_sql=true` in `application-dev.yml`.

Checklist:
- [ ] Running method 1 shows N+1 queries in logs
- [ ] Running method 2 shows a single query with a JOIN
- [ ] You can explain why `JOIN FETCH` on a collection breaks `Pageable` total count (this is a known gotcha)

---

**B5 — Redis Caching (10 marks)**

Add Redis caching to the application:

Configure Redis:
- Add `spring-boot-starter-data-redis` and `spring-boot-starter-cache`
- Configure `RedisCacheConfiguration` bean with: TTL of 10 minutes, `StringRedisSerializer` for keys, `GenericJackson2JsonRedisSerializer` for values, disable caching of null values
- Enable caching with `@EnableCaching`

Apply caching to `OrganizationService`:
- `@Cacheable(value = "organizations", key = "#slug")` on `findBySlug`
- `@CacheEvict(value = "organizations", key = "#result.slug")` on `createOrganization`
- `@CachePut(value = "organizations", key = "#result.slug")` on `updateOrganization`

Apply caching to `TaskService`:
- `@Cacheable(value = "tasks", key = "#id + ':' + #tenantId")` on `findTaskById`
- `@CacheEvict(value = "tasks", key = "#task.id + ':' + #tenantId")` on `updateTask` and `deleteTask`

Checklist:
- [ ] Second call to `findBySlug` with the same argument does NOT hit the database (verify with `show-sql`)
- [ ] Cache key includes tenant ID to prevent cross-tenant data leakage (critical in multi-tenant systems)
- [ ] `@CacheEvict` fires correctly — after update, next read fetches fresh data

---

**B6 — Soft Delete (4 marks)**

Implement soft delete using Hibernate's `@SQLRestriction` (Hibernate 6+) or `@Where` (Hibernate 5):

- On `Task`: `@SQLRestriction("deleted_at IS NULL")`
- Implement `TaskRepository.softDelete(Long id)` — sets `deletedAt = Instant.now()` without calling `delete()`
- Verify that `findAll()` automatically excludes soft-deleted tasks
- Write a separate `@Query` method `findAllIncludingDeleted(Long projectId)` that bypasses the filter

Checklist:
- [ ] `taskRepository.findAll()` never returns soft-deleted tasks
- [ ] The admin-only `findAllIncludingDeleted` does return them
- [ ] Hard delete is not called anywhere for tasks (add a comment explaining the business reason)

---

**B7 — @DataJpaTest Integration Tests (3 marks)**

Write a `TaskRepositoryTest` using `@DataJpaTest`:

- Uses H2 in-memory (no Redis, no full context)
- Saves an `Organization`, `User`, `Project`, and three `Task` entities in `@BeforeEach`
- Tests:
  - `findAllByProjectIdAndDeletedAtIsNull` returns only non-deleted tasks
  - Specification-based query combining status + assignee filters works correctly
  - Optimistic locking: simulate concurrent update by manually setting `version` field — verify `ObjectOptimisticLockingFailureException` is thrown
  - Pagination: `findAll(pageable)` returns correct page size and total count

Checklist:
- [ ] Tests pass with `mvn test -pl taskflow-infrastructure`
- [ ] No `@SpringBootTest` — this is a slice test (faster, no web layer)

---

## Submission Checklist

Before presenting your work for review, verify:

- [ ] `mvn clean install` passes
- [ ] Application starts on `dev` profile, Flyway runs all 4 migrations
- [ ] H2 console shows the correct schema at `http://localhost:8080/h2-console`
- [ ] You can explain the difference between `Page<T>` and `Slice<T>` and when each is appropriate
- [ ] You can explain why you should not use `CascadeType.ALL` on a `@ManyToMany` relationship
- [ ] You can explain what `orphanRemoval = true` does and how it differs from `CascadeType.REMOVE`
- [ ] All six entities are in `taskflow-domain` (no Spring dependencies in that module)

---

*Present your answers and code when ready. Be prepared to run the application live and demonstrate the N+1 fix.*
