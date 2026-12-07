# Notification System 🚀

**A lightweight notifications service** with a Node.js + Express backend, MongoDB persistence, and a React + TypeScript frontend (Vite). This repo demonstrates a simple, production-ready pattern for storing and displaying user notifications with read/unread state.

---

>[!NOTE]
>This is an **educational** and **experimental** project

---

## 🔧 Features

- Persisted notifications in MongoDB
- REST API to fetch and mark notifications as read
- Minimal authentication middleware (stubbed for demo)
- React + TypeScript frontend with Vite

---

## ⚙️ Tech Stack

- Backend: Node.js, Express, Mongoose (MongoDB)
- Frontend: React, TypeScript, Vite
- Dev tools: nodemon, Vite

---

## 🚀 Quick Start

Prerequisites: Node >= 18, npm or pnpm, MongoDB instance (local or cloud).

1. Clone this repo

```bash
git clone https://github.com/arash-jj/notification-system.git
cd notification-system
```

2. Backend

```bash
cd backend
npm install
# Create a .env.local file with:
# PORT=5500
# DB_URI=mongodb+srv://<user>:<pass>@cluster.../notifications
npm run dev
```

3. Frontend

```bash
cd frontend
npm install
npm run dev
```

Open the frontend (default Vite port 5173) and ensure the backend is running (default 5500). See `/frontend/src/api/notifications.ts` for the backend base URL.

---

## 🔭 API Overview

Backend endpoints (prefix: `/api/notifications`):

- GET `/api/notifications?userId=<id>` — list user's notifications (most recent first)
- PATCH `/api/notifications/:id/read` — mark single notification as read
- PATCH `/api/notifications/:id/read-all` — mark all user's notifications as read

> Note: the repository uses a dummy auth middleware that sets `req.user = { id: 'user_1' }` for demo purposes.

---

## 🧭 Project Structure

- `/backend` — Express server, models, controllers, routes
- `/frontend` — React application built with Vite

---

## Contributing

Contributions are welcome — open issues or PRs with improvements, bug fixes, or feature requests.
