# Elpima API — Technical Architecture & Codebase Specification

> **Document Classification:** Engineering Architectural Blueprint & Technical Reference  
> **Target Audience:** Senior Software Engineers, Software Architects, DevOps Engineers, and Technical Leads  
> **System Name:** Elpima Surgicals Limited API (`elpima-api`)  
> **Version:** 1.0.0 (Production)  
> **Runtime Target:** Node.js 20+ (ES Modules, Strict)  
> **Primary Authors/Maintainers:** Elpima Engineering & Architecture Team  

---

## Table of Contents

1. [Codebase Overview and Documentation](#1-codebase-overview-and-documentation)
   - 1.1 Executive System Definition
   - 1.2 Core Business Problems Solved
   - 1.3 Business Domain & Operational Context
   - 1.4 Actor Taxonomy & Role Hierarchies
   - 1.5 Functional Capability Matrix
   - 1.6 Technology Stack & Dependency Catalog
   - 1.7 End-to-End Execution Flow
2. [System Architecture and Design](#2-system-architecture-and-design)
   - 2.1 Architectural Classification (Modular Monolith with Dual-Process Model)
   - 2.2 Dual-Process Topology (`server.js` vs. `worker.js`)
   - 2.3 Layered Request Pipeline
   - 2.4 State Management & Universal Caching Strategy
   - 2.5 Real-Time Event Architecture (SSE + Redis Pub/Sub)
   - 2.6 Authentication, Session & Token Lineage Architecture
   - 2.7 Cross-Cutting Infrastructure (Correlation IDs, Logging, Security Middlewares)
   - 2.8 System Architecture Diagrams (Mermaid)
3. [Project Structure and Code Organization](#3-project-structure-and-code-organization)
   - 3.1 Annotated Directory Structure
   - 3.2 Critical Configuration & Bootstrap Files
   - 3.3 Domain Feature Modules Decomposition
   - 3.4 Shared Services, Utilities, and Middlewares
   - 3.5 Codebase Navigation & Extension Blueprint
4. [API Architecture and Route Documentation](#4-api-architecture-and-route-documentation)
   - 4.1 Route Registration & Versioning Hierarchy
   - 4.2 Standard Request & Response Envelopes
   - 4.3 Validation Architecture (Zod Schemas)
   - 4.4 Tiered Rate Limiting Policies
   - 4.5 Comprehensive Route Catalog (All 57 Endpoints Documented)
   - 4.6 End-to-End Endpoint Traceability Walkthroughs
5. [Business Logic and Application Workflows](#5-business-logic-and-application-workflows)
   - 5.1 Public Quote / RFQ Generation & Point-in-Time Snapshotting
   - 5.2 Dynamic WhatsApp Deep Link Encoding
   - 5.3 On-the-Fly Proforma PDF Invoicing (Vector Graphics)
   - 5.4 Anti-Theft Refresh Token Rotation with Grace Window
   - 5.5 RFC 6238 TOTP Two-Factor Authentication & Single-Use Recovery
   - 5.6 Real-Time In-App Alerting & Unread Synchronization
   - 5.7 Workflow Sequence Diagrams (Mermaid)
6. [Database Architecture and Data Flow](#6-database-architecture-and-data-flow)
   - 6.1 Database Engine & Connection Pool Strategy
   - 6.2 Entity-Relationship Diagram (ERD)
   - 6.3 Relational Model Specifications & Cascade Semantics
   - 6.4 Indexing & Query Optimization Strategy
   - 6.5 Concurrency, Idempotency & Data Consistency Controls
7. [Architectural Trade-offs and Engineering Decisions](#7-architectural-trade-offs-and-engineering-decisions)
   - 7.1 Comprehensive Trade-Off Matrix
   - 7.2 Deep-Dive Justifications (Why Alternatives Were Rejected)
8. [Security, Reliability, and Performance Assessment](#8-security-reliability-and-performance-assessment)
   - 8.1 Threat Modeling & Defense-in-Depth Implementation
   - 8.2 Cryptographic Rigor & Token Security
   - 8.3 Network & Transport Protections (Slowloris, DoS, HPP)
   - 8.4 Resource Bounds & Memory Management (OOM Protection)
   - 8.5 Query Efficiency & Relational Constraints Analysis
9. [Technical Debt and Areas for Improvement](#9-technical-debt-and-areas-for-improvement)
   - 9.1 Itemized Technical Debt Ledger
   - 9.2 Critical & High Priority Remediation Roadmaps
10. [Testing and Deployment Architecture](#10-testing-and-deployment-architecture)
    - 10.1 Automated Testing Architecture (Vitest Suite)
    - 10.2 Containerization & Multi-Stage Dockerfile Specification
    - 10.3 Cloud Platform Deployment Blueprint (`render.yaml`)
    - 10.4 Observability, Metrics & Telemetry
11. [Developer Onboarding Guide](#11-developer-onboarding-guide)
    - 11.1 Local Environment Bootstrapping
    - 11.2 Database Seeding & Verification
    - 11.3 Adding New Features: Step-by-Step Recipe
    - 11.4 Mandatory Engineering Conventions & Static Rules
12. [Executive Technical Summary](#12-executive-technical-summary)
    - 12.1 System Readiness Assessment
    - 12.2 Strengths & Competitive Engineering Moats
    - 12.3 Top 5 Prioritized Engineering Focus Areas

---

## 1. Codebase Overview and Documentation

### 1.1 Executive System Definition
The `elpima-api` repository is the core enterprise backend system for **Elpima Surgicals Limited** (corporate registration RC-1849204), a premier medical, hospital, and surgical instrument importer and distributor operating in Nigeria and West Africa. The service exposes a secure, high-concurrency RESTful API and real-time Server-Sent Events (SSE) notification bus designed to power two distinct client applications:
1. **Public Digital Catalog & RFQ Portal**: A clinical storefront where surgeons, hospital theater nurses, biomedical engineers, and institutional procurement directors explore surgical products, filter by clinical specialty, inspect regulatory compliance certifications, and generate binding Request-for-Quotation (RFQ) packages.
2. **Administrative Sales & Operations Dashboard**: An operations hub where Supervising Managers and Super-Administrators triage incoming quotations, assign inquiries, manage inventory availability, monitor audit trails, inspect business analytics, and track procurement fulfillment.

### 1.2 Core Business Problems Solved
Traditional business-to-consumer (B2C) e-commerce paradigms collapse when applied to high-stakes surgical equipment distribution in emerging markets:
- **Foreign Exchange (FX) Volatility & Dynamic Costing**: Surgical instruments, endoscopic visualization towers, and orthopedic implants are manufactured abroad and imported against volatile foreign exchange rates (NGN/USD/EUR). Publishing static public retail prices creates immediate commercial exposure. The Elpima platform replaces fixed checkout pricing with an interactive **Quotation & RFQ Engine** that dynamically structures inquiries without exposing commercial rates to public web scraping.
- **Institutional Procurement Friction**: Hospital procurement is bureaucratic. Clinical theater sets costing tens of millions of Naira cannot be paid via standard consumer debit card checkout widgets. Hospital committees demand multi-signoff proforma invoices, technical spec sheets, and delivery schedule guarantees. The system captures institutional metadata (hospital name, department, delivery city) and immediately issues formal point-in-time quote references and vector-rendered PDF proforma documents.
- **The WhatsApp Clinical Workflow**: Across sub-Saharan Africa, clinical communication occurs over WhatsApp. Surgeons and theater superintendents communicate urgent equipment requirements directly through mobile chat. The system bridges structured web browsing with mobile messaging by synthesizing incoming quotes into formatted, URL-encoded WhatsApp deep links directed at the sales desk.
- **Clinical Taxonomy & Compliance Validation**: Generalist search engines fail in healthcare. Doctors require precise indexing by surgical discipline (e.g., Laparoscopy, Orthopedics, Neurosurgery, Cardiothoracic, OB/GYN) alongside verified regulatory compliance badges (ISO 13485, CE Mark, NAFDAC registration numbers, and autoclavability ratings).

### 1.3 Business Domain & Operational Context
The system operates within the regulated medical device distribution sector. Its operational boundaries encompass catalog discovery, customer quote acquisition, sales workflow transition, inventory status signaling, and regulatory audit logging. The platform is not an ERP or accounting ledger; financial settlement occurs out-of-band via institutional bank transfers, letters of credit, or government procurement vouchers.

### 1.4 Actor Taxonomy & Role Hierarchies
The authorization model is enforced via the `Role` database enumeration:

```mermaid
graph TD
    Public[Public Clinician / Procurement Officer] -->|Unauthenticated / Anonymous| BrowseCatalog[Browse Products & Categories]
    Public -->|Idempotency-Protected| SubmitRFQ[Submit Quote Inquiry & Trigger WhatsApp]
    Public -->|Rate-Limited| DownloadPDF[Download Vector Proforma PDF]

    Staff[Staff Member] --> Manager[SUPERVISING_MANAGER]
    Staff --> SuperAdmin[SUPER_ADMIN]

    Manager -->|Bearer JWT + RBAC| ManageCatalog[Create / Update Products & Stock Status]
    Manager -->|Bearer JWT + RBAC| ReviewQuotes[Triage & Update Quotes: NEW -> FULFILLED]
    Manager -->|SSE text/event-stream| LiveAlerts[Receive Real-Time RFQ Alerts]
    Manager -->|Bearer JWT + RBAC| DashboardMetrics[Access Analytics Dashboard]

    SuperAdmin -->|All Manager Capabilities| ManageCatalog
    SuperAdmin -->|Audit Governance| InspectAuditLogs[Inspect Immutable Audit Logs]
    SuperAdmin -->|Staff Provisioning| ManageStaff[Create / Suspend Supervising Managers]
    SuperAdmin -->|Quote Assignment| AssignQuotes[Assign Inquiries to Specific Staff]
    SuperAdmin -->|Global Config| StoreSettings[Update Corporate Contact & WhatsApp Desk]
```

- **Public Anonymous User**: No credentials required. Constrained by IP-based global, quotation, and PDF rate limiters. Can search active catalog items, read specs, download proforma PDFs by unique reference, and submit quotes.
- **`SUPERVISING_MANAGER`**: Operational staff account. Authenticated via email/password + optional TOTP 2FA. Authorized to perform product CRUD, toggle stock statuses, triage quotations, update internal notes, view assigned inquiries, and consume live SSE notifications.
- **`SUPER_ADMIN`**: Executive administrator. Inherits all manager privileges plus complete control over staff accounts (`/api/v1/managers`), store settings (`/api/v1/settings`), quote assignment (`/api/v1/quotes/:id/assign`), quote deletion, and immutable security audit logs (`/api/v1/audit-logs`).

### 1.5 Functional Capability Matrix
| Domain Module | Primary Capabilities | Target Actor |
|---|---|---|
| `auth` | Multi-factor authentication, anti-theft refresh token rotation, device fingerprinting, session revocation | Staff / Admin |
| `products` | Rich surgical catalog, specs JSON, compliance certifications, stock toggling, slug resolution | Public & Staff |
| `categories` | Product categorization, display ordering, hierarchy counts | Public & Staff |
| `specialties` | Medical specialty taxonomy (Orthopedics, Gynecology, Laparoscopy, etc.) | Public & Staff |
| `quotes` | In-flight idempotency locks, quote reference generation, point-in-time item snapshots, PDF generation | Public & Staff |
| `notifications`| In-app notification persistence, unread counters, real-time SSE push distribution | Staff / Admin |
| `managers` | Staff onboarding, activation/deactivation, credential management | Super-Admin |
| `audit` | Comprehensive administrative and security audit trail inspection | Super-Admin |
| `settings` | Official corporate metadata, target WhatsApp sales desk routing | Public & Super-Admin |
| `upload` | Multi-part surgical imagery ingest, memory buffering, Supabase Storage integration | Staff / Admin |
| `analytics` | High-level KPI aggregations: product totals, urgent quotes, status breakdowns | Staff / Admin |

### 1.6 Technology Stack & Dependency Catalog

```
                                  [ RUNTIME PLATFORM ]
                                Node.js 20+ LTS (ES Modules)
                                             │
         ┌───────────────────────────────────┼──────────────────────────────────┐
         ▼                                   ▼                                  ▼
[ WEB FRAMEWORK & HTTP ]             [ DATA & CACHE LAYER ]            [ ASYNC JOBS & WORKERS ]
- express (v4.21.2)                 - @prisma/client (v6.4.1)         - bullmq (v6.4.2)
- helmet (v8.0.0)                   - prisma (v6.4.1 CLI)             - ioredis (v6.0.0)
- cors (v2.8.5)                     - PostgreSQL (v14+ Engine)        - worker.js (Dedicated Process)
- compression (v1.8.2)              - rate-limit-redis (v4.3.1)
- hpp (v0.2.3)
- express-rate-limit (v7.5.0)
         │                                   │                                  │
         ▼                                   ▼                                  ▼
[ SECURITY & CRYPTOGRAPHY ]          [ DOCUMENTATION & UTILS ]         [ ASYNC COMMUNICATIONS ]
- jsonwebtoken (v9.0.2)             - zod (v3.24.2 Schema Validation) - resend (v6.34.1 Transactional Email)
- bcryptjs (v2.4.3)                 - pdfkit (v0.20.2 Vector PDF)     - @supabase/supabase-js (Storage)
- otplib (v13.5.0 RFC 6238 TOTP)    - nanoid (v5.0.9 References)      - winston (v3.17.0 Logging)
- qrcode (v1.5.4 Data URL)          - swagger-ui-express (v5.0.1)     - morgan (v1.10.0 Structured Log)
- multer (v2.5.0 Memory Ingest)     - swagger-jsdoc (v6.2.8)          - Server-Sent Events (Native HTTP)
```

#### Detailed Dependency Rationale
- **`express` (v4.21.2)**: Industry-standard, low-overhead HTTP routing framework. Enables precise middleware composition and non-blocking asynchronous request pipelining.
- **`@prisma/client` & `prisma` (v6.4.1)**: Type-safe Object-Relational Mapping (ORM) generating structured SQL queries for PostgreSQL. Enforces referential integrity, schema migrations, and connection pooling.
- **`ioredis` (v6.0.0)**: Production Redis client supporting reconnection strategies, atomic operations, and pub/sub channels used by BullMQ and SSE.
- **`bullmq` (v6.4.2)**: Robust NodeJS message queue system running atop Redis. Manages distributed background job scheduling, rate limiting, and exponential backoff retry cycles.
- **`zod` (v3.24.2)**: TypeScript-first schema declaration and runtime validation library. Intercepts and parses all incoming request payloads before reaching controller handlers.
- **`jsonwebtoken` (v9.0.2)**: Cryptographic signing and verification of Bearer tokens, pinned strictly to the `HS256` HMAC algorithm.
- **`otplib` (v13.5.0)** & **`qrcode` (v1.5.4)**: Time-based One-Time Password (TOTP) engine conforming to RFC 6238, paired with QR code buffer generation for Google Authenticator/Authy onboarding.
- **`bcryptjs` (v2.4.3)**: Adaptive one-way hashing function utilizing a workload factor of 10-12 salt rounds for administrative password protection.
- **`pdfkit` (v0.20.2)**: Vector graphics rendering engine generating high-resolution, multi-page PDF documents dynamically in memory without headless browser overhead.
- **`resend` (v6.34.1)**: Modern email platform SDK used for transactional communications (invitations, password resets, quote confirmations).
- **`@supabase/supabase-js` (v2.118.0)**: Object storage client providing cloud bucket persistence for surgical product photography with local filesystem fallback.
- **`winston` (v3.17.0)** & **`morgan` (v1.10.0)**: Production logging infrastructure producing structured JSON telemetry linked via correlation IDs.
- **`vitest` (v3.0.7)** & **`supertest` (v7.0.0)**: High-speed ESM-native test runner executing end-to-end integration and security test suites against the Express kernel.

### 1.7 End-to-End Execution Flow
A standard request lifecycle proceeds through the following deterministic pipeline:
1. Ingress traffic reaches the reverse proxy (Nginx, Render, or Fly.io) where TLS is terminated.
2. The proxy forwards the request with standard `X-Forwarded-For` and `X-Forwarded-Proto` headers to the Node.js HTTP server.
3. Express invokes the security middleware layer:
   - `helmet` applies OWASP security headers.
   - `cors` verifies `Origin` against configured white-lists and authorizes credentials.
   - `hpp` strips HTTP Parameter Pollution vectors.
   - `compression` checks client `Accept-Encoding` for Gzip/Deflate capability.
   - `correlationId` extracts or generates an RFC 4122 UUID v4 and binds it to `request.correlationId` and outgoing `X-Request-Id`.
   - `morgan` attaches the request boundary logger.
   - `globalRateLimiter` increments the client IP key in Redis (or in-memory fallback).
4. Express matches the route path against `/api/v1/*`.
5. Optional route-specific middlewares execute in sequence:
   - Dedicated rate limiters (e.g., `authRateLimiter`, `quoteRateLimiter`).
   - `idempotency` checks the `Idempotency-Key` header against the memory/Redis cache.
   - `requireAuth` parses and cryptographically validates the Bearer token, checking `tokenVersion` in PostgreSQL.
   - `requireRole` checks whether `request.user.role` matches the route guard.
   - `validate` passes `request.body`, `request.query`, or `request.params` through Zod schemas.
6. The controller handler extracts validated inputs, invokes business services, and manages async execution.
7. Services perform database mutations via Prisma, trigger cache invalidations, and dispatch background jobs to BullMQ.
8. The controller formats data into standardized envelopes via `successResponse` or `paginatedResponse`.
9. The global `errorHandler` catches unhandled rejections, converts them into standard error envelopes, logs telemetry with the correlation ID, and returns the response.

---

## 2. System Architecture and Design

### 2.1 Architectural Classification
The application is structured as a **Modular Monolith** operating on a **Dual-Process Model**:
- **Modular Monolith**: Code is organized into strict, domain-encapsulated vertical slices (`src/modules/*`), each containing its own routes, validation contracts, controllers, and services. Cross-module imports are constrained to clean service-level interactions.
- **Dual-Process Model**: The application decouples synchronous web-tier operations (`server.js`) from asynchronous, compute-heavy, or network-bound queue consumption (`worker.js`). Both share the same underlying codebase, Prisma client, and Redis broker.

### 2.2 Dual-Process Topology (`server.js` vs. `worker.js`)

```
                                    ┌───────────────────────┐
                                    │    REVERSE PROXY      │
                                    └───────────┬───────────┘
                                                │ HTTP / HTTPS
                                                ▼
                        ┌────────────────────────────────────────────────┐
                        │              server.js (API SERVER)            │
                        │  - Express HTTP Request Pipeline               │
                        │  - Zod Input Parsing                           │
                        │  - Immediate Database CRUD                     │
                        │  - SSE Connection Pool (clients Map)           │
                        │  - BullMQ Queue Job Producers                  │
                        │  - Slowloris Protection & Graceful Shutdown    │
                        └───────────────┬────────────────┬───────────────┘
                                        │                │
                        Prisma / SQL    │                │ ioredis / PubSub
                                        ▼                ▼
                           ┌─────────────────┐    ┌─────────────────┐
                           │   PostgreSQL    │    │      Redis      │
                           │   Database      │    │  - Cache        │
                           └─────────────────┘    │  - Pub/Sub      │
                                                  │  - BullMQ Queues│
                                                  └────────┬────────┘
                                                           │
                                                           │ Consumes Jobs
                                                           ▼
                        ┌────────────────────────────────────────────────┐
                        │              worker.js (BACKGROUND WORKER)     │
                        │  - BullMQ 'email-queue' Worker                 │
                        │  - BullMQ 'notification-queue' Worker          │
                        │  - Resend Transactional Email API Dispatch     │
                        │  - External Sales Desk Webhook Dispatch        │
                        │  - Exponential Backoff & Automatic Retries     │
                        │  - Independent Lifecycle & Resource Budget     │
                        └────────────────────────────────────────────────┘
```

#### Process Responsibilities
1. **API Web Server (`server.js`)**:
   - Boots database connections (`connectDb()`).
   - Initializes the Redis notification subscriber (`initNotificationSubscriber()`).
   - Starts the Express HTTP listener on `env.PORT`.
   - Enforces socket protection parameters:
     - `server.keepAliveTimeout = 5000` (5 seconds)
     - `server.headersTimeout = 20000` (20 seconds)
     - `server.requestTimeout = 30000` (30 seconds)
   - Coordinates graceful shutdown over a 10-second drain window on `SIGTERM` / `SIGINT`.
2. **Dedicated Background Worker (`worker.js`)**:
   - Boots independently in container or cloud worker environments (`node worker.js`).
   - Connects to PostgreSQL and loads the queue consumers from `src/queues/index.js`.
   - Consumes jobs from `email-queue` and `notification-queue` with a concurrency factor of 5 workers per queue.
   - Isolates the main web process from network jitter or outages in third-party services (Resend, Webhook endpoints).

### 2.3 Layered Request Pipeline
Within each domain module, code execution strictly follows a 4-tier layered architecture:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ 1. ROUTE DEFINITION (route.js)                                              │
│    - Binds HTTP verbs and URI patterns.                                     │
│    - Composes middleware chains: RateLimiter -> Auth -> Role -> Validate.  │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 2. SCHEMA VALIDATION (validation.js / schema.js)                            │
│    - Declares Zod schemas for body, query, and params.                      │
│    - Strips unauthorized attributes, coerces datatypes, validates regexes.  │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 3. CONTROLLER ORCHESTRATION (controller.js)                                 │
│    - Extracts validated payloads and user identity from request context.    │
│    - Calls one or more service methods.                                     │
│    - Returns standardized JSON payloads via successResponse / paginated.    │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 4. SERVICE & PERSISTENCE DOMAIN (service.js)                                │
│    - Contains pure business logic, calculations, and state transitions.     │
│    - Executes Prisma queries, transactions, and audit log generation.       │
│    - Triggers cache invalidation and dispatches BullMQ background tasks.    │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.4 State Management & Universal Caching Strategy
The system manages application state across three tiers:
1. **Persistent State**: PostgreSQL database managed via Prisma ORM schemas (`prisma/schema.prisma`).
2. **Distributed Cache & State**: Redis key-value store utilized for global rate-limiting counters (`rl:*`), cluster-wide cache invalidation, and BullMQ queue state.
3. **Resilient Local Fallback Cache (`src/config/redis.js`)**:
   - When Redis is unreachable or during unit testing, the cache layer degrades gracefully to an in-memory `Map`.
   - Bounded capacity: Maximum **500 items** (`MAX_MEMORY_CACHE_ITEMS`).
   - Eviction: Least Recently Used (LRU) key eviction on capacity saturation.
   - Cleanup: Periodic background sweeper interval (`60s`, unref'd) cleans expired TTL entries to prevent Node.js heap leaks.

### 2.5 Real-Time Event Architecture (SSE + Pub/Sub)
Administrative staff receive instant notifications on incoming RFQs without WebSocket overhead:
1. When an event occurs (e.g., a hospital submits an RFQ), `createNotification()` writes the record to PostgreSQL.
2. The service calls `broadcastNotification()`, which publishes the JSON payload to the Redis channel `elpima:notifications:broadcast`.
3. The Redis subscriber in `initNotificationSubscriber()` intercepts the message and invokes `dispatchToClients(payload)`.
4. The dispatcher iterates over the active client connection pool:
   - Connection pool is stored as `Map<string, { response, user, timer }>` in memory.
   - Filters by targeted `userId` or broadcasts globally if `userId` is null.
   - Transmits standard SSE frames: `event: notification\ndata: <JSON>\n\n`.
5. Keep-alive heartbeat frames (`event: ping\ndata: {"time": ...}\n\n`) are dispatched every 25 seconds to prevent client-side proxy timeouts.

### 2.6 Authentication, Session & Token Lineage Architecture
Security is engineered around a hybrid JWT + Stateful Refresh Token model:
- **Stateless Access Token**: Pinned strictly to `HS256`, signed with `JWT_SECRET`, valid for 10 minutes (`JWT_ACCESS_EXPIRES_IN`). Contains subject ID, email, role, and the user's `tokenVersion`.
- **Stateful Refresh Token**: 40-byte cryptographically secure random hex string. Hashed using SHA-256 before database insertion (`RefreshToken.tokenHash`).
- **Token Family Lineage**: Every refresh token belongs to a `familyId`. When rotated, the existing record is revoked, and a child token is generated.
- **Suspicious Reuse Detection**: If a revoked refresh token is presented outside the grace period, the system assumes token theft, revokes the entire `familyId` lineage, increments `User.tokenVersion`, and invalidates all active sessions globally.
- **Rotation Grace Window**: Implements a 20-second window (`JWT_ROTATION_GRACE_PERIOD_SECONDS`) where incoming concurrent refresh requests from Single Page Applications (SPAs) receive the active successor token without triggering theft alarms.
- **Client Device Fingerprinting**: Stores a SHA-256 hash of `User-Agent + Client-IP`. A mismatch during refresh prompts immediate session termination.

### 2.7 Cross-Cutting Infrastructure
- **Request Tracing**: `src/middlewares/correlationId.js` binds an `X-Request-Id` to all downstream logs and outgoing responses.
- **Centralized Error Handling**: `src/middlewares/errorHandler.js` normalizes custom `AppError`, Zod validation errors, Multer upload errors, and Prisma SQL exceptions into a uniform structure.
- **Structured Telemetry**: Morgan outputs JSON access records containing duration, status, IP, and actor ID into Winston's rotating logging stream.

### 2.8 System Architecture Diagrams

#### 2.8.1 High-Level Architecture Topology
```mermaid
flowchart TD
    Client[Browser / Mobile / Procurement Client] -->|HTTPS| Proxy[Reverse Proxy: Nginx / Cloudflare]
    Proxy -->|X-Forwarded Headers| App[Express API Server: server.js]

    subgraph AppServer [Express API Server]
        Middleware[Middlewares: Helmet, CORS, RateLimiter, Auth, Zod]
        Routes[API v1 Modules: Auth, Products, Quotes, etc.]
        SSEManager[SSE Manager & Client Pool]
        Middleware --> Routes
        Routes --> SSEManager
    end

    App --> AppServer

    AppServer -->|Prisma Client / Pooling| DB[(PostgreSQL Database)]
    AppServer -->|ioredis / Cache & PubSub| Redis[(Redis 7 Server)]
    AppServer -->|Enqueues Jobs| BullQueues[BullMQ Queues: Email & Notification]

    subgraph WorkerProcess [Dedicated Background Worker: worker.js]
        WorkerQueues[BullMQ Queue Consumers]
        WorkerQueues --> EmailHandler[Resend Transactional Email API]
        WorkerQueues --> WebhookHandler[Sales Desk External Webhooks]
    end

    BullQueues -->|Consumes Jobs| WorkerProcess
    WorkerProcess -->|Queries Models| DB
    Redis -->|Pub/Sub Message Sync| SSEManager
    SSEManager -->|text/event-stream| Client
```

#### 2.8.2 Request-Response Lifecycle
```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant Express as Express Router
    participant MW as Middleware Pipeline
    participant Ctrl as Controller
    participant Svc as Service Layer
    participant Prisma as Prisma ORM
    participant DB as PostgreSQL
    participant Redis as Redis Cache

    Client->>Express: HTTP Request (POST /api/v1/quotes)
    Express->>MW: correlationId -> rateLimiter -> idempotency
    alt Idempotency Hit
        MW-->>Client: 200 OK (Cached Body, X-Cache-Lookup: HIT-IDEMPOTENT)
    else In-Flight Conflict
        MW-->>Client: 409 Conflict (Request already processing)
    else First Execution
        MW->>MW: Zod Schema Validation
        alt Validation Failure
            MW-->>Client: 422 Unprocessable Entity (Field Errors)
        else Validation Success
            MW->>Ctrl: createQuote(request, response)
            Ctrl->>Svc: createQuote(input)
            Svc->>Prisma: findMany(products)
            Prisma->>DB: SELECT * FROM products WHERE id IN (...)
            DB-->>Prisma: Product records
            Svc->>Svc: Generate Quote Reference & WhatsApp URL
            Svc->>Prisma: create(QuoteInquiry + Items)
            Prisma->>DB: INSERT INTO quote_inquiries & items
            DB-->>Prisma: Persisted Quote
            Svc->>Redis: Publish to 'elpima:notifications:broadcast'
            Svc-->>Ctrl: Quote DTO
            Ctrl-->>Client: 201 Created (Reference, WhatsApp Link, Quote)
        end
    end
```

---

## 3. Project Structure and Code Organization

### 3.1 Annotated Directory Structure
```
elpima-api/
├── .agents/                                # AI agent governance & engineering conventions
│   └── rules/
│       └── naming-conventions.md           # Mandatory identifier naming rules
├── prisma/
│   ├── schema.prisma                       # Complete PostgreSQL schema definitions & relations
│   └── seed.js                             # Staging & production catalog seeder
├── scripts/
│   └── generate-openapi.js                 # Automated OpenAPI specification compiler
├── src/
│   ├── config/
│   │   ├── env.js                          # Zod-validated environment configuration loader
│   │   ├── prisma.js                       # Prisma Client connection pool & lifecycle management
│   │   ├── redis.js                        # Redis connection, pub/sub, & in-memory LRU fallback
│   │   └── swagger.js                      # Swagger UI Express setup & OpenAPI metadata
│   ├── constants/
│   │   └── roles.js                        # System authorization roles (SUPER_ADMIN, SUPERVISING_MANAGER)
│   ├── middlewares/
│   │   ├── auth.js                         # JWT authentication, tokenVersion validation, & RBAC guards
│   │   ├── correlationId.js                # Request tracing correlation ID middleware
│   │   ├── errorHandler.js                 # Centralized HTTP error handler & 404 catcher
│   │   ├── idempotency.js                  # In-flight concurrency lock & idempotency cache
│   │   ├── rateLimiter.js                  # Tiered Redis-backed rate limiting policies
│   │   └── validate.js                     # Generic Zod request schema validation middleware
│   ├── modules/                            # Domain-driven vertical slices
│   │   ├── analytics/                      # Executive dashboard metrics & KPI aggregation
│   │   ├── audit/                          # Administrative audit logs & forensic inspection
│   │   ├── auth/                           # Authentication, sessions, 2FA, & token rotation
│   │   ├── categories/                     # Surgical equipment category management
│   │   ├── managers/                       # Staff account administration (Super-Admin only)
│   │   ├── notifications/                  # In-app notifications & real-time SSE streaming
│   │   ├── products/                       # Surgical equipment catalog & inventory
│   │   ├── quotes/                         # Quotation engine, WhatsApp links, & PDF proformas
│   │   ├── settings/                       # Corporate contact & WhatsApp routing settings
│   │   ├── specialties/                    # Medical specialty classification taxonomy
│   │   └── upload/                         # Image upload handling (Supabase Storage / local)
│   ├── queues/
│   │   ├── email.queue.js                  # BullMQ transactional email queue & worker
│   │   ├── index.js                        # Queues entrypoint & graceful drain orchestrator
│   │   └── notification.queue.js           # BullMQ external webhook queue & worker
│   ├── routes/
│   │   ├── health.route.js                 # Unversioned container heartbeat probe (/health)
│   │   └── index.js                        # Aggregated v1 routing directory (/api/v1)
│   ├── utils/
│   │   ├── AppError.js                     # Operational error class with HTTP status & kind
│   │   ├── logger.js                       # Structured Winston logger & Morgan HTTP stream
│   │   ├── mailer.js                       # Resend email templates & dispatch logic
│   │   ├── notifications.js                # Outbound webhook notification logic
│   │   ├── pdfGenerator.js                 # Vector PDFKit proforma invoice document builder
│   │   ├── reference.js                    # Cryptographic Nanoid reference code generator
│   │   ├── response.js                     # Standardized success/pagination response helpers
│   │   └── whatsapp.js                     # WhatsApp deep link URL builder & encoder
│   └── app.js                              # Express application factory & middleware composition
├── test/                                   # Vitest automated test suites (12 comprehensive suites)
├── uploads/                                # Local filesystem image storage fallback
├── .dockerignore                           # Docker build exclusion rules
├── .env.example                            # Comprehensive environment configuration template
├── .gitignore                              # Git tracking ignore patterns
├── agent.md                                # Mandatory coding rules and style guidelines
├── docker-compose.yml                      # Local development Redis infrastructure
├── Dockerfile                              # Multi-stage optimized Alpine Linux container
├── openapi.json                            # Compiled OpenAPI 3.0 specification
├── package.json                            # Package manifest, dependencies, & npm run scripts
├── render.yaml                             # Cloud deployment blueprint for Render PaaS
├── server.js                               # API HTTP server entrypoint
├── vitest.config.js                        # Vitest configuration file
└── worker.js                               # Background queue worker process entrypoint
```

### 3.2 Critical Configuration & Bootstrap Files
- **`src/config/env.js`**: Validates `process.env` against a rigid Zod schema on boot. If any mandatory variable is missing or malformed, the process immediately logs validation errors and calls `process.exit(1)`.
- **`src/config/prisma.js`**: Instantiates a single `PrismaClient` with logging hooks and exports `connectDb()` and `disconnectDb()` for clean lifecycle management.
- **`src/config/redis.js`**: Initializes the primary Redis client with a customized retry strategy, sets `maxRetriesPerRequest: null` (required by BullMQ), and manages the 500-item in-memory LRU fallback cache.
- **`src/app.js`**: Express factory function. Configures proxy trust (`trust proxy: 1`), attaches security headers, compression, correlation tracing, JSON access logging, global rate limiting, Swagger UI, and mounts the aggregated v1 router.

### 3.3 Domain Feature Modules Decomposition
Every module under `src/modules/<module-name>/` maintains structural uniformity:
- `route.js`: Declarative route definitions linking HTTP paths to controllers via middleware chains.
- `validation.js` (or `schema.js`): Explicit Zod input validation schemas for `body`, `query`, and `params`.
- `controller.js`: Request contextualization, execution delegation, and HTTP response dispatching.
- `service.js`: Pure domain business logic, relational persistence, caching, and external events.

### 3.4 Shared Services, Utilities, and Middlewares
- **`src/middlewares/auth.js`**:
  - `requireAuth`: Verifies JWT validity, extracts subject ID, checks account active status in database, and asserts `payload.tokenVersion === user.tokenVersion`.
  - `requireRole(...roles)`: Verifies that authenticated `request.user.role` matches permitted roles.
- **`src/middlewares/idempotency.js`**: Intercepts `Idempotency-Key` headers on state-mutating requests, prevents concurrent duplicate execution (`409 Conflict`), and caches responses for 10 minutes.
- **`src/utils/pdfGenerator.js`**: Builds an A4 vector PDF proforma document with corporate branding, hospital billing info, tabular items, and terms.
- **`src/utils/whatsapp.js`**: Constructs encoded `https://wa.me/<phone>?text=...` deep links with line items, quantities, and reference numbers.

### 3.5 Codebase Navigation & Extension Blueprint
To implement a new domain feature (e.g., `suppliers`):
1. **Schema Extension**: Add model definitions to `prisma/schema.prisma` and execute `npm run db:push`.
2. **Directory Creation**: Create `src/modules/suppliers/` containing `route.js`, `validation.js`, `controller.js`, and `service.js`.
3. **Validation Definition**: Declare input contracts using Zod in `validation.js`.
4. **Service Implementation**: Write database access and business logic in `service.js`.
5. **Controller Implementation**: Handle request parameters and invoke `successResponse()` in `controller.js`.
6. **Route Registration**: Define endpoints and apply middlewares (`requireAuth`, `requireRole`, `validate`) in `route.js`.
7. **Router Mounting**: Import and mount `suppliersRouter` in `src/routes/index.js` under `v1Router.use("/suppliers", suppliersRouter)`.
8. **Automated Testing**: Create `test/suppliers.test.js` covering happy and error paths using Vitest and Supertest.

---

## 4. API Architecture and Route Documentation

### 4.1 Route Registration & Versioning Hierarchy
All operational routes are strictly versioned under the `/api/v1` namespace. Unversioned endpoints are reserved for root service discovery (`GET /`) and operational container health probes (`GET /health`).

```
HTTP Request
  │
  ├── GET / ───────────────────────────── Root Service Directory
  ├── GET /health ─────────────────────── Infrastructure Health Probe
  │
  └── /api/v1 ─────────────────────────── Version 1 Aggregated Router
        ├── /auth ─────────────────────── Authentication & Session Routes
        ├── /products ─────────────────── Surgical Catalog Routes
        ├── /categories ───────────────── Category Routes
        ├── /specialties ──────────────── Specialty Classification Routes
        ├── /quotes ───────────────────── Quotation & RFQ Engine Routes
        ├── /managers ─────────────────── Staff Administration Routes
        ├── /notifications ────────────── In-App Alert & SSE Stream Routes
        ├── /analytics ────────────────── Executive Dashboard Routes
        ├── /audit-logs ───────────────── Security Audit Log Routes
        ├── /settings ─────────────────── Store Metadata Routes
        └── /upload ───────────────────── Media Upload Routes
```

### 4.2 Standard Request & Response Envelopes
All API endpoints adhere to strict JSON response envelopes:

#### Success Response (`200 OK`, `201 Created`)
```json
{
  "success": true,
  "message": "Operation completed successfully",
  "data": { ... },
  "meta": {
    "pagination": {
      "total": 100,
      "page": 1,
      "limit": 20,
      "totalPages": 5,
      "hasNextPage": true,
      "hasPreviousPage": false
    }
  }
}
```

#### Error Response (`4xx`, `5xx`)
```json
{
  "success": false,
  "error": {
    "message": "Detailed human-readable description of error",
    "kind": "validation_error | unauthorized | forbidden | not_found | conflict | rate_limit_exceeded | server_error",
    "correlationId": "4c94e07a-d021-4d33-b1d6-8879659f81bb",
    "details": [ ... ]
  }
}
```

### 4.3 Validation Architecture (Zod Schemas)
Validation is applied declaratively via `validate(schema, target)` where `target` defaults to `"body"` (also supports `"query"` and `"params"`). Failed validations abort the pipeline and invoke `next(new AppError(422, "Request validation failed", "validation_error", formattedErrors))`.

### 4.4 Tiered Rate Limiting Policies
Rate limiting utilizes Redis via `rate-limit-redis` with automatic in-memory fallback:
1. `globalRateLimiter`: 300 requests / 15 minutes per IP.
2. `authRateLimiter`: 10 attempts / 15 minutes per IP (login, password reset, 2FA challenge).
3. `refreshTokenRateLimiter`: 120 requests / 15 minutes per IP (accommodates background SPA renewal).
4. `quoteRateLimiter`: 15 submissions / 10 minutes per IP (anti-spam RFQ protection).
5. `pdfRateLimiter`: 25 downloads / 15 minutes per IP (CPU exhaustion protection against document flooding).

---

### 4.5 Comprehensive Route Catalog

#### Module: Root & Health Probes

| HTTP Method | Endpoint | Module | Controller/Handler | Auth | Authorization | Request Parameters | Response Structure | Business Logic | Dependencies |
|---|---|---|---|---|---|---|---|---|---|
| `GET` | `/` | Root | Inline Handler | None | Public | None | `{ success, data: { name, version, status, environment, links }, message }` | Exposes service metadata and documentation links | `env` |
| `GET` | `/health` | Health | Inline Handler | None | Public | None | `{ status: "ok", service, uptimeSeconds, timestamp }` | Container health probe for Docker and Render | `process.uptime` |

#### Module: Authentication & Session Management (`/api/v1/auth`)

| HTTP Method | Endpoint | Module | Controller/Handler | Auth | Authorization | Request Parameters | Response Structure | Business Logic | Dependencies |
|---|---|---|---|---|---|---|---|---|---|
| `POST` | `/api/v1/auth/login` | Auth | `login` | None | Public (Rate-Limited: 10/15m) | **Body**: `{ email, password }` | **Direct**: `{ accessToken, refreshToken, expiresIn, user }`<br>**2FA**: `{ requires2FA: true, tempToken, expiresIn }` | Authenticates credentials; triggers 2FA challenge if active | `bcryptjs`, `prisma.user`, `jwt`, `prisma.auditLog` |
| `POST` | `/api/v1/auth/2fa/verify` | Auth | `verify2FALogin` | None | Public (Rate-Limited: 10/15m) | **Body**: `{ tempToken, code }` | `{ accessToken, refreshToken, expiresIn, user }` | Verifies 6-digit TOTP or backup code from temporary login token | `otplib`, `jwt`, `prisma.user`, `prisma.auditLog` |
| `POST` | `/api/v1/auth/refresh-token` | Auth | `refreshToken` | None | Public (Rate-Limited: 120/15m) | **Body**: `{ refreshToken }` | `{ accessToken, refreshToken, expiresIn, user }` | Rotates refresh token within family; checks grace period and device fingerprint | `crypto`, `prisma.refreshToken`, `prisma.user` |
| `POST` | `/api/v1/auth/forgot-password`| Auth | `forgotPassword` | None | Public (Rate-Limited: 10/15m) | **Body**: `{ email }` | `{ success, message }` | Generates reset token and dispatches email (constant-time anti-enumeration) | `crypto`, `prisma.user`, `email.queue` |
| `POST` | `/api/v1/auth/reset-password` | Auth | `resetPassword` | None | Public (Rate-Limited: 10/15m) | **Body**: `{ token, password }` | `{ success, message }` | Verifies reset token, updates password, increments `tokenVersion`, revokes sessions | `bcryptjs`, `prisma.user`, `prisma.refreshToken` |
| `GET` | `/api/v1/auth/me` | Auth | `getProfile` | Bearer JWT | Authenticated | None | `{ user: { id, email, fullName, role, phone, ... } }` | Retrieves current profile context | `prisma.user` |
| `PATCH` | `/api/v1/auth/me` | Auth | `updateProfile` | Bearer JWT | Authenticated | **Body**: `{ fullName?, phone? }` | `{ user }` | Updates profile name or phone | `prisma.user`, `prisma.auditLog` |
| `POST` | `/api/v1/auth/change-password`| Auth | `changePassword` | Bearer JWT | Authenticated | **Body**: `{ currentPassword, newPassword }`| `{ success, message }` | Verifies current password, updates hash, increments `tokenVersion`, revokes other sessions | `bcryptjs`, `prisma.user`, `prisma.refreshToken` |
| `POST` | `/api/v1/auth/logout` | Auth | `logout` | Bearer JWT | Authenticated | **Body**: `{ refreshToken? }` | `{ success, message }` | Revokes active refresh token record | `prisma.refreshToken` |
| `POST` | `/api/v1/auth/logout-all` | Auth | `logoutAll` | Bearer JWT | Authenticated | None | `{ success, message }` | Revokes all refresh tokens and increments user `tokenVersion` | `prisma.refreshToken`, `prisma.user` |
| `GET` | `/api/v1/auth/2fa/status` | Auth | `get2FAStatus` | Bearer JWT | Authenticated | None | `{ isTwoFactorEnabled, backupCodesRemaining }` | Returns 2FA activation state and unused backup code count | `prisma.user` |
| `POST` | `/api/v1/auth/2fa/setup` | Auth | `setup2FA` | Bearer JWT | Authenticated | None | `{ secret, uri, qrCodeUrl, backupCodes, instructions }` | Generates TOTP secret, QR code Data URL, and 8 backup codes | `otplib`, `qrcode`, `prisma.user` |
| `POST` | `/api/v1/auth/2fa/enable` | Auth | `enable2FA` | Bearer JWT | Authenticated | **Body**: `{ code }` | `{ isTwoFactorEnabled: true, message }` | Confirms initial code against temp secret and activates 2FA | `otplib`, `prisma.user`, `email.queue` |
| `POST` | `/api/v1/auth/2fa/disable` | Auth | `disable2FA` | Bearer JWT | Authenticated | **Body**: `{ password, code }` | `{ isTwoFactorEnabled: false, message }` | Verifies password and 2FA code before disabling 2FA | `bcryptjs`, `otplib`, `prisma.user`, `email.queue` |
| `POST` | `/api/v1/auth/2fa/backup-codes`| Auth | `regenerateBackupCodes`| Bearer JWT | Authenticated | **Body**: `{ password, code }` | `{ backupCodes, message }` | Replaces remaining backup codes with 8 fresh hashed codes | `bcryptjs`, `otplib`, `prisma.user` |
| `GET` | `/api/v1/auth/sessions` | Auth | `listActiveSessions` | Bearer JWT | Authenticated | None | `{ sessions: [ { id, ip, userAgent, createdAt, lastUsedAt, isCurrent } ] }` | Lists all active device sessions for current user | `prisma.refreshToken` |
| `DELETE` | `/api/v1/auth/sessions/:sessionId` | Auth | `revokeSession` | Bearer JWT | Authenticated | **Path**: `sessionId` | `{ success, message }` | Terminates a specific device session | `prisma.refreshToken` |

#### Module: Surgical Products Catalog (`/api/v1/products`)

| HTTP Method | Endpoint | Module | Controller/Handler | Auth | Authorization | Request Parameters | Response Structure | Business Logic | Dependencies |
|---|---|---|---|---|---|---|---|---|---|
| `GET` | `/api/v1/products` | Products | `listProducts` | None | Public | **Query**: `{ page?, limit?, category?, specialty?, inStock?, isFeatured?, search? }` | Paginated product DTOs | Filters products with relational joins, search vectors, and pagination | `prisma.product` |
| `GET` | `/api/v1/products/id/:id` | Products | `getProductById` | None | Public | **Path**: `id` (UUID) | `{ product }` | Retrieves product by primary key UUID | `prisma.product` |
| `GET` | `/api/v1/products/:slug/related` | Products | `getRelatedProducts` | None | Public | **Path**: `slug` | `{ products: [ ... ] }` | Finds up to 4 related products sharing category or specialty | `prisma.product` |
| `GET` | `/api/v1/products/:slug` | Products | `getProductBySlug` | None | Public | **Path**: `slug` | `{ product }` | Retrieves product by URL slug and increments `viewCount` | `prisma.product` |
| `POST` | `/api/v1/products` | Products | `createProduct` | Bearer JWT | `SUPER_ADMIN`, `SUPERVISING_MANAGER` | **Body**: `{ name, categoryId, specialtyId?, shortDescription?, description?, specifications?, compliance?, images?, inStock?, leadTime?, minOrderQuantity?, isFeatured? }` | `{ product }` (201 Created) | Generates unique slug, verifies foreign keys, creates product, logs audit | `prisma.product`, `prisma.auditLog`, `notifications.service` |
| `PUT` | `/api/v1/products/:id` | Products | `updateProduct` | Bearer JWT | `SUPER_ADMIN`, `SUPERVISING_MANAGER` | **Path**: `id`<br>**Body**: Update product payload | `{ product }` | Updates product specifications, compliance, and images | `prisma.product`, `prisma.auditLog` |
| `PATCH` | `/api/v1/products/:id/stock` | Products | `toggleStock` | Bearer JWT | `SUPER_ADMIN`, `SUPERVISING_MANAGER` | **Path**: `id`<br>**Body**: `{ inStock, leadTime? }` | `{ product }` | Fast toggle for catalog stock availability and lead-time display | `prisma.product`, `prisma.auditLog` |
| `DELETE` | `/api/v1/products/:id` | Products | `deleteProduct` | Bearer JWT | `SUPER_ADMIN` | **Path**: `id` | `{ success, message }` | Soft-deletes product by setting `isActive: false` | `prisma.product`, `prisma.auditLog` |

#### Module: Categories (`/api/v1/categories`)

| HTTP Method | Endpoint | Module | Controller/Handler | Auth | Authorization | Request Parameters | Response Structure | Business Logic | Dependencies |
|---|---|---|---|---|---|---|---|---|---|
| `GET` | `/api/v1/categories` | Categories | `listCategories` | None | Public | None | `{ categories: [ { id, name, slug, _count: { products } } ] }` | Lists all active categories ordered by `displayOrder` with product counts | `prisma.category` |
| `GET` | `/api/v1/categories/id/:id` | Categories | `getCategoryById` | None | Public | **Path**: `id` | `{ category }` | Retrieves single category by UUID | `prisma.category` |
| `GET` | `/api/v1/categories/:slug` | Categories | `getCategoryBySlug` | None | Public | **Path**: `slug` | `{ category: { ..., products: [ ... ] } }` | Retrieves category by slug including active products | `prisma.category` |
| `POST` | `/api/v1/categories` | Categories | `createCategory` | Bearer JWT | `SUPER_ADMIN`, `SUPERVISING_MANAGER` | **Body**: `{ name, description?, imageUrl?, icon?, displayOrder? }` | `{ category }` (201 Created) | Creates new category with auto-slug generation | `prisma.category`, `prisma.auditLog` |
| `PUT` | `/api/v1/categories/:id` | Categories | `updateCategory` | Bearer JWT | `SUPER_ADMIN`, `SUPERVISING_MANAGER` | **Path**: `id`<br>**Body**: `{ name?, description?, imageUrl?, icon?, displayOrder?, isActive? }` | `{ category }` | Updates category attributes | `prisma.category`, `prisma.auditLog` |
| `DELETE` | `/api/v1/categories/:id` | Categories | `deleteCategory` | Bearer JWT | `SUPER_ADMIN` | **Path**: `id` | `{ success, message }` | Deletes category; blocked (`onDelete: Restrict`) if products are attached | `prisma.category`, `prisma.auditLog` |

#### Module: Specialties (`/api/v1/specialties`)

| HTTP Method | Endpoint | Module | Controller/Handler | Auth | Authorization | Request Parameters | Response Structure | Business Logic | Dependencies |
|---|---|---|---|---|---|---|---|---|---|
| `GET` | `/api/v1/specialties` | Specialties | `listSpecialties` | None | Public | None | `{ specialties: [ { id, name, slug, _count: { products } } ] }` | Lists all medical specialties with product counts | `prisma.specialty` |
| `GET` | `/api/v1/specialties/id/:id`| Specialties | `getSpecialtyById` | None | Public | **Path**: `id` | `{ specialty }` | Retrieves specialty by UUID | `prisma.specialty` |
| `GET` | `/api/v1/specialties/:slug` | Specialties | `getSpecialtyBySlug` | None | Public | **Path**: `slug` | `{ specialty: { ..., products: [ ... ] } }` | Retrieves specialty by slug with associated products | `prisma.specialty` |
| `POST` | `/api/v1/specialties` | Specialties | `createSpecialty` | Bearer JWT | `SUPER_ADMIN`, `SUPERVISING_MANAGER` | **Body**: `{ name, description?, imageUrl? }` | `{ specialty }` (201 Created) | Creates medical specialty classification | `prisma.specialty`, `prisma.auditLog` |
| `PUT` | `/api/v1/specialties/:id` | Specialties | `updateSpecialty` | Bearer JWT | `SUPER_ADMIN`, `SUPERVISING_MANAGER` | **Path**: `id`<br>**Body**: `{ name?, description?, imageUrl? }` | `{ specialty }` | Updates medical specialty details | `prisma.specialty`, `prisma.auditLog` |
| `DELETE` | `/api/v1/specialties/:id` | Specialties | `deleteSpecialty` | Bearer JWT | `SUPER_ADMIN` | **Path**: `id` | `{ success, message }` | Deletes specialty classification | `prisma.specialty`, `prisma.auditLog` |

#### Module: Quotations & RFQ Engine (`/api/v1/quotes`)

| HTTP Method | Endpoint | Module | Controller/Handler | Auth | Authorization | Request Parameters | Response Structure | Business Logic | Dependencies |
|---|---|---|---|---|---|---|---|---|---|
| `POST` | `/api/v1/quotes` | Quotes | `createQuote` | None | Public (Rate-Limited: 15/10m, Idempotent) | **Header**: `Idempotency-Key`<br>**Body**: `{ customerName, customerPhone, customerEmail?, hospitalClinic?, location?, priority, customerNotes?, items: [ { productId, quantity, customRequirement? } ] }` | `{ reference, whatsappLink, quote }` (201 Created) | Takes point-in-time product snapshot, generates reference code, builds WhatsApp URL, enqueues alert & email | `prisma.quoteInquiry`, `prisma.product`, `reference`, `whatsapp`, `queues`, `notifications` |
| `GET` | `/api/v1/quotes/stats/overview`| Quotes | `getQuoteStats` | Bearer JWT | `SUPER_ADMIN`, `SUPERVISING_MANAGER` | None | `{ total, byStatus: { NEW, CONTACTED, QUOTED, FULFILLED, CANCELLED }, urgentPending }` | Aggregates quote counts by status and urgent priority | `prisma.quoteInquiry` |
| `GET` | `/api/v1/quotes` | Quotes | `listQuotes` | Bearer JWT | `SUPER_ADMIN`, `SUPERVISING_MANAGER` | **Query**: `{ page?, limit?, status?, priority?, search? }` | Paginated Quote DTOs | Filters quotes by status, priority, and search terms across name, phone, hospital | `prisma.quoteInquiry` |
| `GET` | `/api/v1/quotes/:reference/pdf`| Quotes | `downloadQuotePdf` | None | Public (Rate-Limited: 25/15m) | **Path**: `reference` | Binary PDF Stream (`application/pdf`) | Generates on-the-fly vector proforma quotation PDF via PDFKit | `prisma.quoteInquiry`, `prisma.storeSetting`, `pdfGenerator` |
| `GET` | `/api/v1/quotes/:reference` | Quotes | `getQuoteByReference` | Bearer JWT | `SUPER_ADMIN`, `SUPERVISING_MANAGER` | **Path**: `reference` | `{ quote }` | Retrieves detailed quote record with item snapshots and assigned staff | `prisma.quoteInquiry` |
| `PATCH` | `/api/v1/quotes/:id/status` | Quotes | `updateQuoteStatus` | Bearer JWT | `SUPER_ADMIN`, `SUPERVISING_MANAGER` | **Path**: `id`<br>**Body**: `{ status, adminNotes? }` | `{ quote }` | Updates RFQ status and internal clinical/procurement notes | `prisma.quoteInquiry`, `prisma.auditLog` |
| `PATCH` | `/api/v1/quotes/:id/assign` | Quotes | `assignQuote` | Bearer JWT | `SUPER_ADMIN` | **Path**: `id`<br>**Body**: `{ managerId }` | `{ quote }` | Assigns quote inquiry to a Supervising Manager | `prisma.quoteInquiry`, `prisma.user`, `prisma.auditLog` |
| `DELETE` | `/api/v1/quotes/:id` | Quotes | `deleteQuote` | Bearer JWT | `SUPER_ADMIN` | **Path**: `id` | `{ success, message }` | Deletes quote inquiry and cascades item snapshots | `prisma.quoteInquiry`, `prisma.auditLog` |

#### Module: Staff Administration (`/api/v1/managers`)

| HTTP Method | Endpoint | Module | Controller/Handler | Auth | Authorization | Request Parameters | Response Structure | Business Logic | Dependencies |
|---|---|---|---|---|---|---|---|---|---|
| `GET` | `/api/v1/managers` | Managers | `listManagers` | Bearer JWT | `SUPER_ADMIN` | None | `{ managers: [ { id, fullName, email, phone, role, isActive, lastLoginAt, _count: { assignedQuotes } } ] }` | Lists all staff accounts with assignment statistics | `prisma.user` |
| `POST` | `/api/v1/managers` | Managers | `createManager` | Bearer JWT | `SUPER_ADMIN` | **Body**: `{ fullName, email, password, phone? }` | `{ manager }` (201 Created) | Creates new Supervising Manager, hashes password, enqueues invite email | `bcryptjs`, `prisma.user`, `prisma.auditLog`, `email.queue` |
| `GET` | `/api/v1/managers/:id` | Managers | `getManagerById` | Bearer JWT | `SUPER_ADMIN` | **Path**: `id` | `{ manager }` | Retrieves single manager account details | `prisma.user` |
| `PUT` | `/api/v1/managers/:id` | Managers | `updateManager` | Bearer JWT | `SUPER_ADMIN` | **Path**: `id`<br>**Body**: `{ fullName?, email?, phone? }` | `{ manager }` | Updates staff personal details | `prisma.user`, `prisma.auditLog` |
| `PATCH` | `/api/v1/managers/:id/status`| Managers | `updateManagerStatus`| Bearer JWT | `SUPER_ADMIN` | **Path**: `id`<br>**Body**: `{ isActive }` | `{ manager }` | Activates or suspends a staff account | `prisma.user`, `prisma.auditLog` |
| `DELETE` | `/api/v1/managers/:id` | Managers | `deleteManager` | Bearer JWT | `SUPER_ADMIN` | **Path**: `id` | `{ success, message }` | Deletes manager; cascades sessions and nullifies quote assignments | `prisma.user`, `prisma.auditLog` |

#### Module: In-App Notifications & Real-Time Alerts (`/api/v1/notifications`)

| HTTP Method | Endpoint | Module | Controller/Handler | Auth | Authorization | Request Parameters | Response Structure | Business Logic | Dependencies |
|---|---|---|---|---|---|---|---|---|---|
| `GET` | `/api/v1/notifications/stream`| Notifications| `streamNotifications` | Bearer JWT (or `?token=`) | Authenticated | **Header**: `Accept: text/event-stream`<br>**Query**: `token?` | Persistent SSE Stream (`text/event-stream`) | Establishes persistent real-time push connection with heartbeat pings | `sse.js`, `ioredis` |
| `GET` | `/api/v1/notifications/unread-count`| Notifications| `getUnreadCount` | Bearer JWT | Authenticated | None | `{ unreadCount }` | Fast indexed query for navigation notification badge | `prisma.notification` |
| `GET` | `/api/v1/notifications` | Notifications| `listNotifications` | Bearer JWT | Authenticated | **Query**: `{ page?, limit?, category?, isRead? }` | `{ total, page, limit, unreadCount, notifications: [ ... ] }` | Retrieves paginated notifications with relative UI timestamps | `prisma.notification` |
| `PATCH` | `/api/v1/notifications/:id/read`| Notifications| `markNotificationRead`| Bearer JWT | Authenticated | **Path**: `id`<br>**Body**: `{ isRead? }` | `{ notification }` | Toggles read state of a specific notification | `prisma.notification` |
| `POST` | `/api/v1/notifications/mark-all-read`| Notifications| `markAllNotificationsRead`| Bearer JWT| Authenticated | **Body**: `{ category? }` | `{ updatedCount }` | Marks all active notifications as read | `prisma.notification` |

#### Module: Analytics & Executive Dashboard (`/api/v1/analytics`)

| HTTP Method | Endpoint | Module | Controller/Handler | Auth | Authorization | Request Parameters | Response Structure | Business Logic | Dependencies |
|---|---|---|---|---|---|---|---|---|---|
| `GET` | `/api/v1/analytics/dashboard`| Analytics | `getDashboardStats` | Bearer JWT | `SUPER_ADMIN`, `SUPERVISING_MANAGER` | None | `{ catalog: { totalProducts, inStock, outOfStock, ... }, quotes: { total, byStatus, urgentPending, recent }, team: { activeManagers }, audit: { recent } }` | High-level KPI aggregations for executive operations review | `prisma.product`, `prisma.quoteInquiry`, `prisma.user`, `prisma.auditLog` |

#### Module: Audit Trail & Compliance (`/api/v1/audit-logs`)

| HTTP Method | Endpoint | Module | Controller/Handler | Auth | Authorization | Request Parameters | Response Structure | Business Logic | Dependencies |
|---|---|---|---|---|---|---|---|---|---|
| `GET` | `/api/v1/audit-logs` | Audit | `listAuditLogs` | Bearer JWT | `SUPER_ADMIN` | **Query**: `{ page?, limit?, entityType?, action? }` | `{ total, page, limit, logs: [ ... ] }` | Forensic inspection of security and administrative operations | `prisma.auditLog` |
| `GET` | `/api/v1/audit-logs/:id` | Audit | `getAuditLogById` | Bearer JWT | `SUPER_ADMIN` | **Path**: `id` | `{ log: { id, actor, action, entityType, entityId, metadata, ipAddress, userAgent, createdAt } }` | Retrieves single audit record with full metadata payload | `prisma.auditLog` |

#### Module: Store Settings (`/api/v1/settings`)

| HTTP Method | Endpoint | Module | Controller/Handler | Auth | Authorization | Request Parameters | Response Structure | Business Logic | Dependencies |
|---|---|---|---|---|---|---|---|---|---|
| `GET` | `/api/v1/settings` | Settings | `getSettings` | None | Public | None | `{ settings: { whatsappNumber, companyName, companyEmail, companyPhone, companyAddress, quoteDisclaimer } }` | Provides public store metadata and target sales desk WhatsApp number | `prisma.storeSetting` |
| `PUT` | `/api/v1/settings` | Settings | `updateSettings` | Bearer JWT | `SUPER_ADMIN` | **Body**: `{ whatsappNumber?, companyName?, companyEmail?, companyPhone?, companyAddress?, quoteDisclaimer? }` | `{ settings }` | Updates legal corporate identity and sales desk phone numbers | `prisma.storeSetting` |

#### Module: Media Ingest & File Uploads (`/api/v1/upload`)

| HTTP Method | Endpoint | Module | Controller/Handler | Auth | Authorization | Request Parameters | Response Structure | Business Logic | Dependencies |
|---|---|---|---|---|---|---|---|---|---|
| `POST` | `/api/v1/upload/image` | Upload | `uploadSingleImage` | Bearer JWT | `SUPER_ADMIN`, `SUPERVISING_MANAGER` | **FormData**: `image` (File, max 5MB, JPEG/PNG/WebP) | `{ url }` (201 Created) | Uploads single image to Supabase Storage bucket with local fallback | `multer`, `upload.service`, `@supabase/supabase-js` |
| `POST` | `/api/v1/upload/images` | Upload | `uploadMultipleImages`| Bearer JWT | `SUPER_ADMIN`, `SUPERVISING_MANAGER` | **FormData**: `images` (Array of Files, max 10 files, 5MB each) | `{ urls: [ ... ] }` (201 Created) | Batch uploads up to 10 product images concurrently | `multer`, `upload.service`, `@supabase/supabase-js` |

---

## 5. Business Logic and Application Workflows

### 5.1 Public Quote / RFQ Generation & Point-in-Time Snapshotting
1. **User Action**: A hospital procurement officer selects surgical items on the catalog, enters hospital details, specifies quantities, and submits the form.
2. **Idempotency Check**: The client passes an `Idempotency-Key` header. If an identical request is in-flight, `409 Conflict` is returned; if previously completed, the cached response is replayed immediately.
3. **Database Verification**: The service queries PostgreSQL for all requested `productId`s, ensuring all products exist and are active.
4. **Point-in-Time Snapshot**: Rather than merely saving foreign keys, the service snapshots `productName` and `productSku` into `QuoteInquiryItem`. If a product is renamed, re-specified, or discontinued later, historical quotes remain legally and commercially immutable.
5. **Collision-Resistant Reference Generation**: Calls `generateQuoteReference()`, producing codes formatted as `ELP-YYYYMM-XXXXXX` (e.g., `ELP-202611-8A9C2E`). If a rare unique collision occurs (`P2002`), an automated retry loop executes up to 3 times with fresh random seeds.
6. **WhatsApp URL Synthesis**: Compiles customer identity, clinic, items, and quantities into a formatted, URI-encoded message link.
7. **Asynchronous Fan-Out**:
   - Dispatches BullMQ job to `notification-queue` for outbound sales desk webhooks.
   - Publishes an alert to Redis Pub/Sub, pushing an SSE event to active staff dashboards.
   - If `customerEmail` is present, dispatches a BullMQ job to `email-queue` to send a confirmation proforma.

### 5.2 Dynamic WhatsApp Deep Link Encoding
The helper `buildWhatsAppQuoteUrl()` formats inquiry data into clinical sales text:
```
*NEW QUOTE REQUEST — ELPIMA SURGICALS*
*Reference:* ELP-202611-8A9C2E
*From:* Dr. Amina Bello
*Facility:* National Hospital Abuja
*Location:* Abuja, FCT

*Requested Equipment / Items:*
1. *Titanium Orthopedic Bone Plate Set* [SKU: ELP-ORTH-001] — Qty: *2* _(Autoclavable titanium alloy)_
2. *Laparoscopic Curved Metzenbaum Scissors* [SKU: ELP-LAP-042] — Qty: *5*

*Special Notes:* Urgent theater expansion delivery requested.

_Sent via Elpima Surgicals Online Catalog_
```
This text is URL-encoded and appended to `https://wa.me/<DEFAULT_WHATSAPP_NUMBER>?text=...`, allowing one-click transfer to Elpima's sales desk.

### 5.3 On-the-Fly Proforma PDF Invoicing
When `/api/v1/quotes/:reference/pdf` is requested:
1. The quote and associated snapshots are retrieved alongside corporate store settings.
2. `PDFKit` initializes a streaming A4 canvas in memory (`margin: 40`).
3. Vector primitives draw the corporate header, registration numbers (RC-1849204), facility details, quote metadata, validity terms (14 days), line-item tables with alternating shaded rows, and legal disclaimers.
4. The stream pipes directly to Express `response` with `Content-Type: application/pdf` and `Content-Disposition: inline; filename="Quotation_<REF>.pdf"`.

### 5.4 Anti-Theft Refresh Token Rotation with Grace Window
```mermaid
sequenceDiagram
    autonumber
    actor SPA as Client Browser (SPA)
    participant API as Auth Service (refreshToken)
    participant DB as PostgreSQL (RefreshToken Table)

    SPA->>API: POST /api/v1/auth/refresh-token (Token A)
    API->>DB: Lookup Token A by tokenHash
    alt Token A Revoked but within 20s Grace Period
        DB-->>API: Token A (isRevoked=true, lastUsedAt < 20s ago)
        API->>DB: Find active successor token in family
        DB-->>API: Successor Token B
        API-->>SPA: Return New Access Token (Safe Concurrent SPA Handshake)
    else Token A Revoked & Outside Grace Period (Theft Detected!)
        DB-->>API: Token A (isRevoked=true, lastUsedAt > 20s ago)
        API->>DB: Invalidate ALL tokens for userId (isRevoked=true)
        API->>DB: Increment User.tokenVersion (Immediate JWT Kill)
        API->>DB: Log Audit: SUSPICIOUS_TOKEN_REUSE_DETECTED
        API-->>SPA: 401 Unauthorized (Session Terminated)
    else Token A Valid & Active
        API->>API: Verify Client Fingerprint (IP + UA Hash)
        alt Fingerprint Mismatch
            API->>DB: Invalidate familyId, Increment tokenVersion
            API-->>SPA: 401 Unauthorized (Hijack Detected)
        else Fingerprint Valid
            API->>DB: Mark Token A isRevoked=true, lastUsedAt=now()
            API->>DB: Insert Child Token B in familyId
            API-->>SPA: 200 OK (AccessToken + Token B)
        end
    end
```

---

## 6. Database Architecture and Data Flow

### 6.1 Database Engine & Connection Pool Strategy
- **Engine**: PostgreSQL 14+ hosted via Supabase / Neon / self-hosted container.
- **Connection Modes**:
  - `DATABASE_URL`: Session/Transaction pooler port (default `:6543` with PgBouncer) used for high-concurrency API request execution.
  - `DIRECT_URL`: Standard PostgreSQL direct port (`:5432`) bypassing poolers for schema migrations (`prisma db push`).

### 6.2 Entity-Relationship Diagram (ERD)
```mermaid
erDiagram
    User ||--o{ RefreshToken : "owns"
    User ||--o{ QuoteInquiry : "assigned to"
    User ||--o{ AuditLog : "initiates"
    User ||--o{ Notification : "receives"
    Category ||--o{ Product : "classifies"
    Specialty ||--o{ Product : "specializes"
    Product ||--o{ QuoteInquiryItem : "snapshotted into"
    QuoteInquiry ||--|{ QuoteInquiryItem : "contains"

    User {
        string id PK "UUID v4"
        string email UK "Normalized lowercase"
        string passwordHash "bcrypt (rounds >= 10)"
        string fullName "Full legal name"
        Role role "SUPER_ADMIN | SUPERVISING_MANAGER"
        string phone "Nullable contact number"
        boolean isActive "Default: true"
        datetime lastLoginAt "Nullable timestamp"
        boolean isTwoFactorEnabled "Default: false"
        string twoFactorSecret "Base32 TOTP secret"
        string twoFactorTempSecret "Setup challenge secret"
        string[] twoFactorBackupCodes "Hashed recovery codes"
        string passwordResetToken "Hashed one-time token"
        datetime passwordResetExpires "Token expiration"
        int tokenVersion "Global invalidation counter"
        datetime createdAt "Creation timestamp"
        datetime updatedAt "Auto-updated"
    }

    RefreshToken {
        string id PK "UUID v4"
        string tokenHash UK "SHA-256 hash"
        string familyId "Lineage tracking UUID"
        string userId FK "References User.id (CASCADE)"
        string fingerprintHash "SHA-256(IP + UserAgent)"
        datetime lastUsedAt "Rotation timestamp"
        datetime expiresAt "Rolling idle expiry (2h)"
        datetime absoluteExpiresAt "Hard session cap (8h)"
        boolean isRevoked "Revocation status"
        string createdByIp "Client IP"
        string userAgent "Client User-Agent"
    }

    Category {
        string id PK "UUID v4"
        string name UK "Clinical category name"
        string slug UK "URL slug"
        string description "Nullable description"
        string imageUrl "Nullable cover asset"
        string icon "Nullable icon identifier"
        int displayOrder "UI sort order"
        boolean isActive "Default: true"
    }

    Specialty {
        string id PK "UUID v4"
        string name UK "Medical discipline name"
        string slug UK "URL slug"
        string description "Nullable clinical description"
        string imageUrl "Nullable category imagery"
    }

    Product {
        string id PK "UUID v4"
        string name "Product title"
        string slug UK "Unique SEO slug"
        string sku UK "Nullable hospital stock code"
        string categoryId FK "References Category.id (RESTRICT)"
        string specialtyId FK "References Specialty.id (SET NULL)"
        string shortDescription "Summary"
        string description "Full Markdown specs"
        json specifications "Structured technical specs"
        string[] compliance "Array: ISO 13485, CE, NAFDAC"
        string[] images "Array of asset URLs"
        boolean inStock "Default: true"
        string leadTime "Lead-time descriptor"
        int minOrderQuantity "Default: 1"
        boolean isFeatured "Default: false"
        boolean isActive "Default: true"
        int viewCount "Default: 0"
    }

    QuoteInquiry {
        string id PK "UUID v4"
        string reference UK "Format: ELP-YYYYMM-XXXXXX"
        string customerName "Clinician / Officer name"
        string customerPhone "WhatsApp contact number"
        string customerEmail "Nullable email"
        string hospitalClinic "Facility / Institution name"
        string location "City / State / Region"
        QuoteStatus status "NEW | CONTACTED | QUOTED | FULFILLED | CANCELLED"
        Priority priority "STANDARD | URGENT"
        string customerNotes "Special clinical requirements"
        string adminNotes "Internal sales desk notes"
        string whatsappLink "Pre-formatted chat deep link"
        string assignedToId FK "References User.id (SET NULL)"
    }

    QuoteInquiryItem {
        string id PK "UUID v4"
        string quoteInquiryId FK "References QuoteInquiry.id (CASCADE)"
        string productId FK "References Product.id (RESTRICT)"
        string productName "Point-in-time product title"
        string productSku "Point-in-time SKU snapshot"
        int quantity "Default: 1"
        string customRequirement "Nullable requirements"
    }

    AuditLog {
        string id PK "UUID v4"
        string actorId FK "References User.id (SET NULL)"
        string actorRole "Role snapshot"
        string action "Action identifier"
        string entityType "Target entity"
        string entityId "Target primary key"
        json metadata "Contextual payload"
        string ipAddress "Client IP"
        string userAgent "Client User-Agent"
        datetime createdAt "Timestamp"
    }

    StoreSetting {
        string id PK "Constant: 'default'"
        string whatsappNumber "Corporate WhatsApp desk"
        string companyName "Elpima Surgicals Limited"
        string companyEmail "info@elpimasurgicals.com"
        string companyPhone "+2348118941799"
        string companyAddress "Kaduna / Lagos, Nigeria"
        string quoteDisclaimer "Quotation terms & validity"
    }

    Notification {
        string id PK "UUID v4"
        string userId FK "Nullable (null = broadcast)"
        NotificationCategory category "GENERAL | SYSTEM"
        NotificationIconType iconType "QUOTE | URGENT | PRODUCT | MANAGER | SYSTEM_DB | SYSTEM_SHIELD"
        string title "Alert header"
        string description "Alert body"
        boolean isRead "Read status"
        json metadata "Associated entity identifiers"
        datetime createdAt "Timestamp"
    }
```

### 6.3 Relational Model Specifications & Cascade Semantics
- `Category` $\rightarrow$ `Product`: `onDelete: Restrict`. A category cannot be deleted if active surgical products are associated with it.
- `Specialty` $\rightarrow$ `Product`: `onDelete: SetNull`. Removing a specialty unassigns products without destroying catalog items.
- `Product` $\rightarrow$ `QuoteInquiryItem`: `onDelete: Restrict`. Prevents deletion of products referenced in historical inquiries.
- `QuoteInquiry` $\rightarrow$ `QuoteInquiryItem`: `onDelete: Cascade`. Deleting a quote inquiry purges its associated line items cleanly.
- `User` $\rightarrow$ `RefreshToken`: `onDelete: Cascade`. Deleting a user account terminates all active authentication tokens immediately.
- `User` $\rightarrow$ `QuoteInquiry`: `onDelete: SetNull`. Removing a staff member leaves assigned quotes intact with `assignedToId = null`.

### 6.4 Indexing & Query Optimization Strategy
The schema defines composite and targeted indexes matching actual query access patterns:
- `users`: `@@index([role, isActive])` — Fast filtering of active managers.
- `refresh_tokens`: `@@index([userId, isRevoked])`, `@@index([familyId])`, `@@index([tokenHash])` — Ultra-fast O(1) session lookups and family lineage sweeps.
- `categories`: `@@index([slug, isActive])` — High-speed category catalog routing.
- `products`: `@@index([categoryId, isActive])`, `@@index([specialtyId, isActive])`, `@@index([isFeatured, isActive])`, `@@index([slug])` — Optimizes faceted storefront catalog browsing.
- `quote_inquiries`: `@@index([status, createdAt])`, `@@index([customerPhone])`, `@@index([reference])` — Fast dashboard triage and customer history queries.
- `notifications`: `@@index([userId, isRead])`, `@@index([category, isRead])`, `@@index([createdAt])` — Real-time badge counter and feed retrieval.
- `audit_logs`: `@@index([actorId])`, `@@index([entityType, entityId])`, `@@index([createdAt])` — Rapid forensic tracking.

---

## 7. Architectural Trade-offs and Engineering Decisions

### 7.1 Comprehensive Trade-Off Matrix

| Category | Engineering Decision | Reasoning | Benefits | Trade-offs | Alternatives | Justification | Limitations |
|---|---|---|---|---|---|---|---|
| **E-Commerce Architecture** | WhatsApp RFQ Engine instead of direct online payment checkout | Hospital purchases require committee review, proforma invoicing, and FX negotiation | Eliminates cart abandonment; matches real-world clinical buying patterns in Nigeria | Orders cannot be settled autonomously; requires human sales desk intervention | Stripe / Paystack automated checkout | High-value surgical sets (₦500k–₦50M) cannot be purchased via standard consumer debit cards | Sales velocity is bound by sales desk staff capacity |
| **Pricing Strategy** | Hidden public catalog pricing with dynamic quoting on request | High inflation, currency volatility (NGN/USD), and customs tariffs make static prices hazardous | Protects corporate margins; prevents competitor price scraping; enables volume tiering | Increases inquiry friction for buyers seeking quick price comparisons | Static retail pricing | Fixed pricing in volatile emerging economies leads to broken margins or rapid obsolescence | Public catalog cannot integrate into automated price comparison tools |
| **Process Execution** | Decoupled Dual-Process (`server.js` + `worker.js`) | Offloads CPU-heavy PDF generation, email dispatch, and webhooks from HTTP event loop | HTTP response latency remains sub-20ms; email outages do not crash web tier | Requires coordinating two processes/containers in deployment | Single monolithic Node.js process | Node.js single-threaded event loop degrades severely when awaiting external network timeouts | Requires Redis for job state; slight operational overhead in monitoring two services |
| **Data Persistence** | PostgreSQL via Prisma ORM | Surgical equipment distribution demands relational integrity, auditability, and ACID transactions | Strong typing, compile-time schema safety, automatic migrations, strict relational constraints | Schema migrations require deliberate planning; higher complexity than schemaless stores | MongoDB / DynamoDB / NoSQL Document Store | Relational model prevents orphaned records (e.g., quotes pointing to deleted catalog items) | Complex hierarchical JSON specs require JSON column querying |
| **Caching Layer** | Universal Cache Interface (Redis + 500-Item In-Memory LRU Fallback) | Prevents total system outage if Redis cluster restarts or network partitions occur | Graceful degradation; zero-downtime local development without mandatory Docker | In-memory cache is local to instance; multiple instances have divergent cache state if Redis down | Hard Redis requirement OR In-Memory only | Maximizes reliability; allows developers to run tests offline without Redis dependency | In-memory fallback does not share rate-limiting counters across multi-node clusters |
| **Real-Time Push** | Server-Sent Events (SSE) + Redis Pub/Sub | Dashboard notifications are strictly unidirectional (server to admin dashboard) | Operates over standard HTTP; native auto-reconnect (`EventSource`); traverses enterprise proxies | Unidirectional only; cannot receive client messages over the same stream | WebSockets (`ws` / Socket.io) | WebSockets introduce stateful connection upgrade overhead and corporate proxy blockage | If bidirectional messaging is needed in future, a WebSocket layer must be introduced |
| **Session Model** | Hashed Refresh Token Rotation with 20s Grace Period | Prevents token theft while eliminating frontend SPA race conditions | Instant revocation via `tokenVersion`; detects stolen token reuse; resilient to SPA multi-fetch | Storing refresh tokens requires database writes on token exchange | Pure Stateless JWTs OR Server-Side Redis Sessions | Pure JWTs cannot be revoked immediately; server-side sessions query database on every single request | Database writes every 10 minutes per active user during refresh |
| **Quote Integrity** | Point-in-Time Line Item Snapshotting | Catalogs evolve; equipment names, SKUs, and specifications change over years | Legal and commercial immutability; historical quotes reflect exact terms at submission | Minor data duplication (`productName`, `productSku` duplicated in quote items) | Storing only `productId` foreign key | Referencing dynamic product rows means editing a product corrupts historical quotes | If product has extensive metadata, only core fields are snapshotted |
| **Identifier Format** | Prefixed Nanoid References (`ELP-YYYYMM-XXXXXX`) | Avoids leaking business volume while remaining human-pronounceable | Cryptographically unguessable; prevents enumeration; year/month aids operational triage | Requires custom collision-retry generation logic | Auto-incrementing integers OR Standard UUID v4 | Auto-increment IDs reveal business metrics; UUIDs are impossible to speak over WhatsApp | Theoretical possibility of collision requiring retry loop |
| **Idempotency** | Memory / Redis In-Flight Concurrency Lock | Prevents accidental double-submission from flaky mobile hospital connections | Eliminates duplicate quotes without row-level database table locks | In-memory cache size is capped at 5000 keys; resets on process restart if Redis absent | PostgreSQL `SELECT FOR UPDATE` pessimistic locking | DB row locks cause transaction pooler contention and latency spikes | Idempotency keys older than 10 minutes are expired |

---

## 8. Security, Reliability, and Performance Assessment

### 8.1 Threat Modeling & Defense-in-Depth Implementation
- **Injection Attacks (SQLi & NoSQLi)**: Completely mitigated. Prisma ORM parameterizes all database queries. Raw SQL execution (`$queryRaw`) is absent from the application codebase.
- **Cross-Site Scripting (XSS)**:
  - Helmet enforces strict HTTP security headers (`X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`).
  - Dynamic user content injected into HTML transactional emails is sanitized through `escapeHtml()` in `src/utils/mailer.js`.
- **Cross-Site Request Forgery (CSRF)**: The API is stateless with respect to cookies; authentication relies exclusively on `Authorization: Bearer <JWT>` headers, neutralizing browser-driven CSRF vectors.
- **HTTP Parameter Pollution (HPP)**: Mitigated globally via the `hpp()` middleware in `src/app.js`.
- **Timing & Enumeration Attacks**:
  - `login` and `forgotPassword` use constant-time operations. If an email is not found, `bcrypt.compare` executes against a dummy hash (`DUMMY_BCRYPT_HASH`) to ensure identical server latency.
- **Broken Object-Level Authorization (BOLA / IDOR)**: Protected via middleware guards. Administrative endpoints (`/api/v1/managers`, `/api/v1/audit-logs`) strictly assert `SUPER_ADMIN` role; notification reads assert `userId === request.user.id || userId === null`.

### 8.2 Cryptographic Rigor & Token Security
- JWT verification explicitly enforces `algorithms: ["HS256"]`, preventing algorithm switching attacks (e.g., `none` algorithm exploits).
- Refresh tokens utilize cryptographically secure random bytes (`crypto.randomBytes(40)`).
- TOTP secrets are generated using Base32 encoding with SHA-1 HMAC complying with RFC 6238.
- Backup recovery codes are hashed via SHA-256 before storage; verified codes are removed immediately.

### 8.3 Network & Transport Protections
- **Slowloris DoS Defense**: Node.js HTTP server sockets are configured with aggressive timeout boundaries in `server.js`:
  ```javascript
  server.keepAliveTimeout = 5000;   // 5s
  server.headersTimeout = 20000;    // 20s
  server.requestTimeout = 30000;    // 30s
  ```
- **Payload Flooding Protection**: JSON and URL-encoded body parsers are capped at `1mb`. Multer file uploads are capped at `5MB` per image and max 10 files per request.

### 8.4 Resource Bounds & Memory Management (OOM Protection)
- In-memory caches enforce hard upper bounds:
  - Cache fallback (`src/config/redis.js`): Capped at **500 items** with LRU eviction.
  - Idempotency middleware (`src/middlewares/idempotency.js`): Capped at **5000 items** with LRU eviction.
  - Periodic timers are explicitly `.unref()`'d, allowing clean process termination without hanging event loops.

### 8.5 Query Efficiency & Relational Constraints Analysis
- Catalog listing endpoints (`listProducts`, `listQuotes`, `listNotifications`) utilize strict pagination (`page`, `limit`) with upper bounds enforced by Zod (`z.coerce.number().max(100)`).
- N+1 query patterns are avoided using Prisma's `include` syntax, generating optimized SQL `JOIN`s or batched `IN (...)` queries.

---

## 9. Technical Debt and Areas for Improvement

### 9.1 Itemized Technical Debt Ledger

| Issue ID | Location | Description | Problem & Consequences | Recommended Improvement | Priority | Complexity |
|---|---|---|---|---|---|---|
| **TD-01** | `src/modules/upload/service.js` | Direct coupling to Supabase Storage SDK with synchronous local filesystem fallback | In multi-instance cloud deployments (e.g., Kubernetes, Render), files written to local `/uploads` are not shared across instances. | Refactor into an explicit Storage Provider interface (S3-compatible / Cloud Storage) with presigned client upload URLs. | High | Medium |
| **TD-02** | `src/modules/notifications/sse.js` | SSE connection tracking is stored in local process memory (`Map`) | While Redis Pub/Sub synchronizes messages across instances, SSE connection state itself is local. Terminating a single node terminates those clients without re-balancing signals. | Implement standard SSE reconnect protocol with `Last-Event-ID` header inspection and message backlog replay from Redis. | Medium | Medium |
| **TD-03** | `src/middlewares/idempotency.js` | Idempotency cache is strictly in-process memory | In a multi-instance deployment, an idempotent request hitting Instance A followed immediately by Instance B will bypass the in-flight lock. | Migrate the idempotency state store to Redis using atomic `SET NX EX` distributed locking. | High | Low |
| **TD-04** | `src/modules/quotes/service.js` | Dynamic `import()` used inside quote creation handler for queues and notifications | Dynamic ES module imports inside hot request paths introduce minor microsecond execution overhead. | Convert to standard static imports at top of file; mock dependencies cleanly in unit test harnesses. | Low | Low |
| **TD-05** | `prisma/schema.prisma` | Audit log metadata uses generic unvalidated `Json?` | Arbitrary JSON payloads in audit logs can lead to inconsistent forensic schema tracking across different audit actions. | Introduce strict Zod validation schemas for audit log metadata payloads per action type. | Low | Low |
| **TD-06** | `src/modules/products/service.js` | Full-text search uses Prisma `contains: search, mode: 'insensitive'` | Performs SQL `ILIKE '%term%'` full-table scans, which will degrade as the catalog scales past 50,000 items. | Implement PostgreSQL native `tsvector` / `tsquery` GIN full-text indexes or external search service (Typesense / Meilisearch). | Medium | High |

### 9.2 Critical & High Priority Remediation Roadmaps
1. **Distributed Idempotency (TD-03)**: Replace the local `Map` in `idempotency.js` with `redisClient.set(key, "IN_FLIGHT", "NX", "EX", 600)`. This provides instant horizontal scaling protection across multiple server instances.
2. **Cloud Storage Provider Abstraction (TD-01)**: Decouple upload logic from local disk writes. Implement presigned PUT URLs so clients upload binary buffers directly to S3 / Cloud Storage, reducing API server bandwidth and memory consumption to zero.

---

## 10. Testing and Deployment Architecture

### 10.1 Automated Testing Architecture (Vitest Suite)
The repository contains 12 automated test suites running via **Vitest**:
- `test/auth-2fa.test.js`: Verifies TOTP secret setup, QR generation, activation, verification, and backup code recovery.
- `test/auth-security.test.js`: Asserts rate-limiting behavior, brute-force throttling, and constant-time anti-enumeration.
- `test/auth-session-recovery.test.js`: Validates refresh token rotation, grace window concurrency, and stolen token reuse detection.
- `test/cache.test.js`: Tests universal cache interface, TTL expirations, and LRU eviction on in-memory fallback.
- `test/compression.test.js`: Verifies Gzip response compression on large JSON payloads.
- `test/health.test.js`: Asserts unversioned `/health` uptime probe contracts.
- `test/mailer.test.js`: Validates HTML template rendering and dynamic string escaping (`escapeHtml`).
- `test/notifications.test.js`: Tests notification creation, unread count badge indexing, and read state transitions.
- `test/pdf.test.js`: Validates PDFKit vector stream generation, bounding boxes, and metadata.
- `test/queues.test.js`: Tests BullMQ queue job creation and fallback mechanics.
- `test/validation.test.js`: Tests Zod schema rejections on malformed UUIDs, invalid emails, and out-of-bound strings.
- `test/whatsapp.test.js`: Verifies deep-link URL formatting, telephone sanitation, and message encoding.

Unit tests mock external dependencies and database models (`vi.spyOn(prisma.<model>, "<method>")`) to guarantee 100% offline test execution without external database requirements.

### 10.2 Containerization & Multi-Stage Dockerfile Specification
The container build is defined in `Dockerfile` using a hardened, multi-stage Alpine Linux pattern:

```dockerfile
# Stage 1: Build & Dependencies
FROM node:22-alpine AS deps
WORKDIR /app
RUN apk add --no-cache openssl libc6-compat
COPY package*.json ./
COPY prisma ./prisma/
RUN npm ci || npm install
RUN npx prisma generate

# Stage 2: Production Runner
FROM node:22-alpine AS runner
WORKDIR /app
RUN apk add --no-cache dumb-init openssl
ENV NODE_ENV=production PORT=5000
RUN mkdir -p /app/uploads && chown -R node:node /app
COPY --from=deps --chown=node:node /app/node_modules ./node_modules
COPY --chown=node:node package*.json ./
COPY --chown=node:node prisma ./prisma
COPY --chown=node:node server.js ./
COPY --chown=node:node openapi.json ./
COPY --chown=node:node src ./src
USER node
EXPOSE 5000
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:${PORT:-5000}/health || exit 1
ENTRYPOINT ["/usr/bin/dumb-init", "--"]
CMD ["node", "server.js"]
```

#### Container Security Highlights
- **Unprivileged Execution**: Switches to the built-in `node` user (`USER node`). Root access is strictly prohibited inside the container.
- **Signal Forwarding**: Utilizes `dumb-init` as PID 1 to ensure POSIX signals (`SIGTERM`, `SIGINT`) are forwarded correctly to Node.js for graceful shutdowns.
- **Embedded Health Probe**: Integrates a lightweight `HEALTHCHECK` probing `http://localhost:5000/health`.

### 10.3 Cloud Platform Deployment Blueprint (`render.yaml`)
The infrastructure-as-code declaration defines:
- Service Type: Docker Web Service.
- Plan: Starter, Frankfurt region (`frankfurt`).
- Health Check Path: `/health`.
- Syncs environment variables securely for database, JWT, Resend, and Supabase credentials.

---

## 11. Developer Onboarding Guide

### 11.1 Local Environment Bootstrapping
1. **Clone the Repository**:
   ```bash
   git clone https://github.com/johnakpaojonugwa/elpima-api.git
   cd elpima-api
   ```
2. **Install Node Dependencies**:
   ```bash
   npm install
   ```
3. **Configure Environment Variables**:
   ```bash
   cp .env.example .env
   ```
   Configure `.env` with a local or hosted PostgreSQL connection string (`DATABASE_URL`).
4. **Boot Local Redis (Optional via Docker Compose)**:
   ```bash
   npm run redis:up
   ```
   *Note: If Redis is not run, the API will automatically fall back to its internal in-memory cache.*

### 11.2 Database Seeding & Verification
1. **Generate Prisma Client & Synchronize Schema**:
   ```bash
   npm run db:generate
   npm run db:push
   ```
2. **Execute Database Seeder**:
   ```bash
   npm run db:seed
   ```
   Initializes store settings, surgical specialties, and catalog categories.

### 11.3 Executing Tests & Server Processes
- **Run Unit Tests**:
  ```bash
  npm test
  ```
- **Start Development Web Server**:
  ```bash
  npm run dev
  ```
  API is available at `http://localhost:5000`. Interactive Swagger UI is accessible at `http://localhost:5000/api/v1/docs`.
- **Start Background Queue Worker**:
  ```bash
  npm run worker
  ```

### 11.4 Mandatory Engineering Conventions & Static Rules
All engineers contributing to `elpima-api` must adhere to the rules defined in `agent.md`:
1. **No Single-Letter Identifiers**:
   - ❌ Never use `e`, `i`, `v`, `p`, `q`, `a`, `s`, `d`, `t`, `x`, `y`, `o`, `w`.
   - ✅ Use `event`, `itemIndex`, `error`, `currentValue`, `searchQuery`, `originItem`.
2. **No Truncated Abbreviations**:
   - ❌ Never use `req`, `res`, `err`, `cat`, `doc`, `msg`, `acc`, `opts`.
   - ✅ Use `request`, `response`, `error`, `category`, `document`, `message`, `accumulator`, `queryOptions`.
3. **Domain-Contextualized Entity Identifiers**:
   - ✅ `(product) => product.id` (never `(p) => p.id`).
   - ✅ `productId`, `quoteId`, `categoryId` instead of generic `id`.
4. **Strict HTTP Status Codes**:
   - `200 OK` (Standard success)
   - `201 Created` (Resource creation)
   - `400 Bad Request` (Malformed parameter syntax)
   - `401 Unauthorized` (Authentication required or expired)
   - `403 Forbidden` (Insufficient role permission)
   - `404 Not Found` (Resource does not exist)
   - `409 Conflict` (Unique constraint or in-flight idempotency)
   - `413 Payload Too Large` (Upload exceeds 5MB)
   - `422 Unprocessable Entity` (Zod schema validation failure)
   - `429 Too Many Requests` (Rate limit throttled)
   - `500 Internal Server Error` (Unhandled exception)

---

## 12. Executive Technical Summary

### 12.1 System Readiness Assessment
The `elpima-api` codebase represents a **high-maturity, production-ready backend system**. The software exhibits strong architectural discipline, rigorous separation of concerns, and defensive engineering practices throughout.

### 12.2 Strengths & Competitive Engineering Moats
1. **Pragmatic B2B Domain Fit**: Bypasses the pitfalls of standard consumer e-commerce by pairing dynamic RFQ snapshotting with instant WhatsApp mobile channel translation.
2. **High Security Posture**: Implements anti-theft refresh token rotation with a 20-second grace window, client device fingerprinting, instant global revocation via `tokenVersion`, and RFC 6238 TOTP 2FA.
3. **Resilient Decoupled Topology**: The dual-process model (`server.js` + `worker.js`) coupled with universal caching (Redis + LRU in-memory fallback) ensures high availability and fast response times even during third-party dependency degradation.
4. **Codebase Uniformity**: Strict enforcement of explicit naming conventions, standardized response envelopes, declarative Zod schema validation, and complete test suites across all core modules.

### 12.3 Top 5 Prioritized Engineering Focus Areas
1. **Distributed Idempotency (P1)**: Migrate `idempotency.js` from local process memory to atomic Redis locks (`SET NX EX`) to ensure cross-node concurrency safety when running multiple API containers.
2. **Cloud Storage Direct Presigned Uploads (P2)**: Shift image uploads from API server memory buffering to S3/Cloud Storage presigned PUT URLs, eliminating server bandwidth and RAM consumption during high-res catalog uploads.
3. **PostgreSQL Native Full-Text Search (P3)**: Upgrade catalog keyword search from `ILIKE` substring scans to PostgreSQL `tsvector` with GIN indexing to support rapid searching across large catalogs.
4. **SSE Connection Reconnect Backlog (P4)**: Implement client reconnect synchronization utilizing `Last-Event-ID` headers and Redis message streams to ensure administrative dashboards never miss alerts during transient network disconnects.
5. **Continuous Deployment (CI/CD) Pipeline (P5)**: Implement automated GitHub Actions running `npm test` and container builds on pull requests to ensure regressions are caught prior to production deployment.

---

*This concludes the comprehensive technical architecture specification for Elpima Surgicals Limited API.*
