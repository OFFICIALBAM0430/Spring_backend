# Digital Guest Experience Platform (DGEP) — Backend

The backend API for the Digital Guest Experience Platform (DGEP), a collaborative sprint project built to support hotel operations and guest-facing booking workflows.

The service provides authentication, room discovery and availability, booking management, payment processing, guest service requests, and a booking-abandonment prediction endpoint.

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** PostgreSQL
- **Query builder and migrations:** Knex.js
- **Authentication:** JSON Web Tokens (JWT), bcryptjs
- **Validation:** Joi
- **Payments:** Paystack
- **HTTP client:** Axios
- **Logging:** Morgan

## Features

- User registration, login, email verification, and password reset flows.
- Authenticated user profile retrieval.
- Public room listing, room details, and room availability endpoints.
- Role-protected room status updates for administrators, receptionists, and service staff.
- Authenticated booking creation and customer booking history.
- Paystack payment initialization, verification, and signed webhook handling.
- Guest service request creation, queue retrieval, assignment, status updates, and history.
- Booking hold expiry job that checks for expired pending bookings every minute.
- Authenticated booking-abandonment prediction endpoint.

## Getting Started

### Prerequisites

- Node.js (use a current supported LTS release).
- PostgreSQL.
- npm.
- Paystack API credentials for payment integration.

### 1. Clone the repository

```bash
git clone https://github.com/OFFICIALBAM0430/Spring_backend.git
cd Spring_backend
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
NODE_ENV=development
PORT=5000
DATABASE_URL=postgresql://USER:PASSWORD@HOST:5432/DATABASE_NAME
JWT_SECRET=replace_with_a_long_random_secret
PAYSTACK_SECRET_KEY=your_paystack_secret_key
PAYSTACK_CALLBACK_URL=http://localhost:3000/payment/callback
```

Use your actual PostgreSQL connection string and Paystack credentials. Keep `.env` out of version control and never publish secret keys. The callback URL should point to the payment callback page used by the client application.

### 4. Run database migrations

The Knex configuration reads the database connection from `DATABASE_URL`.

```bash
npm run db:migrate
```

To run the configured database seeds:

```bash
npm run db:seed
```

To roll back the latest migration batch:

```bash
npm run db:rollback
```

### 5. Start the API

Development:

```bash
npm run dev
```

Standard start:

```bash
npm start
```

The default port is `5000`, unless overridden by `PORT`.

## API Overview

All application routes are prefixed with `/api/v1`.

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/health` | API health check | Public |
| POST | `/auth/register` | Register a user | Public |
| POST | `/auth/login` | Log in | Public |
| POST | `/auth/verify-email` | Verify an email address | Public |
| POST | `/auth/resend-verification` | Resend verification | Public |
| POST | `/auth/forgot-password` | Start password reset | Public |
| POST | `/auth/reset-password` | Reset password | Public |
| GET | `/users/me` | Get the authenticated user's profile | Authenticated |
| GET | `/rooms` | List rooms | Public |
| GET | `/rooms/availability` | Check room availability | Public |
| GET | `/rooms/:id` | Get room details | Public |
| PATCH | `/rooms/:id/status` | Update room status | Authorized staff roles |
| POST | `/bookings` | Create a booking | Authenticated |
| GET | `/bookings/my-bookings` | List the user's bookings | Authenticated |
| GET | `/bookings/:id` | Get a booking | Authenticated |
| POST | `/payments/initialize` | Initialize a booking payment | Authenticated |
| POST | `/payments/verify` | Verify a payment | Authenticated |
| POST | `/payments/webhook` | Receive Paystack webhook events | Paystack signature |
| POST | `/service-requests` | Create a guest service request | Authenticated |
| GET | `/service-requests` | Retrieve the service request queue | Authenticated |
| GET | `/service-requests/mine` | List the user's service requests | Authenticated |
| GET | `/service-requests/:id` | Get a service request | Authenticated |
| GET | `/service-requests/:id/history` | Get request history | Authenticated |
| PATCH | `/service-requests/:id/assign` | Assign a service request | Authenticated |
| PATCH | `/service-requests/:id/status` | Update request status | Authenticated |
| POST | `/predictions/abandonment` | Request a booking-abandonment prediction | Authenticated |

Example health check:

```http
GET /api/v1/health
```

Successful response:

```json
{
  "success": true,
  "message": "DGEP API is running"
}
```

Protected endpoints require a valid bearer token in the request's `Authorization` header:

```http
Authorization: Bearer YOUR_JWT
```

## Payment Flow

1. An authenticated guest creates a booking.
2. The client initializes payment using the booking ID.
3. The API creates a Paystack transaction and returns its authorization URL.
4. The guest completes payment on Paystack.
5. The client can verify the transaction, and Paystack can notify the API through the webhook endpoint.
6. The API validates the transaction details before recording successful payment and confirming an eligible booking.

Paystack webhooks are validated using the `x-paystack-signature` HMAC SHA-512 signature. Configure the webhook URL in your Paystack dashboard as:

```
https://YOUR_API_HOST/api/v1/payments/webhook
```

## Booking Hold Expiry

The server starts a background job after a successful database connection. It checks pending bookings whose hold expiry time has passed and marks them as expired. The check runs at startup and then every 60 seconds.

## Project Structure

```
.
├── index.js
├── knexfile.js
├── src/
│   ├── config/          # Database, environment, and Paystack configuration
│   ├── controllers/     # Request handlers
│   ├── database/
│   │   ├── migrations/  # Knex migrations
│   │   └── seeds/       # Database seeds
│   ├── jobs/            # Background booking expiry job
│   ├── middleware/      # Authentication, validation, roles, and errors
│   ├── routes/          # Versioned API route modules
│   ├── utils/           # Shared utilities
│   └── validation/      # Joi request schemas
└── package.json
```

## Security Notes

- Store credentials and secrets in environment variables.
- Do not commit `.env` files or expose Paystack secret keys.
- Use HTTPS for deployed environments and webhook delivery.
- Keep JWT secrets strong and private.
- Payment webhooks must be sent with a valid Paystack signature.

## Project Context

DGEP was developed as a collaborative sprint project. The backend is built with a modular Express architecture, PostgreSQL persistence, and dedicated route, controller, and middleware layers.

## License

No license file is currently specified in this repository. Contact the repository owner before reusing or distributing this code.
