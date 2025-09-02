# TaskLite

A minimal full-stack tasks manager with:
- Backend: Express + TypeScript, JWT auth, in-memory storage
- Frontend: Vite + React + TypeScript

## Prerequisites
- Node.js 18+
- PowerShell (commands below assume Windows)

## Setup
1. Install backend deps
```
cd back-end; npm i
```
2. Install frontend deps
```
cd ..; cd front-end; npm i
```

## Run (dev)
- Start backend API (port 3000):
```
cd ..; cd back-end; npx ts-node src/index.ts        
```
- Start frontend (port 5173):
```
cd front-end; npm run dev
```

## Tests
We use Vitest for both frontend and backend.

- Backend tests (API):
```
cd back-end; npm run test:run
```
- Frontend tests (components):
```
cd front-end; npm run test:run
```

## Notes
- JWT secret uses `process.env.JWT_SECRET` with a fallback; for development you can create a `.env` in back-end with `JWT_SECRET=dev_secret`.
- Data is in-memory; restarting the backend clears users/projects/tasks.
- Tasks board supports create, edit, delete, and drag-and-drop between statuses.
