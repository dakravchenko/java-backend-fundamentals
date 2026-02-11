# Java Backend Fundamentals

A structured learning journey to deepen my Java backend development skills while transitioning from full-stack development.

## 🎯 Goal

Build production-ready Java backend expertise with focus on:
- Core Java fundamentals that impact backend performance and correctness
- Understanding what frameworks abstract away by building from scratch
- Concurrency and thread-safety
- Modern backend architecture patterns
- Testing and observability from the start

## 📚 Learning Path Overview

**Total Duration:** 14 weeks  
**Approach:** Build deep understanding before using frameworks

### Phase 0: Core Java Foundations (Weeks 1-2)
Foundation concepts that directly affect backend behavior and performance.

### Phase 1: Backend Foundations (Weeks 3-14)
Understand how backends actually work by building without frameworks first.

---

## 📖 Phase 0 — Core Java Foundations (Weeks 1-2)

**Status:** 🚧 In Progress

### Topics

- [ ] **Collections Deep Dive**
  - HashMap internals, equals/hashCode contract
  - ArrayList vs LinkedList performance characteristics
  - ConcurrentHashMap basics
  
- [ ] **Immutability & Object Design**
  - Thread-safe object models
  - Defensive copying
  - final fields and immutable patterns
  
- [ ] **Exceptions & Error Handling**
  - Custom exception hierarchies
  - Checked vs unchecked exceptions
  - Domain exception design
  
- [ ] **Streams & Data Processing**
  - Functional data transformations
  - Collectors and grouping operations
  
- [ ] **JVM Fundamentals**
  - Stack vs Heap memory model
  - Garbage Collection basics (high-level)
  - Object lifecycle and memory management
  
- [ ] **Concurrency Foundations**
  - volatile, synchronized, atomic types
  - Race conditions and thread-safety patterns

- [ ] **Testing Fundamentals**
  - JUnit 5 basics (assertions, lifecycle)
  - Testing exceptions
  - Introduction to Mockito

### Exit Criteria
- ✅ Explain HashMap behavior and equals/hashCode importance
- ✅ Explain mutable vs immutable object tradeoffs
- ✅ Design exception handling strategy
- ✅ Reason about thread-safety in simple code
- ✅ Explain stack vs heap at high level
- ✅ Write basic unit tests with JUnit 5

---

## 🔧 Phase 1 — Backend Foundations (Weeks 3-14)

**Status:** ⏳ Not Started

### Weeks 3-4: How a Backend Actually Works

**Theory:**
- Thread model in Java (Thread, ExecutorService)
- Blocking I/O vs non-blocking (conceptual)
- Request lifecycle: socket → handler → response
- Basic logging (java.util.logging or logback)

**Practice:**
- [ ] Create Java project (no framework)
- [ ] Setup HttpServer (com.sun.net.httpserver.HttpServer)
- [ ] Implement basic router (path + method matching)
- [ ] Add thread pool for request handling
- [ ] JSON parsing (Jackson)
- [ ] Central request logging with correlation IDs
- [ ] Basic error responses (500, 404)
- [ ] Write tests for HTTP handlers

**Exercises:**
- [ ] Limit thread pool and observe behavior
- [ ] Simulate slow endpoint
- [ ] Test error responses

**Outcome:** Understand real request lifecycle

---

### Week 5: REST API Design + Validation

**Theory:**
- REST principles
- HTTP methods + idempotency
- Status codes strategy
- Error envelope design
- Content negotiation
- API versioning strategies
- Pagination patterns

**Practice:**
- [ ] Add requestId per request
- [ ] Standard error response model
- [ ] Validation layer (manual Bean Validation-style)
- [ ] Global try/catch error handling wrapper
- [ ] Implement basic pagination
- [ ] Add API versioning (URI-based)

**Exercises:**
- [ ] Return different errors (400, 404, 409, 500)
- [ ] Log with requestId
- [ ] Test validation logic
- [ ] Handle invalid content types

**Outcome:** Understand why global exception handlers exist and REST best practices

---

### Weeks 6-7: Persistence & Transactions

**Theory:**
- JDBC basics
- Connection pooling (HikariCP)
- Transactions & auto-commit
- Isolation levels (conceptual)
- Indexes (conceptual)
- Database migrations concept

**Practice:**
- [ ] Setup Postgres with Docker
- [ ] Create docker-compose.yml
- [ ] Setup connection pool
- [ ] Implement repository layer
- [ ] Manual transaction boundaries
- [ ] Simulate failure + rollback
- [ ] Write repository tests with H2 in-memory

**Exercises:**
- [ ] Intentionally forget rollback and observe bad state
- [ ] Add index and compare query plan (conceptual)
- [ ] Test rollback behavior

**Outcome:** Understand what ORM abstracts

---

### Week 8: Concurrency Basics

**Theory:**
- Thread safety patterns
- synchronized blocks and methods
- volatile keyword
- Atomic types (AtomicInteger, AtomicReference)
- Race conditions and visibility issues
- Immutability as concurrency solution

**Practice:**
- [ ] Create shared mutable state
- [ ] Demonstrate race condition
- [ ] Fix with synchronized
- [ ] Fix with AtomicInteger
- [ ] Fix with immutability
- [ ] Thread-safe singleton patterns

**Exercises:**
- [ ] Create race condition bug
- [ ] Fix with multiple approaches
- [ ] Test concurrent behavior (challenging but educational)
- [ ] Benchmark different approaches

**Outcome:** Understand thread-safety fundamentals

---

### Week 9: Async & Executors

**Theory:**
- ExecutorService types (fixed, cached, scheduled)
- Future vs CompletableFuture
- Async composition patterns
- Error handling in async code
- Thread pools sizing

**Practice:**
- [ ] Background job executor
- [ ] Async processing for long tasks
- [ ] CompletableFuture chaining
- [ ] Error recovery in async flows
- [ ] Scheduled tasks

**Exercises:**
- [ ] Chain multiple async operations
- [ ] Handle exceptions in CompletableFuture
- [ ] Implement timeout handling
- [ ] Test async code

**Outcome:** Build backend async/concurrency intuition

---

### Week 10: Authentication

**Theory:**
- Authentication vs Authorization
- Password hashing (bcrypt, Argon2)
- JWT structure & flow
- Session vs Token-based auth
- Secure password storage

**Practice:**
- [ ] User table with proper schema
- [ ] Password hashing on signup
- [ ] JWT generation and validation
- [ ] Login endpoint
- [ ] Auth filter for protected routes
- [ ] Token refresh mechanism

**Exercises:**
- [ ] Try invalid/expired token handling
- [ ] Test password hashing
- [ ] Test JWT validation
- [ ] Handle edge cases (empty passwords, etc.)

**Outcome:** Understand authentication fundamentals

---

### Week 11: Authorization & Security

**Theory:**
- Role-based access control (RBAC)
- Permission systems
- CORS fundamentals
- CSRF protection
- Input sanitization
- SQL injection prevention

**Practice:**
- [ ] Role-based checks
- [ ] Permission hierarchy
- [ ] CORS configuration
- [ ] Request validation and sanitization
- [ ] Secure headers
- [ ] Rate limiting basics

**Exercises:**
- [ ] Test different role scenarios
- [ ] Demonstrate SQL injection risk
- [ ] Implement protection
- [ ] Test CORS with different origins

**Outcome:** Avoid insecure backend patterns

---

### Week 12: Architecture & Layering

**Theory:**
- Layered architecture
- DTO vs Entity
- Service vs Repository
- Manual dependency injection
- Separation of concerns
- Single Responsibility Principle

**Practice:**
- [ ] Refactor to Controller layer
- [ ] Refactor to Service layer
- [ ] Refactor to Repository layer
- [ ] Manual wiring of dependencies
- [ ] Create proper DTOs
- [ ] Map between layers

**Exercises:**
- [ ] Move business logic out of controllers
- [ ] Test each layer independently
- [ ] Demonstrate benefits of layering

**Outcome:** Understand why DI frameworks exist

---

### Week 13: Observability & Monitoring

**Theory:**
- Structured logging
- Log levels and when to use them
- Metrics (counters, gauges, timers)
- Health checks
- Correlation IDs across requests
- Monitoring best practices

**Practice:**
- [ ] Implement structured logging (JSON)
- [ ] Add correlation ID to all logs
- [ ] Create health check endpoint
- [ ] Add basic metrics (request count, duration)
- [ ] Log business events
- [ ] Error tracking and alerting concepts

**Exercises:**
- [ ] Trace a request through all logs
- [ ] Identify slow operations from logs
- [ ] Test health check scenarios

**Outcome:** Understand production backend observability

---

### Week 14: Framework Transition (Spring Boot/Quarkus)

**Theory:**
- Request lifecycle in framework
- Dependency injection container
- Filters/interceptors
- Auto-configuration
- Framework conventions
- Configuration management

**Practice:**
- [ ] Rebuild same app with Spring Boot or Quarkus
- [ ] Compare manual routing vs @RestController
- [ ] Compare manual DI vs @Autowired/@Inject
- [ ] Compare manual transactions vs @Transactional
- [ ] Compare manual auth vs Spring Security
- [ ] Use framework testing tools

**Exercises:**
- [ ] Trace one request end-to-end
- [ ] Compare lines of code (manual vs framework)
- [ ] Understand what framework provides

**Outcome:** Deep understanding of framework abstractions and trade-offs

---

## 🛠️ Tech Stack

- **Language:** Java 17+
- **Build Tool:** Maven or Gradle
- **Database:** PostgreSQL (production), H2 (testing)
- **Testing:** JUnit 5, Mockito
- **Container:** Docker & docker-compose
- **Framework (Week 14):** Spring Boot or Quarkus
- **IDE:** VS Code with Extension Pack for Java

## 📂 Repository Structure

```
/src
  /main
    /java
      /fundamentals
        /collections          # HashMap, List implementations
        /concurrency          # Thread-safety examples
        /streams              # Data transformation exercises
        /exceptions           # Custom exception hierarchies
        /immutability         # Immutable object patterns
        /testing              # JUnit fundamentals
      
      /backend
        /http                 # Weeks 3-4: Raw HttpServer
        /rest                 # Week 5: REST API patterns
        /persistence          # Weeks 6-7: JDBC & transactions
        /concurrency          # Week 8: Thread safety patterns
        /async                # Week 9: Async & CompletableFuture
        /auth                 # Week 10: Authentication
        /security             # Week 11: Authorization & security
        /architecture         # Week 12: Layered architecture
        /observability        # Week 13: Logging & monitoring
        /framework            # Week 14: Spring/Quarkus rebuild
  
  /test
    /java
      # Mirror structure for tests

/docker
  docker-compose.yml          # Postgres setup
```

## 📈 Weekly Time Structure

- **3 hours:** Theory/reading
- **3 hours:** Hands-on coding
- **1 hour:** Writing tests and notes
- **Notes:** Keep 'why' questions for deep dives

## 🚀 Background

**Previous Experience:**
- Full-stack developer specializing in TypeScript/React
- Currently working with Java in backend services at work
- Building deeper understanding of Java-specific patterns and JVM behavior

**Why This Repo:**
- Build from first principles before using frameworks
- Understand what Spring Boot/Quarkus abstract away
- Systematic approach to mastering Java backend fundamentals
- Reference material for production work
- Learn by breaking things and fixing them

## 🎯 Final Goal

Move from pattern-copying to real backend engineering understanding.

**Be able to explain:**
- Why layers exist
- Why transactions matter
- Why DI exists
- How requests are processed
- How to debug production issues
- When to use different concurrency patterns
- Security implications of design decisions

## 📝 Notes

This is a learning repository with practice exercises and experiments. Code here is for educational purposes as I strengthen my Java backend skills by building from scratch before using frameworks.

**Learning Philosophy:**
- Build it yourself first, then use the framework
- Break it intentionally to understand edge cases
- Test everything
- Document the 'why' not just the 'how'

---

**Learning in public.** Feedback and suggestions welcome!
