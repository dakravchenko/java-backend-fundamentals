# Java Backend Fundamentals

A structured learning journey to deepen my Java backend development skills while transitioning from full-stack development.

## 🎯 Goal

Build production-ready Java backend expertise with focus on:
- Core Java fundamentals that impact backend performance and correctness
- Understanding what frameworks abstract away by building from scratch
- Concurrency and thread-safety
- Modern backend architecture patterns

## 📚 Learning Path Overview

**Total Duration:** 12 weeks  
**Approach:** Build deep understanding before using frameworks

### Phase 0: Core Java Foundations (Weeks 1-2)
Foundation concepts that directly affect backend behavior and performance.

### Phase 1: Backend Foundations (Weeks 3-12)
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
  - Garbage Collection basics
  - Object lifecycle and memory management
  
- [ ] **Concurrency Foundations**
  - volatile, synchronized, atomic types
  - Race conditions and thread-safety patterns

### Exit Criteria
- ✅ Explain HashMap behavior and equals/hashCode importance
- ✅ Explain mutable vs immutable object tradeoffs
- ✅ Design exception handling strategy
- ✅ Reason about thread-safety in simple code
- ✅ Explain stack vs heap at high level

---

## 🔧 Phase 1 — Backend Foundations (Weeks 3-12)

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
- [ ] Central request logging
- [ ] Basic error responses (500, 404)

**Exercises:**
- [ ] Limit thread pool and observe behavior
- [ ] Simulate slow endpoint

**Outcome:** Understand real request lifecycle

---

### Week 5: API Design + Error Handling

**Theory:**
- REST principles
- HTTP methods + idempotency
- Status codes strategy
- Error envelope design
- Correlation IDs

**Practice:**
- [ ] Add requestId per request
- [ ] Standard error response model
- [ ] Validation layer (manual)
- [ ] Global try/catch error handling wrapper

**Exercises:**
- [ ] Return different errors (400, 404, 409, 500)
- [ ] Log with requestId

**Outcome:** Understand why global exception handlers exist

---

### Weeks 6-7: Persistence & Transactions

**Theory:**
- JDBC basics
- Connection pooling (HikariCP)
- Transactions & auto-commit
- Isolation levels (conceptual)
- Indexes (conceptual)

**Practice:**
- [ ] Add Postgres or H2
- [ ] Setup connection pool
- [ ] Implement repository layer
- [ ] Manual transaction boundaries
- [ ] Simulate failure + rollback

**Exercises:**
- [ ] Intentionally forget rollback and observe bad state
- [ ] Add index and compare query plan (conceptual)

**Outcome:** Understand what ORM abstracts

---

### Week 8: Concurrency & Async

**Theory:**
- ExecutorService types
- Future vs CompletableFuture
- Race conditions
- Thread safety

**Practice:**
- [ ] Background job executor
- [ ] Async processing for long tasks
- [ ] Shared mutable state example

**Exercises:**
- [ ] Create race condition bug
- [ ] Fix with synchronization or immutability

**Outcome:** Build backend concurrency intuition

---

### Week 9: Auth & Security Fundamentals

**Theory:**
- Authentication vs Authorization
- Password hashing (bcrypt)
- JWT structure & flow
- CORS basics

**Practice:**
- [ ] User table
- [ ] Password hashing on signup
- [ ] JWT generation
- [ ] Auth filter for protected routes
- [ ] Role-based checks

**Exercises:**
- [ ] Try invalid/expired token handling

**Outcome:** Avoid insecure backend patterns

---

### Weeks 10-11: Architecture & Patterns

**Theory:**
- Layered architecture
- DTO vs Entity
- Service vs Repository
- Manual dependency injection
- Separation of concerns

**Practice:**
- [ ] Refactor to Controller layer
- [ ] Refactor to Service layer
- [ ] Refactor to Repository layer
- [ ] Manual wiring of dependencies

**Exercises:**
- [ ] Move business logic out of controllers

**Outcome:** Understand why DI frameworks exist

---

### Week 12: Framework Transition (Quarkus/Spring)

**Theory:**
- Request lifecycle in framework
- Dependency injection container
- Filters/interceptors
- Configuration

**Practice:**
- [ ] Rebuild same app with framework
- [ ] Compare manual routing vs annotations
- [ ] Compare manual DI vs container
- [ ] Compare manual transactions vs declarative

**Exercises:**
- [ ] Trace one request end-to-end

**Outcome:** Deep understanding of framework abstractions

---

## 🛠️ Tech Stack

- **Language:** Java 17+
- **Build Tool:** Maven / Gradle
- **Database:** PostgreSQL / H2
- **Testing:** JUnit 5
- **IDE:** VS Code with Extension Pack for Java

## 📂 Repository Structure

```
/phase_0_fundamentals
  /collections              # HashMap, List implementations
  /concurrency              # Thread-safety examples
  /streams                  # Data transformation exercises
  /exceptions               # Custom exception hierarchies
  /immutability             # Immutable object patterns
  
/phase_1_backend
  /raw-http-server          # Weeks 3-4: HttpServer implementation
  /api-design               # Week 5: REST & error handling
  /persistence              # Weeks 6-7: JDBC & transactions
  /async                    # Week 8: Concurrency patterns
  /auth                     # Week 9: Authentication & security
  /layered-architecture     # Weeks 10-11: Clean architecture
  /framework-comparison     # Week 12: Spring/Quarkus rebuild
```

## 📈 Weekly Time Structure

- **3 hours:** Theory/reading
- **3 hours:** Hands-on coding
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

## 🎯 Final Goal

Move from pattern-copying to real backend engineering understanding.

**Be able to explain:**
- Why layers exist
- Why transactions matter
- Why DI exists
- How requests are processed

## 📝 Notes

This is a learning repository with practice exercises and experiments. Code here is for educational purposes as I strengthen my Java backend skills by building from scratch before using frameworks.

---

**Learning in public.** Feedback and suggestions welcome!
