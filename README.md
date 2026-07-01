# Distributed E-Commerce Microservices

An event-driven e-commerce backend built as a set of independently deployable microservices.
Orders flow through an asynchronous saga (Order → Allocation → Payment → Delivery), with
services communicating over RabbitMQ using the **transactional outbox** pattern to guarantee
at-least-once, exactly-processed message delivery.

> Originally built for COMP5348 *Enterprise Scale Software Architecture* (University of Sydney).
> See [`docs/Analysis_Report.pdf`](docs/Analysis_Report.pdf) for the full design & quality-attribute analysis.

## Architecture

```
                 ┌────────────────┐
 React (Vite) ── │  store-system  │ ── OrderSaga ──┐
                 │  (Spring Boot) │                │  publishes via Outbox
                 └───────┬────────┘                ▼
                         │                    ┌──────────┐
                    PostgreSQL                │ RabbitMQ │
                         │                    └────┬─────┘
                         │        ┌────────────────┼────────────────┐
                         ▼        ▼                ▼                ▼
                   bank-service  deliveryco-service  email-service
                   (payments)    (fulfilment)        (notifications)
```

| Service | Responsibility |
|---------|----------------|
| **store-system** | Core domain — orders, products, stock allocation, and the order saga orchestrator |
| **bank-service** | Processes payment requests and returns payment results |
| **deliveryco-service** | Handles delivery scheduling and tracking updates |
| **email-service** | Sends order/notification emails (non-critical path) |
| **frontend_all** | React + TypeScript storefront |

## Key Design Patterns

- **Saga orchestration** — `OrderSaga` coordinates the distributed order lifecycle; on payment
  failure it compensates by releasing stock and marking the order `PAYMENT_FAILED`.
- **Transactional outbox** — services persist `OutboxEvent` rows in the same DB transaction as
  their state change; `OutboxRelay` polls and publishes to RabbitMQ, so no event is lost if the
  broker is briefly unavailable.
- **Idempotency** — consumers (e.g. `PaymentResultListener`) check current status before acting,
  so duplicate messages never double-charge or corrupt state.
- **Pessimistic locking** — `@Lock(PESSIMISTIC_WRITE)` on `WarehouseStock` prevents race
  conditions during concurrent stock reservation.
- **Tiered architecture** — clean Controller → Service → Repository → Entity separation, with
  transaction boundaries managed at the service layer.

See [`MESSAGING_SPEC.md`](MESSAGING_SPEC.md) for the full queue/payload contract and
[`store-system/API_SPEC.md`](store-system/API_SPEC.md) for the HTTP API.

## Tech Stack

- **Backend:** Java 17, Spring Boot 3.2.5, Spring Data JPA, PostgreSQL
- **Messaging:** RabbitMQ (JSON via Jackson)
- **Frontend:** React 18, TypeScript, Vite
- **Infra:** Docker Compose

## Running Locally

**Prerequisites:** JDK 17, Docker, Node 18+

1. Start the message broker:
   ```bash
   docker compose up -d          # RabbitMQ on :5672, management UI on :15672 (admin/admin)
   ```
2. Create the database and load the schema (`version1.sql`) into a local PostgreSQL instance.
3. Start each backend service (from its own directory):
   ```bash
   ./mvnw spring-boot:run
   ```
4. Start the frontend:
   ```bash
   cd frontend_all && npm install && npm run dev
   ```

## Data Model (core relationships)

```
CustomerOrder ─ Customer      (Many-to-One)
CustomerOrder ─ Payment       (One-to-One)
CustomerOrder ─ Delivery      (One-to-One)
CustomerOrder ─ Fulfillment[] (One-to-Many)
CustomerOrder ─ OrderItem[]   (One-to-Many)
Fulfillment   ─ Warehouse     (Many-to-One)
WarehouseStock ─ Warehouse + Product (Composite Key)
```
