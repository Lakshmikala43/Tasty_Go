# TastyGo 🍔

A full-stack food delivery platform built with React, TypeScript, Node.js and Prisma.

## Features
- Restaurant browsing and search
- Cart and checkout flow with INR currency
- Order tracking and history
- Responsive dashboard UI

## Tech Stack
- **Frontend:** React 18, TypeScript, TailwindCSS, Vite
- **Backend:** Node.js, Express, Prisma ORM
- **Database:** PostgreSQL (via Docker)

## Install

```bash
npm install
cd apps/frontend && npm install
cd ../backend && npm install
```

## Build

```bash
# Build frontend
cd apps/frontend && npm run build

# Build backend
cd apps/backend && npx tsc
```

## Run

```bash
# Start all services
docker-compose up -d

# Or run individually
cd apps/backend && node src/index.js
cd apps/frontend && npm run dev
```

## Test

```bash
cd apps/frontend && npx vitest run
```

## Contributors
- Lakshmi Kala <builder@tastygo.local>
- TastyGo Engineering <engineering@tastygo.local>
