# Medium-like API – Software Architecture Final Project

NestJS REST API implementing a Medium-like backend with DDD-style module structure (domain / application / infrastructure), repository ports, use-cases, ABAC checks, and event-driven notifications.

## Implemented feature sets

- Posts with workflow: `DRAFT -> PENDING_REVIEW -> ACCEPTED | REJECTED`
- Slug system (auto-generation, uniqueness, manual override)
- Tags system (admin-managed, post-tag association, filtering)
- Comments system (accepted posts only + authorization matrix)
- Subscriptions (follow/unfollow, followers/following)
- Notifications (stored in DB, read status, event-driven creation)

## Prerequisites

- Node.js 20+
- npm 10+

## Environment variables

Create `.env` from `.env.example`:

```bash
PORT=3000
DATABASE_URL=./db
NODE_ENV=development
```

## Installation

```bash
npm install
```

## Run the API

```bash
npm run start:dev
```

- Base URL: `http://localhost:3000`
- Swagger: `http://localhost:3000/api`

## Seed data

Populate DB with exam-ready defaults:

```bash
npm run seed
```

Default seeded users:

- `reader_user` / `password123` (`READER`)
- `writer_user` / `password123` (`WRITER`)
- `moderator_user` / `password123` (`MODERATOR`)
- `admin_user` / `password123` (`ADMIN`)

Seed includes:

- 4 posts (one per status)
- tags and post-tag links
- comments on published post
- one subscription (`reader_user` follows `writer_user`)
- sample notifications

## Testing

```bash
# unit tests
npm run test

# e2e tests
npm run test:e2e

# coverage
npm run test:cov
```

## Build

```bash
npm run build
```

## Main API groups

- `POST /auth/login`
- `GET/POST/PATCH/DELETE /posts...` (includes slug, workflow, tags association)
- `GET/POST/PATCH/DELETE /tags...`
- `POST /posts/:postId/comments`, `GET /posts/:postId/comments`, `PATCH/DELETE /comments/:id`
- `POST/DELETE /users/:userId/follow`, `GET /users/:userId/followers`, `GET /users/:userId/following`
- `GET /notifications`, `PATCH /notifications/:id/read`, `POST /notifications/mark-all-read`

## Architecture notes

- Modules are decoupled through domain events (`@nestjs/event-emitter`).
- Posts and comments do not call notifications directly.
- Notifications module listens to post/comment events and creates DB notifications.
- Repositories are exposed as ports (abstract classes) with SQLite implementations.
