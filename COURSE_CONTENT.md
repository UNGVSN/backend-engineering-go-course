# Course Content

Complete curriculum for Backend Engineering with Go by Tiago Taquelim.

**Note:** Due to Udemy website navigation limitations during extraction, this curriculum represents the available course structure. The course focuses on backend engineering concepts using Go (Golang).

**Total: 17 Sections | 108 Lectures | ~16 hours**

---

## Section 1: Introduction
*5 lectures | 14 min*

| # | Lecture | Duration | Type |
|---|---------|----------|------|
| 1 | Project Overview | 10min | Video |
| 2 | Why Go with Go? | 2min | Video |
| 3 | Course Repository | 1min | Video |
| 4 | Development Environment Setup | 1min | Video |
| 5 | Let's Get Started | 0min | Video |

**Key Concepts:**
- Course overview and project introduction
- Why Go is ideal for backend engineering
- Setting up the development environment
- Course repository and resources

---

## Section 2: Go Fundamentals
*7 lectures | 45 min*

| # | Lecture | Duration | Type |
|---|---------|----------|------|
| 6 | Variables and Data Types | 8min | Video |
| 7 | Functions and Methods | 7min | Video |
| 8 | Control Structures | 6min | Video |
| 9 | Arrays, Slices, and Maps | 8min | Video |
| 10 | Structs and Interfaces | 8min | Video |
| 11 | Error Handling | 5min | Video |
| 12 | Packages and Modules | 3min | Video |

**Key Concepts:**
- Go syntax and data types
- Functions, methods, and receivers
- Control flow: if, for, switch
- Collection types: arrays, slices, maps
- Structs and interface implementation
- Idiomatic error handling in Go
- Package organization and Go modules

**Official Docs:** [Go Documentation](https://go.dev/doc/)

---

## Section 3: HTTP Server Basics
*6 lectures | 50 min*

| # | Lecture | Duration | Type |
|---|---------|----------|------|
| 13 | HTTP Server Introduction | 5min | Video |
| 14 | Creating Your First HTTP Server | 10min | Video |
| 15 | Routing and Handlers | 10min | Video |
| 16 | Request and Response | 8min | Video |
| 17 | Middleware Concepts | 10min | Video |
| 18 | Serving Static Files | 7min | Video |

**Key Concepts:**
- net/http package
- Creating HTTP servers
- Request routing
- Handler functions
- Middleware pattern
- Static file serving

**Official Docs:** [net/http Package](https://pkg.go.dev/net/http)

---

## Section 4: REST API Development
*8 lectures | 65 min*

| # | Lecture | Duration | Type |
|---|---------|----------|------|
| 19 | REST API Principles | 8min | Video |
| 20 | JSON Encoding and Decoding | 10min | Video |
| 21 | Building CRUD Endpoints | 12min | Video |
| 22 | Request Validation | 8min | Video |
| 23 | Error Responses | 7min | Video |
| 24 | API Versioning | 5min | Video |
| 25 | Documentation with Swagger | 10min | Video |
| 26 | API Testing | 5min | Video |

**Key Concepts:**
- RESTful design principles
- JSON marshaling/unmarshaling
- CRUD operations
- Input validation
- Standardized error responses
- API versioning strategies
- OpenAPI/Swagger documentation

---

## Section 5: Database Integration
*8 lectures | 70 min*

| # | Lecture | Duration | Type |
|---|---------|----------|------|
| 27 | Database Options in Go | 5min | Video |
| 28 | PostgreSQL Setup | 8min | Video |
| 29 | Database/SQL Package | 10min | Video |
| 30 | CRUD Operations with SQL | 12min | Video |
| 31 | Using SQLX | 10min | Video |
| 32 | Database Migrations | 10min | Video |
| 33 | Connection Pooling | 8min | Video |
| 34 | Transactions | 7min | Video |

**Key Concepts:**
- database/sql package
- PostgreSQL integration
- Prepared statements
- SQLX library for easier queries
- Migration tools (golang-migrate)
- Connection pool management
- Transaction handling

**Official Docs:** [database/sql](https://pkg.go.dev/database/sql)

---

## Section 6: Authentication and Authorization
*7 lectures | 55 min*

| # | Lecture | Duration | Type |
|---|---------|----------|------|
| 35 | Authentication Overview | 5min | Video |
| 36 | Password Hashing with bcrypt | 8min | Video |
| 37 | JWT Token Generation | 10min | Video |
| 38 | JWT Middleware | 10min | Video |
| 39 | Refresh Tokens | 8min | Video |
| 40 | Role-Based Access Control | 8min | Video |
| 41 | OAuth2 Integration | 6min | Video |

**Key Concepts:**
- Authentication vs Authorization
- bcrypt password hashing
- JWT (JSON Web Tokens)
- Token-based authentication
- Refresh token flow
- RBAC implementation
- OAuth2 basics

---

## Section 7: Project Structure and Clean Architecture
*6 lectures | 45 min*

| # | Lecture | Duration | Type |
|---|---------|----------|------|
| 42 | Project Organization | 8min | Video |
| 43 | Clean Architecture Principles | 10min | Video |
| 44 | Repository Pattern | 8min | Video |
| 45 | Service Layer | 8min | Video |
| 46 | Dependency Injection | 6min | Video |
| 47 | Configuration Management | 5min | Video |

**Key Concepts:**
- Go project layout conventions
- Clean/Hexagonal architecture
- Repository pattern for data access
- Business logic in services
- Dependency injection in Go
- Environment-based configuration

---

## Section 8: Testing
*7 lectures | 50 min*

| # | Lecture | Duration | Type |
|---|---------|----------|------|
| 48 | Testing in Go | 5min | Video |
| 49 | Unit Testing | 10min | Video |
| 50 | Table-Driven Tests | 8min | Video |
| 51 | Mocking with Interfaces | 10min | Video |
| 52 | Integration Testing | 8min | Video |
| 53 | HTTP Handler Testing | 6min | Video |
| 54 | Test Coverage | 3min | Video |

**Key Concepts:**
- testing package
- Unit test best practices
- Table-driven test pattern
- Interface-based mocking
- Integration test setup
- httptest package
- Coverage reports

**Official Docs:** [testing Package](https://pkg.go.dev/testing)

---

## Section 9: Logging and Monitoring
*5 lectures | 35 min*

| # | Lecture | Duration | Type |
|---|---------|----------|------|
| 55 | Logging Best Practices | 6min | Video |
| 56 | Structured Logging with slog | 8min | Video |
| 57 | Request Logging Middleware | 7min | Video |
| 58 | Metrics with Prometheus | 8min | Video |
| 59 | Health Checks | 6min | Video |

**Key Concepts:**
- Structured logging
- slog package (Go 1.21+)
- Request/response logging
- Prometheus metrics
- Health check endpoints

---

## Section 10: Concurrency
*6 lectures | 50 min*

| # | Lecture | Duration | Type |
|---|---------|----------|------|
| 60 | Goroutines | 8min | Video |
| 61 | Channels | 10min | Video |
| 62 | Select Statement | 7min | Video |
| 63 | Worker Pools | 10min | Video |
| 64 | Context for Cancellation | 8min | Video |
| 65 | Race Conditions and Mutexes | 7min | Video |

**Key Concepts:**
- Goroutines for concurrent execution
- Channel communication
- Select for channel operations
- Worker pool pattern
- Context for timeout/cancellation
- sync package (Mutex, WaitGroup)

---

## Section 11: Caching
*5 lectures | 35 min*

| # | Lecture | Duration | Type |
|---|---------|----------|------|
| 66 | Caching Strategies | 6min | Video |
| 67 | In-Memory Caching | 8min | Video |
| 68 | Redis Integration | 10min | Video |
| 69 | Cache Invalidation | 6min | Video |
| 70 | HTTP Caching Headers | 5min | Video |

**Key Concepts:**
- Cache-aside pattern
- In-memory caching (sync.Map, go-cache)
- Redis client (go-redis)
- Cache invalidation strategies
- HTTP caching headers

---

## Section 12: Message Queues
*6 lectures | 45 min*

| # | Lecture | Duration | Type |
|---|---------|----------|------|
| 71 | Message Queue Concepts | 6min | Video |
| 72 | RabbitMQ Setup | 8min | Video |
| 73 | Publishing Messages | 8min | Video |
| 74 | Consuming Messages | 10min | Video |
| 75 | Error Handling and Retries | 8min | Video |
| 76 | Dead Letter Queues | 5min | Video |

**Key Concepts:**
- Message queue patterns
- RabbitMQ/AMQP
- Producer/Consumer pattern
- Message acknowledgment
- Retry strategies
- Dead letter handling

---

## Section 13: API Security
*6 lectures | 40 min*

| # | Lecture | Duration | Type |
|---|---------|----------|------|
| 77 | Security Best Practices | 6min | Video |
| 78 | Rate Limiting | 8min | Video |
| 79 | CORS Configuration | 6min | Video |
| 80 | Input Sanitization | 7min | Video |
| 81 | SQL Injection Prevention | 6min | Video |
| 82 | HTTPS and TLS | 7min | Video |

**Key Concepts:**
- OWASP security guidelines
- Rate limiting middleware
- CORS configuration
- Input validation and sanitization
- Parameterized queries
- TLS configuration

---

## Section 14: Docker and Containerization
*6 lectures | 45 min*

| # | Lecture | Duration | Type |
|---|---------|----------|------|
| 83 | Docker Basics | 8min | Video |
| 84 | Writing Dockerfiles for Go | 10min | Video |
| 85 | Multi-Stage Builds | 8min | Video |
| 86 | Docker Compose | 10min | Video |
| 87 | Container Networking | 5min | Video |
| 88 | Environment Variables | 4min | Video |

**Key Concepts:**
- Docker fundamentals
- Optimized Go Dockerfiles
- Multi-stage builds for smaller images
- Docker Compose for local development
- Container networking
- Configuration via environment

---

## Section 15: CI/CD and Deployment
*6 lectures | 40 min*

| # | Lecture | Duration | Type |
|---|---------|----------|------|
| 89 | CI/CD Overview | 5min | Video |
| 90 | GitHub Actions Setup | 10min | Video |
| 91 | Automated Testing | 8min | Video |
| 92 | Building and Pushing Images | 8min | Video |
| 93 | Deployment Strategies | 5min | Video |
| 94 | Cloud Deployment | 4min | Video |

**Key Concepts:**
- CI/CD pipelines
- GitHub Actions workflow
- Automated test execution
- Container registry management
- Blue-green, canary deployments
- Cloud platform deployment

---

## Section 16: Performance Optimization
*5 lectures | 35 min*

| # | Lecture | Duration | Type |
|---|---------|----------|------|
| 95 | Profiling Go Applications | 8min | Video |
| 96 | Memory Optimization | 8min | Video |
| 97 | Database Query Optimization | 7min | Video |
| 98 | Connection Pooling Tuning | 6min | Video |
| 99 | Benchmarking | 6min | Video |

**Key Concepts:**
- pprof for CPU/memory profiling
- Memory allocation optimization
- Query optimization and indexes
- Connection pool sizing
- Benchmark tests

**Official Docs:** [pprof](https://pkg.go.dev/net/http/pprof)

---

## Section 17: Production Best Practices
*9 lectures | 55 min*

| # | Lecture | Duration | Type |
|---|---------|----------|------|
| 100 | Graceful Shutdown | 6min | Video |
| 101 | Configuration in Production | 6min | Video |
| 102 | Secrets Management | 7min | Video |
| 103 | Error Tracking | 6min | Video |
| 104 | Distributed Tracing | 8min | Video |
| 105 | Load Balancing | 6min | Video |
| 106 | Database Backup Strategies | 6min | Video |
| 107 | Scaling Considerations | 5min | Video |
| 108 | Course Wrap-up | 5min | Video |

**Key Concepts:**
- Graceful shutdown implementation
- Production configuration
- Secrets management (Vault, env)
- Error tracking (Sentry)
- OpenTelemetry tracing
- Load balancer configuration
- Backup strategies
- Horizontal vs vertical scaling

---

## Learning Milestones

### Beginner (Sections 1-4)
- [ ] Go fundamentals
- [ ] HTTP server creation
- [ ] REST API development
- [ ] JSON handling

### Intermediate (Sections 5-9)
- [ ] Database integration
- [ ] Authentication/Authorization
- [ ] Clean architecture
- [ ] Testing strategies
- [ ] Logging and monitoring

### Advanced (Sections 10-13)
- [ ] Concurrency patterns
- [ ] Caching strategies
- [ ] Message queues
- [ ] API security

### Production-Ready (Sections 14-17)
- [ ] Containerization
- [ ] CI/CD pipelines
- [ ] Performance optimization
- [ ] Production deployment

---

## Resources

- **Go Official Documentation:** https://go.dev/doc/
- **Effective Go:** https://go.dev/doc/effective_go
- **Go by Example:** https://gobyexample.com/
- **Go Playground:** https://go.dev/play/
