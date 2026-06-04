# QDC Mini Assignment

A mini laundry/garment processing dashboard with a **NestJS backend** (REST API, in-memory data) and a **React frontend** (CRA + TypeScript). Displays orders and their garments with statuses: `received`, `in_cleaning`, `ready`, `delivered`.

## Quick Start

### Prerequisites

- **Node.js** 18+ (Node 20 recommended)
- **npm** 9+ (comes with Node.js)

### Setup & Run

```bash
# 1. Clone the repo
git clone <repo-url>
cd assignment-13-1780050387207

# 2. Install all dependencies (server + client)
npm install

# 3. Start both backend and frontend
npm run dev
```

This will:
- Start the NestJS API server at **http://localhost:3001**
- Start the React frontend at **http://localhost:3000**

> The frontend auto-proxies to the backend. Open `http://localhost:3000` in your browser.

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/orders` | List all orders with garments |
| GET | `/api/orders/summary` | Garment count by status (e.g., `{"received":1,"in_cleaning":1,"ready":1}`) |
| GET | `/api/orders/:id` | Single order by ID (e.g., `ORD-1001`) |

## Frontend Features

- **Orders list** — cards with order ID, customer name, creation date, and garments
- **Status filter dropdown** — filter garments by `received`, `in_cleaning`, `ready`, or `delivered`
- **Loading & error states** — shown during fetch and on network failure
- **Empty state** — "No garments match the selected filter" when nothing matches

## Project Structure

```
├── client/                     # React frontend (CRA + TypeScript)
│   ├── public/index.html
│   └── src/
│       ├── App.tsx             # Root — fetches orders, filter dropdown
│       ├── OrdersList.tsx      # Renders order cards with garment filter
│       └── index.tsx           # Entry point
├── server/                     # NestJS backend
│   └── src/
│       ├── main.ts             # Bootstrap (CORS, prefix /api, port 3001)
│       ├── app.module.ts
│       └── orders/
│           ├── orders.module.ts
│           ├── orders.controller.ts   # REST endpoints
│           └── orders.service.ts      # Business logic + in-memory data
├── package.json                # Root workspace config
└── README.md
```

## Notes

- Data is **in-memory** — restarting the server resets all orders
- No database required
- No CSS framework — minimal inline styles only
