# Review Moderation Platform — Backend API (FSD-04)

Standalone Express.js + MongoDB (Mongoose) backend service for the **Review Moderation Platform**, where users submit item reviews and moderators approve or reject submissions while duplicate reviews per user per item are prevented at the database layer.

---

## Live Deployment Links

- **Live Backend URL (Render)**: https://review-moderation-backend-85pr.onrender.com
- **Live Swagger Docs**: https://review-moderation-backend-85pr.onrender.com/api-docs
- **Live Health Endpoint**: https://review-moderation-backend-85pr.onrender.com/api/health
- **Live Frontend URL (Vercel)**: https://review-moderation-frontend-phi.vercel.app
- **Frontend GitHub Repo**: https://github.com/Dharun-Vengatesan/review-moderation-frontend

---

## Project Overview

- **JWT Authentication**: Protects all user and moderator endpoints using `Authorization: Bearer <token>`.
- **Role-Based Access Control (RBAC)**: Strict enforcement for `USER` and `MODERATOR` roles (`401` / `403`).
- **Duplicate Review Prevention**: Normalizes `itemName` into `itemKey` and enforces a compound unique index `{ user: 1, itemKey: 1 }` alongside a database lookup (`409 Conflict`).
- **MongoDB Persistence**: All users, reviews, and moderation decisions persist in MongoDB Atlas.

---

## Tech Stack Used

- **Runtime & Framework**: Node.js, Express.js
- **Database & ODM**: MongoDB Atlas, Mongoose
- **Auth & Security**: `jsonwebtoken`, `bcryptjs`, `helmet`, `cors`, `morgan`, `dotenv`
- **Testing**: Jest, Supertest, `mongodb-memory-server`
- **Deployment**: Render (`render.yaml`)

---

## User Roles and Permissions

| Capability | `USER` | `MODERATOR` |
| --- | :---: | :---: |
| Register account (`POST /api/auth/register`) | Yes | No (seeded via env vars) |
| Log in (`POST /api/auth/login`) | Yes | Yes |
| Submit a review (`POST /api/reviews`) | Yes | No (`403`) |
| View own submitted reviews & live status (`GET /api/reviews/my`) | Yes | No (`403`) |
| View all submitted reviews (`GET /api/moderator/reviews`) | No (`403`) | Yes |
| Approve or reject reviews (`PATCH /api/moderator/reviews/:id`) | No (`403`) | Yes |

### Demo Moderator Credentials
- **Email**: `moderator@reviewplatform.com`
- **Password**: `Moderator@123`

---

## API Endpoints

| Method | Endpoint | Auth / Role | Description |
| --- | --- | --- | --- |
| `GET` | `/` | Public | Service status metadata |
| `GET` | `/api/health` | Public | Verifies API and MongoDB connection status |
| `POST` | `/api/auth/register` | Public | Registers a new `USER` account and returns JWT |
| `POST` | `/api/auth/login` | Public | Authenticates `USER` or `MODERATOR` and returns JWT |
| `POST` | `/api/auth/forgot-password` | Public | Generates a single-use password reset token (15-min expiry) |
| `POST` | `/api/auth/reset-password` | Public | Resets password using a valid single-use reset token |
| `GET` | `/api/auth/me` | JWT (`Any`) | Returns the authenticated user's profile from MongoDB |
| `POST` | `/api/reviews` | JWT (`USER`) | Submits a review (`PENDING`), rejecting duplicate `(user, itemKey)` with `409` |
| `GET` | `/api/reviews/my` | JWT (`USER`) | Lists all reviews submitted by the logged-in user |
| `GET` | `/api/moderator/reviews` | JWT (`MODERATOR`) | Lists all reviews across users (optional `?status=PENDING\|APPROVED\|REJECTED`) |
| `PATCH` | `/api/moderator/reviews/:id` | JWT (`MODERATOR`) | Approves or rejects a review (`APPROVED` / `REJECTED`) |

---

## Database Schema / Collections & Relationships

```mermaid
erDiagram
    USERS {
        ObjectId _id PK
        String name "2-100 chars, required"
        String email UK "unique, lowercase, required"
        String passwordHash "bcrypt hash, required"
        String role "USER | MODERATOR"
        Date createdAt
        Date updatedAt
    }

    REVIEWS {
        ObjectId _id PK
        ObjectId user FK "ref: User, indexed"
        String itemName "2-150 chars, required"
        String itemKey "normalized lowercase, required"
        Number rating "integer 1-5, required"
        String comment "5-1000 chars, required"
        String status "PENDING | APPROVED | REJECTED"
        ObjectId moderatedBy FK "ref: User (nullable)"
        String moderationNote "0-300 chars"
        Date createdAt
        Date updatedAt
    }

    USERS ||--o{ REVIEWS : "submits (user)"
    USERS |o--o{ REVIEWS : "moderates (moderatedBy)"
```

### `users` Collection
- `_id` (`ObjectId`), `name` (`String`, required), `email` (`String`, unique, lowercase), `passwordHash` (`String`, required), `role` (`'USER' | 'MODERATOR'`), `createdAt`, `updatedAt`.

### `reviews` Collection
- `_id` (`ObjectId`), `user` (`ObjectId`, ref `'User'`), `itemName` (`String`), `itemKey` (`String`, normalized), `rating` (`Number`, integer `1..5`), `comment` (`String`), `status` (`'PENDING' | 'APPROVED' | 'REJECTED'`), `moderatedBy` (`ObjectId`, nullable ref `'User'`), `moderationNote` (`String`), `createdAt`, `updatedAt`.
- **Compound Unique Index**: `{ user: 1, itemKey: 1 }` (`unique: true`).

---

## Steps to Run Locally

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

### 3. Run Automated Tests

```bash
npm test
```
