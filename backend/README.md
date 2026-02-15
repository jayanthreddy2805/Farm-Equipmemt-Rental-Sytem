# Farm Equip Backend (Node + Express)

This folder contains the **backend** code for the Farm Equip web application.

- `backend/` → Node.js + Express REST API (auth, equipments, bookings, etc.)
- Frontend stays in the existing Vite + React app at the project root (`src/`).

## Structure

- `backend/package.json` – backend dependencies & scripts
- `backend/tsconfig.json` – TypeScript config
- `backend/src/app.ts` – Express app setup (middleware, health check)
- `backend/src/server.ts` – HTTP server bootstrap
- `backend/src/controllers/` – (to be added) route handlers
- `backend/src/routes/` – (to be added) route definitions
- `backend/src/middleware/` – (to be added) auth/role middleware
- `backend/src/lib/` – (to be added) shared helpers (DB client, pricing, etc.)

You can run the backend from the `backend` folder with:

```bash
cd backend
npm install
npm run dev
```



