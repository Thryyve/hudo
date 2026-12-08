# Hudo

> A real-time team task manager built with Next.js — organize work into workspaces, boards, lists, and cards, and watch teammates' drag-and-drop changes appear live.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](./LICENSE)
[![Next.js](https://img.shields.io/badge/Next.js-16.2-000000?style=flat-square&logo=nextdotjs)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-19.2-61dafb?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Prisma](https://img.shields.io/badge/Prisma-6.19-2d3748?style=flat-square&logo=prisma)](https://www.prisma.io)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-4169e1?style=flat-square&logo=postgresql&logoColor=white)](https://supabase.com)
[![Socket.io](https://img.shields.io/badge/Socket.io-4.8-010101?style=flat-square&logo=socketdotio)](https://socket.io)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38bdf8?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)

**Live Demo:** [hudo.vercel.app](https://hudo.vercel.app)  
**Socket Server:** [hudo-socket.onrender.com](https://hudo-socket.onrender.com)

---

## Table of Contents

- [Overview](#overview)
- [Screenshots](#screenshots)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Architecture & Data Flow](#architecture--data-flow)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [API Reference](#api-reference)
- [Real-time Events](#real-time-events)
- [Engineering Trade-offs & Roadmap](#engineering-trade-offs--roadmap)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

---

## Overview

Hudo is a Trello-style collaboration tool split into two cooperating services: a **Next.js app** that serves the UI and REST API, and a **standalone Socket.io server** that fans out board changes to everyone viewing the same board.

- **Workspaces** group a team's boards. Each member has a role (`OWNER` · `ADMIN` · `MEMBER`) that controls who can invite or remove people.
- **Boards → Lists → Cards** model the work itself. Cards can be renamed inline and dragged within a list or across lists.
- **Live collaboration:** when one user creates, deletes, or moves a card (or creates/deletes a list), every other client in that board's room updates instantly without a refresh.
- **Authentication:** GitHub and Google sign-in through Auth.js v5 with database-backed sessions. Everything under the `(main)` route group is gated server-side, and every API route rejects unauthenticated requests with `401`.

---

## Screenshots

| Landing Page | Dashboard |
| :---: | :---: |
| ![Landing Page](./docs/landing.png) | ![Dashboard](./docs/dashboard.png) |

| Workspace | Kanban Board |
| :---: | :---: |
| ![Workspace](./docs/workspace.png) | ![Kanban Board](./docs/board.png) |

---

## Key Features

- **OAuth Sign-in with Database Sessions:** GitHub and Google providers via Auth.js v5 and `@auth/prisma-adapter`. The `session` callback attaches `user.id` so route handlers can authorize by user.
- **Workspace Roles & Membership:** Creating a workspace automatically creates an `OWNER` membership. Only `OWNER`/`ADMIN` members can add or remove people, and the owner can never be removed.
- **Kanban Boards:** Color-coded boards per workspace, lists ordered by an integer `order`, and cards with inline title editing and deletion.
- **Drag-and-Drop:** Reorder cards within a list or move them across lists using `@dnd-kit`. The UI updates optimistically and persists the new order through the REST API.
- **Real-time Sync:** Board-scoped Socket.io rooms broadcast `card-created`, `card-deleted`, `card-moved`, `list-created`, and `list-deleted` to other viewers.
- **Validated Inputs Everywhere:** Zod schemas guard REST request bodies and every socket event payload; the socket server also refuses to relay events from a socket that hasn't joined the board's room.
- **Operational Health Check:** `GET /api/health` runs a lightweight database query, handy for uptime monitors and for keeping a free-tier Supabase project awake.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Framework** | Next.js 16.2 (App Router), React 19.2, TypeScript 5 |
| **Authentication** | Auth.js v5 (`next-auth@beta`), `@auth/prisma-adapter`, GitHub + Google OAuth |
| **Database** | PostgreSQL (Supabase), Prisma 6.19 with `@prisma/adapter-pg` |
| **Real-time** | Socket.io 4.8 (standalone server in `server/index.ts`) |
| **UI** | Tailwind CSS 4, shadcn/ui, Radix UI, Lucide icons, Sonner toasts |
| **Interactions** | `@dnd-kit` (core + sortable) |
| **Validation** | Zod 4 |
| **Hosting** | Vercel (app + API), Render (socket server), Supabase (database) |

---

## Architecture & Data Flow

```text
                      ┌──────────────────────────────────┐
                      │   Next.js App (Vercel)           │
                      │   UI + REST route handlers       │──── Prisma ───▶ ┌────────────────────┐
┌───────────────┐     │   Auth.js session check on       │                 │ PostgreSQL         │
│   Browser     │────▶│   every request                  │◀──────────────── │ (Supabase)         │
│  (React SPA)  │     └──────────────────────────────────┘                 └────────────────────┘
│               │
│               │     ┌──────────────────────────────────┐
│               │◀───▶│   Socket.io Server (Render)      │
└───────────────┘ WS  │   Board rooms · Zod-validated    │
                      │   relay, no database access      │
                      └──────────────────────────────────┘
```

**How a change travels:**

1. The user acts (e.g., drops a card into another list). The UI updates immediately.
2. The browser persists the change through the REST API (`PATCH /api/cards/:cardId`).
3. On success, the browser emits a socket event (`card-moved`) to the Socket.io server.
4. The server validates the payload and relays it to every *other* socket in that board's room, and those clients patch their local state.

**Why two services?** Vercel's serverless runtime can't hold long-lived WebSocket connections, so the Socket.io server runs separately on Render. It stays stateless with respect to data: the database remains the single source of truth, and sockets only carry change notifications.

### Schema Relationships

- **Auth.js models:** `User`, `Account`, `Session`, `VerificationToken`, as required by the Prisma adapter. Deleting a user cascades to their accounts and sessions.
- **`Workspace`:** Has a unique `slug`, an `owner` (`User`), and many `members` and `boards`.
- **`WorkspaceMember`:** Junction between `User` and `Workspace` with a `role` (`OWNER` | `ADMIN` | `MEMBER`) and a composite unique constraint on `[workspaceId, userId]`.
- **`Board` → `List` → `Card`:** A board has many lists, a list has many cards, each with an integer `order`. Deleting a parent cascades to its children.
- **`Card`:** Also carries optional `description`, `assigneeId`, and `dueDate` fields (see [roadmap](#engineering-trade-offs--roadmap)).
- **`Activity`:** An audit-log model (`action`, `entityType`, `entityId`, `entityTitle`) linked to user, workspace, board, and card. The schema is in place; writes are planned.

---

## Project Structure

```text
hudo/
├── app/
│   ├── (auth)/
│   │   └── sign-in/                 # OAuth sign-in page (GitHub / Google)
│   ├── (main)/                      # Auth-gated app shell (server-side redirect)
│   │   ├── dashboard/               # Workspace overview
│   │   ├── workspace/[workspaceId]/ # Boards & members for a workspace
│   │   └── board/[boardId]/         # Kanban view, drag-and-drop, socket client
│   ├── api/
│   │   ├── auth/[...nextauth]/      # Auth.js route handlers
│   │   ├── workspaces/              # Workspace CRUD, invites, member removal
│   │   ├── boards/                  # Board create / read / delete
│   │   ├── lists/                   # List create / rename / delete
│   │   ├── cards/                   # Card create / update / delete
│   │   └── health/                  # DB health check
│   ├── page.tsx                     # Landing page
│   └── layout.tsx
├── components/
│   ├── ui/                          # shadcn/ui primitives
│   ├── shared/                      # Navbar, sidebar, session provider
│   └── modules/                     # Feature components (board, card, workspace)
├── lib/
│   ├── auth.ts                      # Auth.js config + Prisma adapter
│   ├── db.ts                        # Prisma client singleton (pg pool)
│   └── validations/                 # Shared Zod schemas
├── prisma/
│   ├── schema.prisma                # Auth.js + application models
│   └── migrations/
├── server/
│   └── index.ts                     # Standalone Socket.io server
├── types/                           # Shared TypeScript types
├── .env.example
└── LICENSE
```

---

## Getting Started

### Prerequisites

- **Node.js** `v20.9` or higher
- **npm** `v10` or higher
- **PostgreSQL**: a local instance or a free [Supabase](https://supabase.com) project
- An OAuth app for [GitHub](https://github.com/settings/developers) and/or [Google](https://console.cloud.google.com/apis/credentials)

### 1. Clone the Repository

```bash
git clone https://github.com/Thryyve/hudo.git
cd hudo
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

```bash
cp .env.example .env
```

Fill in `.env`:

```env
# Database (Supabase: pooled "Transaction" URL + "Direct" URL)
DATABASE_URL="postgresql://user:password@host:6543/postgres?pgbouncer=true"
DIRECT_URL="postgresql://user:password@host:5432/postgres"

# Auth.js — generate with: openssl rand -base64 32
AUTH_SECRET="your_generated_secret"

# OAuth providers (configure at least one)
GITHUB_CLIENT_ID="your_github_client_id"
GITHUB_CLIENT_SECRET="your_github_client_secret"
GOOGLE_CLIENT_ID="your_google_client_id"
GOOGLE_CLIENT_SECRET="your_google_client_secret"

# App URLs
NEXT_PUBLIC_APP_URL="http://localhost:3000"
NEXT_PUBLIC_SOCKET_URL="http://localhost:3001"
```

When creating the OAuth apps, set the callback URLs to:

- GitHub: `http://localhost:3000/api/auth/callback/github`
- Google: `http://localhost:3000/api/auth/callback/google`

### 4. Set Up the Database

```bash
npx prisma migrate dev
```

This applies the migrations and generates the Prisma client. If you ever need to regenerate the client on its own, run `npx prisma generate`.

### 5. Run the App

Start the Next.js app and the Socket.io server together:

```bash
npm run dev:all
```

Or run them in separate terminals:

```bash
npm run dev      # Next.js at http://localhost:3000
npm run socket   # Socket.io at http://localhost:3001
```

Open [http://localhost:3000](http://localhost:3000) and sign in. To see real-time sync, open the same board in two browser windows (using two different accounts that belong to the same workspace) and drag a card in one of them.

### Available Scripts

| Script | Description |
| :--- | :--- |
| `npm run dev` | Start the Next.js development server |
| `npm run socket` | Start the Socket.io server with file watching (`tsx watch`) |
| `npm run dev:all` | Run both of the above concurrently |
| `npm run build` | Create a production build of the Next.js app |
| `npm start` | Start the Socket.io server (`tsx server/index.ts`), used on Render |
| `npm run lint` | Lint with ESLint (`eslint-config-next`) |

### Environment Variables Reference

| Variable | Required | Used By | Description |
| :--- | :---: | :--- | :--- |
| `DATABASE_URL` | Yes | App | PostgreSQL connection string (pooled in production) |
| `DIRECT_URL` | Yes | Prisma CLI | Direct connection string used for migrations |
| `AUTH_SECRET` | Yes | App | Secret used by Auth.js to sign and encrypt cookies |
| `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET` | Yes* | App | GitHub OAuth credentials |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | Yes* | App | Google OAuth credentials |
| `NEXT_PUBLIC_APP_URL` | Yes | App + Socket server | App origin; the socket server allows it through CORS |
| `NEXT_PUBLIC_SOCKET_URL` | Yes | App (browser) | URL the browser connects to for real-time events |
| `PORT` | No | Socket server | Port to listen on (defaults to `3001`) |

\* Both providers are registered in `lib/auth.ts`, so provide credentials for each one you want to use.

---

## API Reference

All JSON routes read the Auth.js session cookie. Errors are returned as `{ "error": "<message>" }` with a `400`, `401`, `403`, `404`, `409`, or `500` status.

**Access levels:** *Session* = any signed-in user · *Member* = member of the relevant workspace · *Owner/Admin* = `OWNER` or `ADMIN` role in the workspace.

### Workspaces (`/api/workspaces`)

| Method | Endpoint | Access | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/api/workspaces` | Session | List workspaces the current user belongs to |
| `POST` | `/api/workspaces` | Session | Create a workspace; slug is auto-generated and the creator becomes `OWNER` |
| `GET` | `/api/workspaces/:workspaceId` | Member | Get a workspace with its members and boards |
| `POST` | `/api/workspaces/:workspaceId/invite` | Owner/Admin | Add an existing user by `email` as a `MEMBER` (`404` if unregistered, `409` if already a member) |
| `DELETE` | `/api/workspaces/:workspaceId/members/:memberId` | Owner/Admin | Remove a member (the `OWNER` cannot be removed) |

### Boards (`/api/boards`)

| Method | Endpoint | Access | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/boards` | Member | Create a board (`title` ≤ 50 chars, optional `description` ≤ 200, `color`, `workspaceId`) |
| `GET` | `/api/boards/:boardId` | Member | Get a board with ordered lists and cards |
| `DELETE` | `/api/boards/:boardId` | Session ¹ | Delete a board and its lists/cards |

### Lists (`/api/lists`)

| Method | Endpoint | Access | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/lists` | Member | Create a list at the end of a board |
| `PATCH` | `/api/lists/:listId` | Session ¹ | Rename a list |
| `DELETE` | `/api/lists/:listId` | Session ¹ | Delete a list and its cards |

### Cards (`/api/cards`)

| Method | Endpoint | Access | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/cards` | Session ¹ | Create a card at the end of a list |
| `PATCH` | `/api/cards/:cardId` | Session ¹ | Update `title`, `description`, `listId`, or `order` |
| `DELETE` | `/api/cards/:cardId` | Session ¹ | Delete a card |

### Auth & Health

| Method | Endpoint | Access | Description |
| :--- | :--- | :---: | :--- |
| `GET` / `POST` | `/api/auth/*` | Public | Auth.js sign-in, sign-out, session, and OAuth callbacks |
| `GET` | `/api/health` | Public | Returns `{ "status": "ok", "timestamp": "..." }` after a DB query |

¹ These routes currently verify the session but not workspace membership. See [Engineering Trade-offs & Roadmap](#engineering-trade-offs--roadmap).

<details>
<summary><strong>Sample Payload — POST /api/cards</strong></summary>

**Request**
```json
{
  "title": "Design onboarding flow",
  "listId": "cmpa1b2c30001xyz"
}
```

**Response (`201 Created`)**
```json
{
  "id": "cmpa1b2c30009abc",
  "title": "Design onboarding flow",
  "description": null,
  "order": 3,
  "listId": "cmpa1b2c30001xyz",
  "assigneeId": null,
  "dueDate": null,
  "createdAt": "2026-05-24T09:15:00.000Z",
  "updatedAt": "2026-05-24T09:15:00.000Z"
}
```
</details>

---

## Real-time Events

Clients connect to the Socket.io server over WebSocket, join a room named after the board ID, and broadcast changes to everyone else in that room (the sender is excluded).

| Client → Server | Server → Room | Payload |
| :--- | :--- | :--- |
| `join-board` | — | `boardId` |
| `leave-board` | — | `boardId` |
| `card-created` | `card-created` | `{ boardId, listId, card }` |
| `card-deleted` | `card-deleted` | `{ boardId, cardId, listId }` |
| `card-moved` | `card-moved` | `{ boardId, cardId, listId, order }` |
| `list-created` | `list-created` | `{ boardId, list }` |
| `list-deleted` | `list-deleted` | `{ boardId, listId }` |

Every payload is parsed with Zod. Invalid payloads, or events for a board the socket hasn't joined, are rejected with an `error` event sent back to the sender. The server also answers plain HTTP requests with `{ "status": "ok", "service": "hudo" }`, which is useful as a health check on Render.

---

## Engineering Trade-offs & Roadmap

- **Authorization Hardening:** `POST /api/boards`, `POST /api/lists`, and the board/workspace `GET` routes already verify workspace membership. The remaining mutation routes (`DELETE /api/boards/:id`, list `PATCH`/`DELETE`, and all card routes) currently check only that the caller is signed in. Next step is a shared helper that resolves a resource to its workspace and enforces membership (and `OWNER`/`ADMIN` for destructive board actions).
- **Socket Authentication:** The socket server is not yet tied to Auth.js sessions, so a client that knows a board ID can join its room, and CORS allows any `*.vercel.app` origin to support preview deployments. Planned fix: verify a signed token and workspace membership on `join-board`, and restrict allowed origins in production.
- **Client-Emitted Events:** Real-time events are emitted by the browser after a successful REST call, which keeps the socket server free of database access but trusts the client to report accurately. Moving to server-emitted events (after the write succeeds) would make updates authoritative.
- **Batched Reordering:** Dragging a card within a list sends one `PATCH` per card in that list. A single transactional "reorder" endpoint would cut request volume and avoid partial updates.
- **Unused Schema Fields:** `Activity` (audit log), and `Card.assigneeId` / `Card.dueDate` / `Card.description` exist in the schema, but the UI doesn't use them yet. An activity feed and a card detail modal are the planned follow-ups.
- **Invites & Roles:** Inviting adds an already-registered user directly as a `MEMBER`; there is no email delivery or pending-invite state, and no UI yet to promote someone to `ADMIN`.
- **Automated Tests:** No test suite yet. Planned: Vitest for validation and route handlers, and Playwright for the drag-and-drop and multi-client sync flows.

---

## Deployment

| Service | Purpose |
| :--- | :--- |
| **Vercel** | Next.js app and API routes |
| **Render** | Socket.io server (`npm start` → `server/index.ts`) |
| **Supabase** | PostgreSQL (`DATABASE_URL` + `DIRECT_URL`) |

### Database (Supabase)
1. Create a project and copy the **Transaction pooler** URL into `DATABASE_URL`.
2. Copy the **Direct connection** URL into `DIRECT_URL`.
3. Apply migrations against production: `npx prisma migrate deploy`.

### Frontend & API (Vercel)
1. Import the repository and deploy with the default Next.js settings.
2. Add `DATABASE_URL`, `DIRECT_URL`, `AUTH_SECRET`, the OAuth credentials, `NEXT_PUBLIC_APP_URL`, and `NEXT_PUBLIC_SOCKET_URL` (the Render URL).
3. Update the OAuth callback URLs to `https://<your-domain>/api/auth/callback/github` and `/google`.

### Socket Server (Render)
1. Create a **Web Service** from the same repository.
2. Set the build command to `npm install` and the start command to `npm start`.
3. Set `NEXT_PUBLIC_APP_URL` to your Vercel URL (Render provides `PORT` automatically).

> **Note:** Render's free tier spins down after inactivity, so the first WebSocket connection after an idle period can take around 30 seconds while the server cold-starts.

---

## Contributing

Contributions are welcome! To propose a change:

1. Fork the repository and create a feature branch (`git checkout -b feat/your-feature`).
2. Commit using [Conventional Commits](https://www.conventionalcommits.org/) (e.g., `feat: add card due-date picker`, `fix: sync cross-list drag on reconnect`).
3. Run `npm run lint` before pushing.
4. Open a Pull Request describing the motivation and how you tested it.

---

## License

This project is licensed under the **MIT License**. See the [LICENSE](./LICENSE) file for details.

---

## Author

**Aayam Sinha**  
[![GitHub](https://img.shields.io/badge/GitHub-Thryyve-181717?style=flat-square&logo=github)](https://github.com/Thryyve)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0a66c2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/aayam-sinha/)
[![Email](https://img.shields.io/badge/Email-Contact-ea4335?style=flat-square&logo=gmail)](mailto:sinhaaayam12@gmail.com)
