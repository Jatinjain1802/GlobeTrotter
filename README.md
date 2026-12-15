<div align="center">

# 🌍 GlobeTrotter

**Plan trips, organize itineraries, track budgets, and share travel plans in one place.**

Full-stack travel planning application built with React, Express, and MySQL.

[Frontend](client/) · [Backend](server/) · [Open issues](https://github.com/Jatinjain1802/GlobeTrotter/issues)

</div>

---

## About the project

GlobeTrotter brings travel organization into a single workflow: create a trip, arrange stops, review your itinerary, manage expenses, and explore shared plans. This repository contains a separate frontend and backend for local development.

## Features in the codebase

- **User accounts:** Login, signup, profile, and authenticated pages.
- **Trip building:** Create trips, maintain trip lists, and assemble travel stops.
- **Itinerary views:** Browse and organize trip details.
- **Budget and expenses:** Trip budgeting UI and expense API routes.
- **Discovery and sharing:** Search, a community feed, and public trip sharing routes.
- **Planning tools:** Calendar, dashboard, and settings pages.

> Some routes and pages may still be in development. This README reflects the repository structure; it is not a claim that every workflow has been production-tested.

## Tech stack

| Area | Technologies |
| --- | --- |
| Frontend | React 19, Vite 7, React Router 7 |
| UI | Tailwind CSS 4, Lucide React |
| Data visualization | Chart.js, React Chart.js 2, Recharts |
| Backend | Node.js, Express 5 |
| Database | MySQL (mysql2) |
| Authentication | JSON Web Tokens, bcryptjs |
| Utilities | Axios, dayjs, react-calendar |

## Repository layout

```text
GlobeTrotter/
├── client/                  # React + Vite application
│   ├── src/
│   │   ├── pages/          # Trips, budget, community, dashboard, etc.
│   │   ├── layouts/
│   │   └── context/
│   └── package.json
├── server/                  # Express API
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middlewares/
│   ├── schema.sql
│   └── package.json
└── GlobeTrotter (1).pdf   # Supporting project document
```

## Getting started

### Requirements

- Node.js and npm
- A MySQL instance
- Environment configuration appropriate to the server's database and authentication setup

### Start the backend

```bash
git clone https://github.com/Jatinjain1802/GlobeTrotter.git
cd GlobeTrotter/server
npm install
```

Review [`server/config/`](server/config/) and [`server/schema.sql`](server/schema.sql) to prepare your database and required environment variables. Keep secrets in a local, untracked environment file.

```bash
node index.js
```

The backend defaults to port **5000**. Its root endpoint responds with `GlobeTrotter API is running`.

### Start the frontend

In a separate terminal:

```bash
cd GlobeTrotter/client
npm install
npm run dev
```

The frontend uses Vite. **Important:** The backend currently allows browser requests from `http://localhost:5174` via CORS. Configure the frontend to use that origin or update the backend CORS configuration to match the address Vite reports.

### Build / lint the frontend

```bash
cd client
npm run lint
npm run build
```

These are configured package scripts; their execution has not been verified in this documentation update.

## API overview

Express mounts the following route groups:

| Prefix | Purpose |
| --- | --- |
| `/auth` | Authentication |
| `/trips` | Trip management |
| `/stops` | Itinerary stops |
| `/expenses` | Expense operations |
| `/resources` | Supporting trip resources |
| `/public` | Publicly shared trip functionality |

See [`server/routes/`](server/routes/) for the exact endpoints and request formats.

## Main application pages

The React router contains dashboard, create-trip, my-trips, trip builder, itinerary view, budget, search, community, calendar, profile, settings, and admin pages. Public login, signup, and shared-trip routes are also defined.

## Security and development notes

- Do not commit database credentials, JWT secrets, or other values from `.env` files.
- The current CORS origin is configured for local development.
- The backend package currently has a placeholder test script, rather than an automated test suite.
- Verify database schema and environment variables against the checked-in server configuration before deployment.

## Roadmap ideas

- Add an example environment configuration with placeholder values.
- Document every API endpoint with sample requests.
- Add automated tests and screenshots of verified application screens.
- Publish deployment instructions when a production configuration is available.

---

<div align="center">

Built as a travel planning experience with an integrated frontend and backend.

</div>
