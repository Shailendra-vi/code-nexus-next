# Code Nexus (Contest Platform)

The contest and problem management side of Code Nexus, a coding contest platform. Admins create contests, problems and test cases. Users browse contests and solve problems. Code is run by the separate [code-nexus-compiler](https://github.com/Shailendra-vi/code-nexus-compiler) service.

## Features

- **Roles:** admins manage content, users take part
- **Contests** with start time, end time and duration
- **Problems and test cases** with full create, edit and delete through dialogs and tables
- **Auth** with JWT access and refresh tokens, and bcrypt password hashing
- Next.js API routes act as a thin proxy to a separate Express database service

## Architecture

```
Next.js app (UI + API routes)  ──►  code-nexus-db-service (Express + Prisma)  ──►  MySQL
         │
         └── code is executed by code-nexus-compiler (RabbitMQ + Docker workers)
```

Data model (Prisma): `User`, `Contests`, `Problem`, `TestCases`, `Submission`, with submission statuses such as `CORRECT`, `RUNTIME_ERROR`, `COMPILATION_ERROR` and `TIME_LIMIT_EXCEEDED`.

## Tech stack

Next.js · TypeScript · Express · Prisma · MySQL · JWT · Tailwind CSS · shadcn/ui

## Getting started

Requirements: Node.js 18+ and MySQL.

**1. Database service**

```bash
cd code-nexus-db-service
npm install
# create .env with DATABASE_URL="mysql://user:password@localhost:3306/codenexus" and JWT_SECRET=<any long random string>
npx prisma migrate dev
npm run dev            # runs on http://localhost:3002
```

**2. Web app** (new terminal, from the repo root)

```bash
npm install
npm run dev            # http://localhost:3000
```

Set `DB_SERVICE` if the database service isn't on `http://localhost:3002`.
