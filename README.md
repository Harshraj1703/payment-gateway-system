# Payment Gateway System

A REST API for payment processing using the **Chapa Payment API**, built with **NestJS**, **PostgreSQL**, **TypeORM**, and optional **Redis**. The system supports idempotent payment creation, webhook verification, payment status tracking, and reconciliation.

## Features

* Payment initialization through Chapa
* Idempotent payment creation using `Idempotency-Key`
* PostgreSQL-based payment and transaction persistence
* Optional Redis-based idempotency locks
* Chapa payment verification
* Signed webhook handling with HMAC verification
* Payment status tracking
* Payment reconciliation and re-verification
* API key authentication for protected routes
* Database migrations using TypeORM
* Unit and end-to-end testing
* Docker support for local development

## Architecture

```text
                    ┌─────────────────┐
                    │     Client      │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │   NestJS API    │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
       ┌────────────┐ ┌─────────────┐ ┌─────────────┐
       │  Payment   │ │ PostgreSQL  │ │    Redis    │
       │  Service   │ │  Database   │ │   (Optional)│
       └─────┬──────┘ └─────────────┘ └─────────────┘
             │
             ▼
       ┌────────────┐
       │ Chapa API  │
       └─────┬──────┘
             │
             │ Webhook
             ▼
       ┌────────────┐
       │  Webhook   │
       │  Service   │
       └─────┬──────┘
             │
             ▼
       ┌──────────────┐
       │Reconciliation│
       └──────────────┘
```

## Tech Stack

* **Runtime:** Node.js
* **Framework:** NestJS 11
* **Language:** TypeScript
* **Database:** PostgreSQL
* **ORM:** TypeORM
* **Cache / Locking:** Redis with ioredis
* **Payment Provider:** Chapa REST API
* **Testing:** Jest
* **Containerization:** Docker

## Prerequisites

* Node.js 18+
* PostgreSQL database
* Chapa API credentials
* Redis (optional)

## Project Setup

Clone the repository:

```bash
git clone https://github.com/Harshraj1703/payment-gateway-system.git
cd payment-gateway-system
```

Install dependencies:

```bash
npm install
```

Create your environment file:

```bash
cp .env.example .env
```

For Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Configure the required environment variables in `.env`.

## Environment Variables

| Variable               | Description                              |
| ---------------------- | ---------------------------------------- |
| `DATABASE_URL`         | PostgreSQL connection URI                |
| `DATABASE_SSL`         | Enables/disables PostgreSQL TLS          |
| `REDIS_URL`            | Redis connection URI                     |
| `REDIS_HOST`           | Redis host                               |
| `REDIS_PORT`           | Redis port                               |
| `REDIS_USERNAME`       | Redis username                           |
| `REDIS_PASSWORD`       | Redis password                           |
| `REDIS_TLS`            | Enables Redis TLS                        |
| `REDIS_DISABLED`       | Disables Redis when set to `true`        |
| `CHAPA_BASE_URL`       | Chapa API base URL                       |
| `CHAPA_SECRET_KEY`     | Chapa API secret key                     |
| `CHAPA_WEBHOOK_SECRET` | Secret used to verify webhook signatures |
| `API_KEY`              | Optional API authentication key          |
| `NODE_ENV`             | Application environment                  |
| `PORT`                 | HTTP server port                         |

See `.env.example` for the required configuration format.

## Running the Application

### Development

```bash
npm run start:dev
```

The API runs on port `3000` by default.

### Production

Build the application:

```bash
npm run build
```

Start the production server:

```bash
npm run start:prod
```

## API Routes

Routes are available under `/api/v1` unless otherwise specified.

| Method | Endpoint                              | Description                  |
| ------ | ------------------------------------- | ---------------------------- |
| `GET`  | `/health`                             | Health check                 |
| `POST` | `/api/v1/payments`                    | Initialize a payment         |
| `GET`  | `/api/v1/payments/:txRef`             | Get payment details          |
| `POST` | `/api/v1/payments/:txRef/verify`      | Verify a payment with Chapa  |
| `GET`  | `/api/v1/reconciliation/summary`      | Get payment status summary   |
| `POST` | `/api/v1/reconciliation/run?limit=50` | Re-verify pending payments   |
| `POST` | `/webhooks/chapa`                     | Process Chapa webhook events |

## Payment Flow

```text
1. Client sends payment request
             ↓
2. Idempotency key is checked
             ↓
3. Payment record is created
             ↓
4. Request is sent to Chapa
             ↓
5. Chapa returns transaction reference
             ↓
6. Customer completes payment
             ↓
7. Chapa sends webhook
             ↓
8. Webhook signature is verified
             ↓
9. Payment status is updated
             ↓
10. Reconciliation can re-check pending payments
```

## Idempotency

Payment creation requires an `Idempotency-Key`.

This prevents the same payment request from being processed multiple times when a client retries a request because of a network failure or timeout.

Redis can be used for distributed locking, while PostgreSQL provides persistent idempotency records.

## Webhook Processing

The application exposes:

```text
POST /webhooks/chapa
```

Webhook requests are verified using the configured webhook secret before payment information is processed.

This helps prevent unauthorized requests from modifying payment state.

## Reconciliation

The reconciliation module provides a way to re-check pending payments against the Chapa API.

Available endpoints:

```text
GET  /api/v1/reconciliation/summary
POST /api/v1/reconciliation/run?limit=50
```

This can help identify cases where the local payment state and the payment provider's state become inconsistent.

## Database

The project uses PostgreSQL with TypeORM.

Main entities include:

* `Payment`
* `IdempotencyKey`
* `WebhookEvent`

Database migrations are available through TypeORM.

Run migrations:

```bash
npm run migration:run
```

Generate a migration:

```bash
npm run migration:generate
```

Revert the latest migration:

```bash
npm run migration:revert
```

## Authentication

When `API_KEY` is configured, protected routes require either:

```text
X-API-Key: <your-api-key>
```

or:

```text
Authorization: Bearer <your-api-key>
```

For local development, API key authentication can be omitted if it is not required.

## Testing

Run unit tests:

```bash
npm run test
```

Run tests in watch mode:

```bash
npm run test:watch
```

Generate test coverage:

```bash
npm run test:cov
```

Run end-to-end tests:

```bash
npm run test:e2e
```

## Docker

The project includes a `docker-compose.yml` for local development.

Start the required services with:

```bash
docker compose up -d
```

Stop the services with:

```bash
docker compose down
```

## Project Structure

```text
src/
├── chapa/              # Chapa API integration
├── common/             # Common guards and utilities
├── config/             # Application configuration
├── database/           # Database configuration, entities and migrations
├── payments/           # Payment creation and verification
├── reconciliation/     # Payment reconciliation
├── redis/              # Redis integration
├── utils/              # Utility functions
├── webhooks/           # Chapa webhook processing
└── main.ts             # Application entry point
```

## Future Improvements

* Background reconciliation workers
* Retry queues for failed payment operations
* Improved observability and structured logging
* Rate limiting
* Payment metrics and dashboards
* Additional payment providers
* Enhanced transaction monitoring

## License

This repository is maintained for learning and development purposes.
