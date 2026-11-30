# Academic ERP Backend

**Multi-tenant REST API for a multi-institute academic ERP — super-admin, institute staff, teachers, and students.**

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-18+-00ffc6?style=for-the-badge&logo=nodedotjs&logoColor=00ffc6&labelColor=0d1117" alt="Node.js 18+" />
  <img src="https://img.shields.io/badge/Express-4-00ffc6?style=for-the-badge&logo=express&logoColor=00ffc6&labelColor=0d1117" alt="Express 4" />
  <img src="https://img.shields.io/badge/Prisma-6-00ffc6?style=for-the-badge&logo=prisma&logoColor=00ffc6&labelColor=0d1117" alt="Prisma 6" />
  <img src="https://img.shields.io/badge/PostgreSQL-Database-00ffc6?style=for-the-badge&logo=postgresql&logoColor=00ffc6&labelColor=0d1117" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/JWT-Auth-00ffc6?style=for-the-badge&logo=jsonwebtokens&logoColor=00ffc6&labelColor=0d1117" alt="JWT" />
</p>

## Overview

This repository is the **API only** for an Academic ERP. It is an Express app (`type: module`) that stores data in PostgreSQL through Prisma, issues JWT access and refresh tokens, and scopes every protected route to a tenant (institute) after login. A companion frontend lives in [Academic-ERP-Frontend](https://github.com/Moaz007Malik/Academic-ERP-Frontend); this repo does not include the UI.

The public surface is versioned under `/api/v1` (configurable). `GET /health` and `GET /` are unauthenticated.

## Features

**Auth**

- Login, refresh, logout, forgot-password, reset-password, change-password, and `GET /auth/me`
- Bearer access tokens plus refresh handling; rate limiting on auth routes
- Role-based access for Super Admin, Institute Admin, Principal, Exam Controller, Accountant, HR, Librarian, Receptionist, Staff, Teacher, and Student

**Super Admin (`/sa/...`)**

- Dashboard, institutes, module catalog, plans, invoices, subscriptions
- Users, support tickets, activity, reports, analytics, settings, profile, and permissions

**Institute admin (`/admin/...`)**

- Dashboard, students, academic setup, teachers, exams, results, attendance, timetable
- Fees and finance hub, reports, notifications, settings, and portal credentials
- Individual courses, degree programs, course library, and student ID cards
- Enterprise workflows, forms, analytics, compliance, documents, and uploads
- Subscription and tickets (some staff and teacher roles can reach tickets)

**Teacher and student portals**

- Teacher routes under `/teacher` and `/teacher/documents`
- Student routes under `/student` and `/student/documents`

**Platform**

- Tenant middleware and a subscription guard on protected routes
- Optional Redis, optional background job queue, Cloudinary uploads, PDF generation, and a subscription cron
- Helmet, CORS, cookies, Winston logging, and request rate limits

Library, hostel, transport, and similar domains appear as Prisma models; the HTTP modules listed above are the ones mounted in `src/app.js`.

## Tech stack

| Area | Technology |
|------|------------|
| Runtime | Node.js, Express 4 |
| Data | PostgreSQL, Prisma 6 |
| Auth | JWT (`jsonwebtoken`), bcryptjs, Joi |
| Infra | Helmet, CORS, Morgan, Winston, express-rate-limit, cookie-parser, Multer |
| Optional | Redis (`ioredis`), Cloudinary, node-cron, PDFKit |
| Deploy | `render.yaml` for Render |

## Project structure

```
├── server.js                 # Bootstrap: migrations, Redis, queue, cron, listen
├── src/
│   ├── app.js                # Express app and route mounts
│   ├── config/               # env, Prisma, Redis, Cloudinary
│   ├── middleware/           # Auth, tenant, roles, rate limit, errors
│   ├── modules/
│   │   ├── auth/
│   │   ├── superAdmin/
│   │   ├── admin/            # Academic, fees, exams, attendance, …
│   │   ├── enterprise/       # Workflows, forms, analytics, compliance
│   │   ├── teacher/
│   │   ├── student/
│   │   └── students/
│   ├── jobs/                 # Queue + subscription cron
│   └── services/
├── prisma/
│   ├── schema.prisma
│   ├── seed.js
│   └── migrations/
├── .env.example
└── render.yaml
```

## Getting started

Requires **Node.js 18+** and a PostgreSQL database. Redis is optional.

```bash
npm install
cp .env.example .env
# Set DATABASE_URL, JWT_ACCESS_SECRET, and JWT_REFRESH_SECRET
npx prisma migrate dev
npm run db:seed
npm run dev
```

- API: `http://localhost:5000/api/v1`
- Health: `http://localhost:5000/health`
- Login: `POST /api/v1/auth/login`

Other scripts: `npm start`, `npm run db:generate`, `npm run db:migrate`, `npm run db:deploy`, `npm run db:studio`.

On boot, `server.js` runs `prisma migrate deploy` unless `SKIP_MIGRATIONS=true`. Point the frontend at this API with `VITE_API_URL` (the frontend dev server proxies `/api` to `localhost:5000`).

## Environment variables

Copy `.env.example` to `.env`. **Do not put secrets in the repo.**

| Name | Used for |
|------|----------|
| `NODE_ENV` | Runtime mode |
| `PORT` | HTTP port (default `5000`) |
| `API_VERSION` | API prefix segment (default `v1`) |
| `DATABASE_URL` | PostgreSQL connection string for Prisma |
| `JWT_ACCESS_SECRET` | Access-token secret |
| `JWT_REFRESH_SECRET` | Refresh-token secret |
| `JWT_ACCESS_EXPIRY` | Access-token lifetime (default `15m`) |
| `JWT_REFRESH_EXPIRY` | Refresh-token lifetime (default `7d`) |
| `REDIS_ENABLED` | Set `true` to connect Redis |
| `REDIS_URL` | Redis URL |
| `QUEUE_ENABLED` | Set `true` to start the job queue (needs Redis) |
| `FIELD_ENCRYPTION_KEY` | Optional 32-byte hex key for field-level encryption |
| `FRONTEND_URL` | Primary allowed frontend origin |
| `FRONTEND_URLS` | Comma-separated allowed origins (overrides the single URL when set) |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |
| `SMTP_HOST` | SMTP host (see `.env.example`) |
| `SMTP_PORT` | SMTP port |
| `SMTP_USER` | SMTP username |
| `SMTP_PASS` | SMTP password |
| `EMAIL_FROM` | From address for outbound mail |
| `SUPER_ADMIN_EMAIL` | Seed super-admin email |
| `SUPER_ADMIN_PASSWORD` | Seed super-admin password |
| `SKIP_MIGRATIONS` | Set `true` to skip `prisma migrate deploy` on boot |

## Author

**Moaz Munawar**

- Portfolio: [moazmalik.com](https://moazmalik.com)
- GitHub: [@Moaz007Malik](https://github.com/Moaz007Malik)
- LinkedIn: [linkedin.com/in/moaz-munawar](https://www.linkedin.com/in/moaz-munawar/)
