# Zentro

**An event-driven Event Registration Platform built on a NestJS microservices architecture.**

Zentro separates authentication, event lifecycle management, ticket inventory/check-in, and email notifications into decoupled NestJS services behind a unified HTTP API Gateway. Synchronous client requests are routed over HTTP, while domain events flow asynchronously through Apache Kafka to trigger downstream workflows such as email delivery.

---

## Table of Contents

- [Key Features](#key-features)
- [Architecture Overview](#architecture-overview)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Environment Configuration](#environment-configuration)
- [Installation and Setup](#installation-and-setup)
- [API Documentation](#api-documentation)
- [Database Design](#database-design)
- [Application Workflows](#application-workflows)
- [Docker and Deployment](#docker-and-deployment)
- [Error Handling and Reliability](#error-handling-and-reliability)
- [Testing](#testing)
- [Future Improvements](#future-improvements)
- [Contribution](#contribution)
- [License](#license)

---

## Key Features

### Authentication and User Identity
- User registration with email uniqueness enforcement and `bcrypt` password hashing (10 salt rounds).
- Credential login issuing signed JWT bearer tokens (1-hour expiration).
- Protected profile retrieval (`GET /auth/profile`) backed by Passport JWT authentication.
- Kafka event emission on registration (`user.registered`) and login (`user.login`).

### Event Lifecycle Management
- Event creation (`DRAFT` initial state) with title, description, ISO 8601 date, location, capacity, and price.
- Public listing of `PUBLISHED` events and individual event lookup by UUID.
- Organizer-scoped listing (`GET /events/my-events`), updates (`PUT /events/:id`), publishing (`POST /events/:id/publish`), and cancellation (`POST /events/:id/cancel`).
- Authorization checks verifying event ownership (or `ADMIN` role at the service layer).
- Kafka event emission for `event.created`, `event.updated`, and `event.cancelled`.

### Ticketing and Venue Check-In
- Ticket purchasing against published, non-cancelled events with capacity validation against existing `CONFIRMED` ticket quantities.
- Automatic total price calculation (`event.price * quantity`) and generation of a unique 12-character uppercase hexadecimal `ticketCode`.
- Attendee endpoints to list purchased tickets joined with event metadata, inspect a ticket, and cancel eligible tickets.
- Organizer endpoints to check in attendees by `ticketCode` and list all tickets for a specific event.
- Kafka event emission for `ticket.purchased`, `ticket.cancelled`, and `ticket.checked-in`.

### Asynchronous Notifications
- Dedicated Kafka consumer in `notification-service` listening to domain events.
- HTML email dispatch via Nodemailer (configured for MailHog in local development) for welcome emails (`user.registered`) and ticket purchase confirmations (`ticket.purchased`).
- Event cancellation notice logging (`event.cancelled`).

---

## Architecture Overview

Zentro follows a **NestJS monorepo microservices architecture** (`nest-cli.json`) composed of five runnable applications (`apps/`) and three shared libraries (`libs/`).

```mermaid
flowchart LR
    Client["Client / HTTP Consumer"] -->|"HTTP :3000"| GW["api-gateway (:3000)"]

    GW -->|"HTTP :3001 (/register, /login, /profile)"| AUTH["auth-service (:3001)"]
    GW -->|"HTTP :3003 (/events)"| EVENTS["events-service (:3003)"]
    GW -->|"HTTP :3004 (/tickets)"| TICKETS["tickets-service (:3004)"]

    AUTH -->|"Drizzle ORM / pg"| PG[("PostgreSQL :5432")]
    EVENTS -->|"Drizzle ORM / pg"| PG
    TICKETS -->|"Drizzle ORM / pg"| PG

    AUTH -->|"user.registered, user.login"| KAFKA["Apache Kafka :9093"]
    EVENTS -->|"event.created, event.updated, event.cancelled"| KAFKA
    TICKETS -->|"ticket.purchased, ticket.cancelled, ticket.checked-in"| KAFKA

    KAFKA -->|"Kafka Consumer (notfications-consumer-group)"| NOTIF["notification-service (:3005)"]
    NOTIF -->|"SMTP :1025"| MAIL["MailHog / SMTP Server"]
```

### Service Responsibilities

| Service | Port | Transport | Responsibility |
| :--- | :--- | :--- | :--- |
| `api-gateway` | `3000` | HTTP (`@nestjs/platform-express`) | Public entry point; validates DTOs, verifies JWTs via `AuthGuard('jwt')`, forwards user identity headers (`x-user-id`, `x-user-role`) or `Authorization`, and proxies requests over HTTP (`@nestjs/axios`) to downstream services. |
| `auth-service` | `3001` | HTTP + Kafka Producer | Handles registration, login, JWT signing, password hashing, profile lookups, and emits `user.registered` / `user.login` events. |
| `events-service` | `3003` | HTTP + Kafka Producer | Manages event CRUD, publishing, and cancellation; enforces organizer/admin checks; emits `event.created`, `event.updated`, and `event.cancelled`. |
| `tickets-service` | `3004` | HTTP + Kafka Producer | Handles ticket purchases, capacity checks, cancellations, organizer check-ins, and event ticket queries; emits `ticket.purchased`, `ticket.cancelled`, and `ticket.checked-in`. |
| `notification-service` | `3005` | HTTP + Kafka Consumer | Exposes `GET /health` over HTTP and runs a Kafka microservice consumer (`@EventPattern`) to send emails via `EmailService` (Nodemailer). |

> **Note:** `libs/common/src/constants/services.constants.ts` and `libs/kafka/src/constants/kafka.constants.ts` also reserve identifiers and ports for `users-service` (`3002`) and `payments-service` (`3006`), along with payment/reset/push Kafka topics, though those services are not yet implemented in `apps/`.

### Inter-Service Communication

- **Synchronous (HTTP / REST):** `api-gateway` communicates with `auth-service`, `events-service`, and `tickets-service` over HTTP using `@nestjs/axios` (`firstValueFrom`). Protected gateway routes validate the JWT locally with `JwtStrategy` and pass `x-user-id` (and `x-user-role` on event routes) to downstream services, except `GET /auth/profile`, which forwards the `Authorization` bearer header directly to `auth-service`.
- **Asynchronous (Kafka):** `auth-service`, `events-service`, and `tickets-service` emit fire-and-forget domain events via NestJS `ClientKafka` (`KafkaModule.register(...)`). `notification-service` boots as a hybrid NestJS application (`app.connectMicroservice` with `Transport.KAFKA`) to consume events under consumer group `notfications-consumer-group`.

---

## Technology Stack

| Category | Technologies |
| :--- | :--- |
| **Backend & Language** | Node.js, TypeScript 6.0 (ESM, `module: nodenext`), NestJS 12 (`@nestjs/core`, `@nestjs/common`, `@nestjs/microservices`, `@nestjs/platform-express`) |
| **Authentication & Security** | `@nestjs/jwt`, `@nestjs/passport`, `passport`, `passport-jwt`, `bcrypt` |
| **Validation & Serialization** | `class-validator`, `class-transformer`, `@nestjs/mapped-types` |
| **HTTP Client** | `@nestjs/axios`, `axios`, `rxjs` |
| **Database & ORM** | PostgreSQL 16 (`postgres:16-alpine`), `pg`, Drizzle ORM (`drizzle-orm`), `drizzle-kit` |
| **Messaging & Email** | Apache Kafka (`confluentinc/cp-kafka:7.5.0`), Zookeeper (`confluentinc/cp-zookeeper:7.5.0`), `kafkajs`, Kafka UI (`provectuslabs/kafka-ui`), Nodemailer, MailHog (`mailhog/mailhog`) |
| **Caching** | Redis 7 (`redis:7-alpine`) is provisioned in `docker-compose.yaml`; application-level caching is not yet implemented in service code |
| **Build, Linting & Formatting** | `pnpm`, Nest CLI (`@nestjs/cli`), `@rspack/core`, `oxlint` (`oxlint-tsgolint`), `prettier` |
| **Testing & Observability** | Vitest 4 (`vitest`, `@vitest/coverage-v8`), `@nestjs/testing`, `supertest`, `@nestjs/observe` (dependency installed; `ObserveModule` not yet wired into `AppModule`) |

---

## Project Structure

```text
eventflow-app/
├── apps/
│   ├── api-gateway/              # HTTP gateway (port 3000), JWT strategy, proxy modules
│   │   ├── src/
│   │   │   ├── auth/             # Proxies /auth/* to auth-service
│   │   │   ├── events/           # Proxies /events/* to events-service
│   │   │   ├── tickets/          # Proxies /tickets/* to tickets-service
│   │   │   ├── app.module.ts
│   │   │   ├── jwt.startegy.ts   # Passport JWT validation strategy
│   │   │   └── main.ts
│   │   └── test/                 # Starter E2E spec
│   ├── auth-service/             # User registration, login, JWT issuing, profile (port 3001)
│   ├── events-service/           # Event CRUD, publish, cancel, organizer queries (port 3003)
│   ├── tickets-service/          # Ticket purchase, cancellation, check-in, listing (port 3004)
│   └── notification-service/     # Hybrid HTTP + Kafka consumer & Nodemailer emailer (port 3005)
├── libs/
│   ├── common/                   # Shared constants (SERVICES, SERVICE_PORTS), DTOs, interfaces, sleep util
│   ├── database/                 # Global DatabaseModule, Drizzle pg Pool setup, and table schemas
│   │   └── src/schema/           # user.ts, events.ts, tickets.ts
│   └── kafka/                    # Dynamic KafkaModule, KafkaService, and KAFKA_TOPICS constants
├── docker-compose.yaml           # Local infrastructure: Zookeeper, Kafka, Kafka UI, Postgres, Redis, MailHog
├── drizzle.config.ts             # Drizzle Kit configuration pointing to ./libs/database/src/schema
├── nest-cli.json                 # NestJS monorepo project definitions (Rspack builder)
├── package.json                  # Workspace scripts and dependencies (package name: api-gateway)
├── tsconfig.json                 # ESM/nodenext TypeScript config and @app/* path aliases
├── vitest.config.ts              # Unit test configuration (**/*.spec.ts)
└── vitest.config.e2e.ts          # E2E test configuration (**/*.e2e-spec.ts)
```

### Shared Libraries
- **`@app/common` (`libs/common`):** Defines `SERVICES` and `SERVICE_PORTS`, shared `class-validator` DTOs (`RegisterDto`, `LoginDto`, `CreateEventDto`, `UpdateEventDto`, `PurchaseTicketDto`, `CheckInTicketDto`), TypeScript response/user interfaces, and utility helpers.
- **`@app/database` (`libs/database`):** Exports a global `DatabaseModule` and `DatabaseService` wrapping a `pg.Pool` and `drizzle-orm/node-postgres` instance typed against the combined Drizzle schema (`users`, `events`, `tickets`).
- **`@app/kafka` (`libs/kafka`):** Exports `KafkaModule.register(consumerGroup?)` wrapping `@nestjs/microservices` `ClientsModule` (`Transport.KAFKA`) and `KAFKA_TOPICS` constants.

---

## Prerequisites

- **Node.js** (v20+ recommended; `@types/node` v24 is configured)
- **pnpm** (the repository uses `pnpm-lock.yaml` and `pnpm-workspace.yaml`)
- **Docker** and **Docker Compose** (for PostgreSQL, Kafka, Zookeeper, Kafka UI, Redis, and MailHog)

---

## Environment Configuration

The codebase reads environment variables directly via `process.env` with local development fallbacks. Note that `dotenv` is not loaded automatically by `main.ts`, so export variables in your shell or load `.env` when running commands (e.g., via your process manager or shell).

| Variable | Purpose | Default Fallback in Code | Used By |
| :--- | :--- | :--- | :--- |
| `DATABASE_URL` | PostgreSQL connection string for Drizzle ORM and `drizzle-kit` | `postgresql://eventflow:eventflow_password@localhost:5432/eventflow?schema=public` | `libs/database`, `drizzle.config.ts` |
| `JWT_SECRET` | Secret key used to sign and verify JWT bearer tokens | `secret` | `api-gateway`, `auth-service` |
| `KAFKA_BROKER` | Kafka bootstrap broker address | `localhost:9093` | `libs/kafka` (`auth-service`, `events-service`, `tickets-service`, `notification-service`) |
| `SMTP_HOST` | SMTP server hostname for Nodemailer | `localhost` | `notification-service` (`EmailService`) |
| `SMTP_PORT` | SMTP server port for Nodemailer | `1025` | `notification-service` (`EmailService`) |

### `.env.example` Template

```env
# PostgreSQL (matches docker-compose.yaml defaults)
DATABASE_URL=postgresql://eventflow:eventflow_password@localhost:5432/eventflow?schema=public

# Authentication (replace with a strong secret outside local development)
JWT_SECRET=replace-with-a-secure-jwt-secret

# Apache Kafka external listener exposed by docker-compose.yaml
KAFKA_BROKER=localhost:9093

# SMTP (matches MailHog container in docker-compose.yaml)
SMTP_HOST=localhost
SMTP_PORT=1025
```

---

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/jabezJesudasonJena/zentro.git
cd zentro
```

### 2. Install Dependencies

```bash
pnpm install
```

### 3. Configure Environment Variables

Create a `.env` file in the repository root using the `.env.example` template above, or export the variables in your shell session.

### 4. Start Infrastructure Dependencies

Start PostgreSQL, Zookeeper, Kafka, Kafka UI, Redis, and MailHog using Docker Compose:

```bash
docker compose up -d
```

### 5. Push Database Schema

The repository includes Drizzle schema definitions in `libs/database/src/schema/` and `drizzle.config.ts` (no pre-generated SQL migration folder is committed). Push the schema to PostgreSQL using `drizzle-kit`:

```bash
pnpm exec drizzle-kit push
```

### 6. Start the Microservices

Each NestJS application in the monorepo runs as its own process. Open separate terminals (or use a process supervisor) and start all five services in development watch mode:

```bash
# Terminal 1 - API Gateway (port 3000)
pnpm exec nest start api-gateway --watch

# Terminal 2 - Auth Service (port 3001)
pnpm exec nest start auth-service --watch

# Terminal 3 - Events Service (port 3003)
pnpm exec nest start events-service --watch

# Terminal 4 - Tickets Service (port 3004)
pnpm exec nest start tickets-service --watch

# Terminal 5 - Notification Service (port 3005 + Kafka consumer)
pnpm exec nest start notification-service --watch
```

#### Building and Running Compiled Output

`pnpm run build` compiles the default project (`api-gateway`). To build and run all services from `dist/`:

```bash
pnpm exec nest build api-gateway
pnpm exec nest build auth-service
pnpm exec nest build events-service
pnpm exec nest build tickets-service
pnpm exec nest build notification-service
```

Then run each compiled entrypoint with Node:

```bash
node dist/apps/api-gateway/main.js
node dist/apps/auth-service/main.js
node dist/apps/events-service/main.js
node dist/apps/tickets-service/main.js
node dist/apps/notification-service/main.js
```

---

## API Documentation

All client-facing endpoints are served through **`api-gateway`** at `http://localhost:3000` (with an additional health endpoint directly on `notification-service` at `http://localhost:3005/health`).

All request bodies are validated globally with `ValidationPipe({ whitelist: true, transform: true, forbidNonWhitelisted: true })` — unknown fields are rejected with `400 Bad Request`.

### Endpoint Summary

| Method | Path | Auth | Purpose |
| :--- | :--- | :--- | :--- |
| `POST` | `/auth/register` | Public | Register a new user account |
| `POST` | `/auth/login` | Public | Authenticate user and obtain JWT |
| `GET` | `/auth/profile` | Bearer JWT | Fetch authenticated user's profile |
| `GET` | `/events` | Public | List all `PUBLISHED` events |
| `GET` | `/events/my-events` | Bearer JWT | List events created by the authenticated organizer |
| `GET` | `/events/:id` | Public | Get a single event by UUID |
| `POST` | `/events` | Bearer JWT | Create a new event (`DRAFT` status) |
| `PUT` | `/events/:id` | Bearer JWT | Update an event (owner or `ADMIN`) |
| `POST` | `/events/:id/publish` | Bearer JWT | Transition an event to `PUBLISHED` |
| `POST` | `/events/:id/cancel` | Bearer JWT | Transition an event to `CANCELLED` |
| `POST` | `/tickets/purchase` | Bearer JWT | Purchase ticket(s) for a published event |
| `GET` | `/tickets/mytickets` | Bearer JWT | List tickets owned by the authenticated user |
| `GET` | `/tickets/:ticketCode` | Bearer JWT | Get ticket details by ticket UUID (see note below) |
| `POST` | `/tickets/cancel/:ticketCode` | Bearer JWT | Cancel a ticket by ticket UUID (see note below) |
| `POST` | `/tickets/checkin/:ticketCode` | Bearer JWT | Check in an attendee by 12-char `ticketCode` (event organizer) |
| `GET` | `/tickets/event/:eventId` | Bearer JWT | List all tickets for an event (event organizer) |
| `GET` | `/health` (`:3005`) | Public | Health check on `notification-service` |

---

### Auth Endpoints

#### `POST /auth/register`
Registers a new user with default role `USER` and emits a `user.registered` event.

- **Auth:** Public
- **Body (`RegisterDto`):**
  - `email` (string, valid email, required)
  - `password` (string, min length 6, required)
  - `name` (string, required)

```bash
curl -X POST http://localhost:3000/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "alice@example.com",
    "password": "password123",
    "name": "Alice"
  }'
```

**Response (`201 Created`):**
```json
{
  "message": "User registered successfully",
  "userId": "550e8400-e29b-41d4-a716-446655440000"
}
```
- Returns `409 Conflict` if the email is already registered.

---

#### `POST /auth/login`
Verifies user credentials, returns a signed JWT (`1h` expiration), and emits a `user.login` event.

- **Auth:** Public
- **Body (`LoginDto`):**
  - `email` (string, valid email, required)
  - `password` (string, required)

```bash
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "alice@example.com",
    "password": "password123"
  }'
```

**Response (`201 Created`):**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "alice@example.com",
    "name": "Alice",
    "role": "USER"
  }
}
```
- Returns `401 Unauthorized` if credentials are invalid.

---

#### `GET /auth/profile`
Retrieves the authenticated user's profile from `auth-service` by forwarding the `Authorization` header.

- **Auth:** Bearer JWT (`Authorization: Bearer <token>`)

```bash
curl http://localhost:3000/auth/profile \
  -H "Authorization: Bearer <token>"
```

**Response (`200 OK`):**
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "email": "alice@example.com",
  "name": "Alice",
  "role": "USER"
}
```

---

### Event Endpoints

#### `GET /events`
Returns all events whose `status` is `PUBLISHED`.

- **Auth:** Public

```bash
curl http://localhost:3000/events
```

**Response (`200 OK`):**
```json
[
  {
    "id": "7b9a8c10-1234-4abc-9def-0123456789ab",
    "title": "Zentro Tech Summit",
    "description": "Annual backend engineering conference",
    "date": "2026-10-15T09:00:00.000Z",
    "location": "San Francisco, CA",
    "capacity": 200,
    "price": 50,
    "status": "PUBLISHED",
    "organizerId": "550e8400-e29b-41d4-a716-446655440000",
    "createdAt": "2026-09-01T10:00:00.000Z",
    "updatedAt": "2026-09-01T10:05:00.000Z"
  }
]
```

---

#### `GET /events/my-events`
Returns all events (regardless of status) created by the authenticated user.

- **Auth:** Bearer JWT

```bash
curl http://localhost:3000/events/my-events \
  -H "Authorization: Bearer <token>"
```

**Response (`200 OK`):** Array of event objects owned by the caller.

---

#### `GET /events/:id`
Retrieves a single event by its UUID.

- **Auth:** Public
- **Path Parameters:** `id` (UUID)

```bash
curl http://localhost:3000/events/7b9a8c10-1234-4abc-9def-0123456789ab
```

**Response (`200 OK`):** Single event object (or `404 Not Found`).

---

#### `POST /events`
Creates a new event in `DRAFT` status and emits an `event.created` Kafka event.

- **Auth:** Bearer JWT
- **Body (`CreateEventDto`):**
  - `title` (string, max 255 chars, required)
  - `description` (string, optional)
  - `date` (ISO 8601 date string, required)
  - `location` (string, max 255 chars, required)
  - `capacity` (integer, min `1`, required)
  - `price` (integer, min `0`, required)

```bash
curl -X POST http://localhost:3000/events \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Zentro Tech Summit",
    "description": "Annual backend engineering conference",
    "date": "2026-10-15T09:00:00.000Z",
    "location": "San Francisco, CA",
    "capacity": 200,
    "price": 50
  }'
```

**Response (`201 Created`):** Created event object with `"status": "DRAFT"`.

---

#### `PUT /events/:id`
Updates event fields (`UpdateEventDto`, partial of `CreateEventDto`) and emits an `event.updated` Kafka event.

- **Auth:** Bearer JWT (event organizer)
- **Path Parameters:** `id` (UUID)

```bash
curl -X PUT http://localhost:3000/events/7b9a8c10-1234-4abc-9def-0123456789ab \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "capacity": 250,
    "location": "Seattle, WA"
  }'
```

**Response (`200 OK`):** Updated event object (or `403 Forbidden` if caller is not the organizer).

---

#### `POST /events/:id/publish`
Transitions an event's status to `PUBLISHED`.

- **Auth:** Bearer JWT (event organizer)
- **Path Parameters:** `id` (UUID)

```bash
curl -X POST http://localhost:3000/events/7b9a8c10-1234-4abc-9def-0123456789ab/publish \
  -H "Authorization: Bearer <token>"
```

**Response (`201 Created`):** Event object with `"status": "PUBLISHED"`.

---

#### `POST /events/:id/cancel`
Transitions an event's status to `CANCELLED` and emits an `event.cancelled` Kafka event.

- **Auth:** Bearer JWT (event organizer)
- **Path Parameters:** `id` (UUID)

```bash
curl -X POST http://localhost:3000/events/7b9a8c10-1234-4abc-9def-0123456789ab/cancel \
  -H "Authorization: Bearer <token>"
```

**Response (`201 Created`):** Event object with `"status": "CANCELLED"`.

---

### Ticket Endpoints

#### `POST /tickets/purchase`
Purchases 1 to 10 tickets for a `PUBLISHED` event if remaining capacity allows, generates a 12-character hex `ticketCode`, creates a `CONFIRMED` ticket record, and emits `ticket.purchased`.

- **Auth:** Bearer JWT
- **Body (`PurchaseTicketDto`):**
  - `eventId` (UUID v4, required)
  - `quantity` (integer, `1`–`10`, required)

```bash
curl -X POST http://localhost:3000/tickets/purchase \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "eventId": "7b9a8c10-1234-4abc-9def-0123456789ab",
    "quantity": 2
  }'
```

**Response (`201 Created`):**
```json
{
  "message": "Ticket purchased successfully",
  "ticket": {
    "id": "a1b2c3d4-e5f6-4789-abcd-0123456789ef",
    "ticketCode": "A1B2C3D4E5F6",
    "eventTitle": "Zentro Tech Summit",
    "quantity": 2,
    "status": "CONFIRMED",
    "purchasedAt": "2026-09-02T14:20:00.000Z"
  }
}
```

---

#### `GET /tickets/mytickets`
Returns all tickets purchased by the authenticated user, ordered by `purchasedAt` descending.

- **Auth:** Bearer JWT

```bash
curl http://localhost:3000/tickets/mytickets \
  -H "Authorization: Bearer <token>"
```

**Response (`200 OK`):**
```json
[
  {
    "ticketId": "a1b2c3d4-e5f6-4789-abcd-0123456789ef",
    "ticketCode": "A1B2C3D4E5F6",
    "eventTitle": "Zentro Tech Summit",
    "quantity": 2,
    "totalPrice": 100,
    "status": "CONFIRMED",
    "purchasedAt": "2026-09-02T14:20:00.000Z"
  }
]
```

---

#### `GET /tickets/:ticketCode`
Retrieves details for a single ticket owned by the authenticated user.

> **Implementation Note:** Although the route parameter is named `:ticketCode`, `tickets-service` applies `ParseUUIDPipe` to this parameter and queries `tickets.id`. Pass the ticket's **UUID (`id`)**, not its 12-character `ticketCode`.

- **Auth:** Bearer JWT
- **Path Parameters:** `ticketCode` (Ticket UUID)

```bash
curl http://localhost:3000/tickets/a1b2c3d4-e5f6-4789-abcd-0123456789ef \
  -H "Authorization: Bearer <token>"
```

**Response (`200 OK`):**
```json
{
  "ticketId": "a1b2c3d4-e5f6-4789-abcd-0123456789ef",
  "ticketCode": "A1B2C3D4E5F6",
  "userId": "550e8400-e29b-41d4-a716-446655440000",
  "eventId": "7b9a8c10-1234-4abc-9def-0123456789ab",
  "eventTitle": "Zentro Tech Summit",
  "quantity": 2,
  "totalPrice": 100,
  "status": "CONFIRMED",
  "purchasedAt": "2026-09-02T14:20:00.000Z"
}
```

---

#### `POST /tickets/cancel/:ticketCode`
Cancels a ticket owned by the authenticated user (if not already `CANCELLED` or `CHECKED_IN`) and emits `ticket.cancelled`.

> **Implementation Note:** Like `GET /tickets/:ticketCode`, `tickets-service` applies `ParseUUIDPipe` and matches against `tickets.id`. Pass the ticket's **UUID (`id`)**.

- **Auth:** Bearer JWT
- **Path Parameters:** `ticketCode` (Ticket UUID)

```bash
curl -X POST http://localhost:3000/tickets/cancel/a1b2c3d4-e5f6-4789-abcd-0123456789ef \
  -H "Authorization: Bearer <token>"
```

**Response (`201 Created`):**
```json
{
  "message": "Ticket cancelled successfully"
}
```

---

#### `POST /tickets/checkin/:ticketCode`
Marks a `CONFIRMED` ticket as `CHECKED_IN` and emits `ticket.checked-in`. Only the organizer of the associated event is authorized.

- **Auth:** Bearer JWT (event organizer)
- **Path Parameters:** `ticketCode` (12-character hex `ticketCode`, e.g., `A1B2C3D4E5F6`)

```bash
curl -X POST http://localhost:3000/tickets/checkin/A1B2C3D4E5F6 \
  -H "Authorization: Bearer <organizer-token>"
```

**Response (`201 Created`):**
```json
{
  "message": "Ticket checked in successfully",
  "ticket": {
    "id": "a1b2c3d4-e5f6-4789-abcd-0123456789ef",
    "ticketCode": "A1B2C3D4E5F6",
    "quantity": 2,
    "status": "CHECKED_IN",
    "checkedInAt": "2026-10-15T08:45:00.000Z"
  }
}
```

---

#### `GET /tickets/event/:eventId`
Lists all tickets belonging to an event. Only the organizer of the event is authorized.

- **Auth:** Bearer JWT (event organizer)
- **Path Parameters:** `eventId` (UUID)

```bash
curl http://localhost:3000/tickets/event/7b9a8c10-1234-4abc-9def-0123456789ab \
  -H "Authorization: Bearer <organizer-token>"
```

**Response (`200 OK`):** Array of `tickets` records for the specified event.

---

### Notification Service Health Endpoint

Exposed directly by `notification-service` on port `3005` (not proxied through `api-gateway`):

```bash
curl http://localhost:3005/health
```

**Response (`200 OK`):**
```json
{
  "status": "ok",
  "service": "notfication-service"
}
```

---

## Database Design

Zentro uses a shared **PostgreSQL 16** database accessed via **Drizzle ORM** (`libs/database/src/schema/`).

### Schema Overview

- **`users`**: Stores registered accounts (`USER`, `ORGANIZER`, `ADMIN` enum), unique email addresses, and `bcrypt`-hashed passwords.
- **`events`**: Stores event details, capacity, integer price, status (`DRAFT`, `PUBLISHED`, `CANCELLED` enum), and foreign key `organizerId -> users.id`.
- **`tickets`**: Stores purchases linking `eventId -> events.id` and `userId -> users.id`, along with `quantity`, `total_price`, `status` (`PENDING`, `CONFIRMED`, `CHECKED_IN`, `CANCELLED` enum), and a unique 20-char max `ticket_code`.

```mermaid
erDiagram
    USERS {
        uuid id PK
        varchar email UK
        varchar password
        varchar name
        role_enum role "USER | ORGANIZER | ADMIN"
        timestamp createdAt
        timestamp updatedAt
    }

    EVENTS {
        uuid id PK
        varchar title
        text description
        timestamp date
        varchar location
        integer capacity
        integer price
        event_status_enum status "DRAFT | PUBLISHED | CANCELLED"
        uuid organizerId FK
        timestamp createdAt
        timestamp updatedAt
    }

    TICKETS {
        uuid id PK
        uuid eventId FK
        uuid userId FK
        integer quantity
        integer total_price
        ticket_status_enum status "PENDING | CONFIRMED | CHECKED_IN | CANCELLED"
        varchar ticket_code UK
        timestamp purchased_at
        timestamp created_at
        timestamp updated_at
    }

    USERS ||--o{ EVENTS : "organizes (organizerId)"
    USERS ||--o{ TICKETS : "purchases (userId)"
    EVENTS ||--o{ TICKETS : "issued for (eventId)"
```

---

## Application Workflows

### 1. User Registration & Welcome Email

```mermaid
sequenceDiagram
    actor User
    participant GW as api-gateway (:3000)
    participant Auth as auth-service (:3001)
    participant DB as PostgreSQL
    participant Kafka as Kafka (user.registered)
    participant Notif as notification-service (:3005)
    participant SMTP as MailHog (:1025)

    User->>GW: POST /auth/register {email, password, name}
    GW->>Auth: POST /register
    Auth->>DB: Check existing email
    alt Email already exists
        Auth-->>GW: 409 Conflict
        GW-->>User: 409 Conflict
    else New user
        Auth->>Auth: bcrypt.hash(password, 10)
        Auth->>DB: INSERT INTO users
        Auth->>Kafka: emit('user.registered', {userId, email, name, timestamp})
        Auth-->>GW: 201 {message, userId}
        GW-->>User: 201 {message, userId}
        Kafka-->>Notif: @EventPattern('user.registered')
        Notif->>SMTP: Send welcome HTML email via Nodemailer
    end
```

### 2. Ticket Purchase & Confirmation Workflow

```mermaid
sequenceDiagram
    actor Attendee
    participant GW as api-gateway (:3000)
    participant Tickets as tickets-service (:3004)
    participant DB as PostgreSQL
    participant Kafka as Kafka (ticket.purchased)
    participant Notif as notification-service (:3005)
    participant SMTP as MailHog (:1025)

    Attendee->>GW: POST /tickets/purchase (Bearer JWT, {eventId, quantity})
    GW->>GW: Verify JWT & extract userId
    GW->>Tickets: POST /purchase (x-user-id: userId)
    Tickets->>DB: SELECT event by eventId
    Tickets->>Tickets: Verify event exists & status == PUBLISHED
    Tickets->>DB: SUM(quantity) FROM tickets WHERE eventId AND status = CONFIRMED
    alt Insufficient remaining capacity
        Tickets-->>GW: 400 Bad Request
        GW-->>Attendee: 400 Bad Request
    else Capacity available
        Tickets->>Tickets: Compute totalPrice & generate 12-char hex ticketCode
        Tickets->>DB: INSERT INTO tickets (status = CONFIRMED)
        Tickets->>Kafka: emit('ticket.purchased', {id, ticketCode, eventTitle, ...})
        Tickets-->>GW: 201 {message, ticket}
        GW-->>Attendee: 201 {message, ticket}
        Kafka-->>Notif: @EventPattern('ticket.purchased')
        Notif->>SMTP: Send purchase confirmation HTML email
    end
```

### 3. Event Creation, Publishing, and Venue Check-In

1. **Create & Publish Event:** An authenticated organizer sends `POST /events` (`status` starts as `DRAFT`, emitting `event.created`), then calls `POST /events/:id/publish` to make the event visible on `GET /events` and open for ticket purchases.
2. **Attendee Check-In:** At the event, the organizer calls `POST /tickets/checkin/:ticketCode` with their JWT. `tickets-service` verifies the ticket exists, is neither `CANCELLED` nor already `CHECKED_IN`, confirms `event.organizerId === callerUserId`, updates `status` to `CHECKED_IN`, and emits `ticket.checked-in` to Kafka.

---

## Docker and Deployment

`docker-compose.yaml` provisions all local backing infrastructure services (application services themselves do not have `Dockerfile`s yet and run via Node/Nest CLI):

| Container Name | Image | Exposed Ports | Purpose |
| :--- | :--- | :--- | :--- |
| `eventflow-zookeeper` | `confluentinc/cp-zookeeper:7.5.0` | `2181` | Kafka broker coordination |
| `eventflow-kafka` | `confluentinc/cp-kafka:7.5.0` | `9093` (host), `29092` (internal) | Event streaming broker (`PLAINTEXT_HOST://localhost:9093`) |
| `eventflow-kafka-ui` | `provectuslabs/kafka-ui:latest` | `8080` | Web UI for inspecting Kafka topics, messages, and consumer groups (`http://localhost:8080`) |
| `eventflow-postgres` | `postgres:16-alpine` | `5432` | Primary relational database (`user: eventflow`, `db: eventflow`) |
| `eventflow-redis` | `redis:7-alpine` | `6379` | Redis instance (provisioned for future caching/state needs) |
| `eventflow-mailhog` | `mailhog/mailhog:latest` | `1025` (SMTP), `8025` (Web UI) | Local SMTP catch-all server and email viewer (`http://localhost:8025`) |

Useful Docker Compose commands:

```bash
# Start all infrastructure containers in detached mode
docker compose up -d

# Check container status
docker compose ps

# View logs (e.g., Kafka)
docker compose logs -f kafka

# Stop containers (preserving named volumes)
docker compose down
```

---

## Error Handling and Reliability

### Implemented Mechanisms
- **Input Validation:** Every HTTP service (`api-gateway`, `auth-service`, `events-service`, `tickets-service`) configures a global `ValidationPipe` (`whitelist: true`, `transform: true`, `forbidNonWhitelisted: true`) alongside `class-validator` DTOs and `ParseUUIDPipe` on UUID route parameters.
- **Structured HTTP Exceptions:** Services throw standard NestJS HTTP exceptions (`ConflictException`, `UnauthorizedException`, `NotFoundException`, `ForbiddenException`, `BadRequestException`). `api-gateway` catches downstream Axios errors in `handleError()` and rethrows them as `HttpException` preserving the downstream status code and payload (defaulting to `500 Internal server error` when no response object is present).
- **Resource Lifecycle:** `DatabaseService` closes its PostgreSQL `pg.Pool` cleanly in `onModuleDestroy()`. Producer services (`auth-service`, `events-service`, `tickets-service`) establish their Kafka connections on `onModuleInit()`.
- **Email Delivery Isolation:** `EmailService.sendEmail()` wraps `transporter.sendMail` in a `try/catch` block and logs failures via NestJS `Logger` so email transport errors do not crash the consumer.
- **Health Check:** `notification-service` exposes `GET /health` on port `3005`.

### Current Limitations
- Inter-service HTTP calls in `api-gateway` do not configure request timeouts, retries, or circuit breakers.
- Ticket capacity checking (`SUM` query) and ticket insertion in `tickets-service` are not wrapped in a database transaction or row-level lock.
- Kafka consumption has no dead-letter queue (DLQ) or retry policy configured.
- Only `notification-service` exposes a `/health` endpoint; the other four HTTP services do not yet implement health checks.

---

## Testing

The repository is configured with **Vitest** (`vitest.config.ts` for unit specs `**/*.spec.ts` and `vitest.config.e2e.ts` for `**/*.e2e-spec.ts`), `@nestjs/testing`, and `supertest`.

### Running Tests and Checks

```bash
# Run unit tests
pnpm test

# Run unit tests in watch mode
pnpm run test:watch

# Run unit tests with V8 coverage report
pnpm run test:cov

# Run unit tests with debugger attached
pnpm run test:debug

# Run E2E tests
pnpm run test:e2e

# Run type-aware linting (oxlint)
pnpm run lint

# Format TypeScript files (prettier)
pnpm run format
```

### Current Test Coverage State
- `apps/auth-service/src/auth-service.service.spec.ts` contains unit tests covering `register`, `login`, `getProfile`, and `onModuleInit` with mocked `DatabaseService`, `ClientKafka`, `JwtService`, and `bcrypt`.
- Other `*.spec.ts` and `*.e2e-spec.ts` files across `apps/` and `libs/` are currently NestJS starter/scaffold test files.

---

## Future Improvements

Based on the current implementation, the following enhancements are natural next steps:

1. **Transactional Ticket Inventory:** Wrap the capacity check and ticket insert in `TicketsServiceService.pruchaseTicket` inside a PostgreSQL transaction (`db.transaction`) with row-level locking on the target event to prevent overselling under concurrent requests.
2. **Align Ticket Lookup & Cancellation Identifiers:** Update `TicketsServiceController` (`@Get(':ticketCode')` and `@Post('cancel/:ticketCode')`) so route behavior matches the parameter name (`ticketCode` vs `ParseUUIDPipe` querying `tickets.id`).
3. **Complete Notification Payloads:** Include the buyer's `email` in `ticket.purchased` (currently falls back to `'user@example.com'` in `NotificationServiceService`) and implement actual attendee/organizer email dispatch in `sendEventCancellationEmail`.
4. **Propagate User Roles in JWTs:** Include `role` in the JWT payload signed by `auth-service` and extracted by `api-gateway`'s `JwtStrategy`, so `x-user-role` is populated instead of `undefined` when `events-service` checks `userRole !== 'ADMIN'`.
5. **Implement Reserved Services:** Build out `users-service` (`3002`) and `payments-service` (`3006`), which already have reserved constants in `SERVICE_PORTS` and `KAFKA_TOPICS`, and transition ticket creation from immediate `CONFIRMED` status to `PENDING` -> `CONFIRMED` upon payment completion.
6. **Leverage Redis & Observability:** Integrate the provisioned Redis 7 container (`@nestjs/cache-manager`) for event read caching and rate limiting (`@nestjs/throttler`), wire `createObserveModule` (already imported in `apps/api-gateway/src/app.module.ts`), add `/health` endpoints across all services, and configure HTTP timeouts/retries on gateway requests.
7. **Service Containerization:** Add multi-stage `Dockerfile`s and app service definitions to `docker-compose.yaml` so the entire microservice stack can run in containers alongside infrastructure dependencies.

---

## Contribution

1. Fork the repository and create a feature branch from `main` (e.g., `feat/payment-service`).
2. Follow the project's ESM convention (`.js` extensions on relative TypeScript imports) and formatting/linting rules:
   ```bash
   pnpm run format
   pnpm run lint
   pnpm test
   ```
3. Add or update unit/E2E tests for any new behavior.
4. Open a pull request with a clear description of your changes and any new environment variables or schema updates.

---

## License

No `LICENSE` file is currently present in the repository (`package.json` specifies `"license": "UNLICENSED"` and `"private": true`).
