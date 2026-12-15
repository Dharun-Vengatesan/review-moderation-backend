# Review Moderation Platform — Backend API (FSD-04)

Standalone Express.js + MongoDB (Mongoose) backend service for the **Review Moderation Platform**.

---

## Features

- **JWT Authentication**: Protects all user and moderator endpoints using `Authorization: Bearer <token>`.
- **Role-Based Access Control (RBAC)**: Strict enforcement for `USER` and `MODERATOR` roles (`401` / `403`).
- **Duplicate Review Prevention**: Normalizes `itemName` into `itemKey` and enforces a compound unique index `{ user: 1, itemKey: 1 }` alongside a database lookup (`409 Conflict`).
- **MongoDB Persistence**: All users, reviews, and moderation decisions persist in MongoDB.

---

## Tech Stack

- Node.js, Express.js
- MongoDB, Mongoose ODM
- `jsonwebtoken`, `bcryptjs`, `helmet`, `cors`, `morgan`, `dotenv`
- Jest, Supertest, `mongodb-memory-server`

---

## API Endpoints

| Method | Endpoint | Auth / Role | Description |
| --- | --- | --- | --- |
| `GET` | `/api/health` | Public | Verifies API and MongoDB connection status |
| `POST` | `/api/auth/register` | Public | Registers a new `USER` account and returns JWT |
| `POST` | `/api/auth/login` | Public | Authenticates `USER` or `MODERATOR` and returns JWT |
| `GET` | `/api/auth/me` | JWT (`Any`) | Returns the authenticated user's profile from MongoDB |
| `POST` | `/api/reviews` | JWT (`USER`) | Submits a review (`PENDING`), rejecting duplicate `(user, itemKey)` with `409` |
| `GET` | `/api/reviews/my` | JWT (`USER`) | Lists all reviews submitted by the logged-in user |
| `GET` | `/api/moderator/reviews` | JWT (`MODERATOR`) | Lists all reviews across users (optional `?status=PENDING\|APPROVED\|REJECTED`) |
| `PATCH` | `/api/moderator/reviews/:id` | JWT (`MODERATOR`) | Approves or rejects a review (`APPROVED` / `REJECTED`) |

---

## Collections & Relationships

```mermaid
erDiagram
    USERS {
        ObjectId _id PK
        String name
        String email UK
        String passwordHash
        String role "USER | MODERATOR"
        Date createdAt
        Date updatedAt
    }

    REVIEWS {
        ObjectId _id PK
        ObjectId user FK
        String itemName
        String itemKey
        Number rating "1-5"
        String comment
        String status "PENDING | APPROVED | REJECTED"
        ObjectId moderatedBy FK
        String moderationNote
        Date createdAt
        Date updatedAt
    }

    USERS ||--o{ REVIEWS : "submits (user)"
    USERS |o--o{ REVIEWS : "moderates (moderatedBy)"
```

Compound Unique Index on `reviews`: `{ user: 1, itemKey: 1 }`.

---

## Running Locally

### 1. Configure Environment Variables

```bash
cp .env.example .env
```

Update `MONGODB_URI`, `JWT_SECRET`, `CORS_ORIGIN`, and moderator seed credentials in `.env`.

### 2. Install & Start

```bash
npm install
npm run dev
```

If no local MongoDB server is installed, run:

```bash
npm run dev:local-db
```

### 3. Run Tests

```bash
npm test
```
