# Notification System — Backend 🔧

A minimal Express + MongoDB backend that stores notifications and exposes a small REST API to fetch and mark notifications as read. Designed as a clean, focused example to power a notifications UI.

---

## ✨ Features

- Persist notifications in MongoDB using Mongoose
- List notifications for a user (sorted newest first)
- Mark single notification as read or mark all as read
- Lightweight, easy to extend authentication middleware (stubbed for demo)

---

## 🛠️ Setup

Prerequisites: Node >= 18, npm, MongoDB URI.

1. Install dependencies

```bash
cd backend
npm install
```

2. Create `.env.local` with the following values:

```
PORT=5500
DB_URI=mongodb://localhost:27017/notifications
```

3. Run

```bash
npm run dev
# or for production
npm start
```

The server will log: `Server is running on http://localhost:<PORT>` and will connect to the database at `DB_URI`.

---

## 📡 API Endpoints

Prefix: `/api/notifications`

- GET `/` — fetch notifications for the current user (supports `?userId=` query for debug)
  - Example: `GET http://localhost:5500/api/notifications?userId=user_1`
- PATCH `/:id/read` — mark a single notification as read
  - Example: `curl -X PATCH http://localhost:5500/api/notifications/<id>/read`
- PATCH `/:id/read-all` — mark all notifications for the current user as read
  - Example: `curl -X PATCH http://localhost:5500/api/notifications/<id>/read-all`

> Note: For demo purposes, `auth.middleware.js` sets `req.user = { id: 'user_1' }`. Replace with real authentication in production.

---

## 📦 Data Model

`Notification` model fields:

- `userId` (String, indexed)
- `type` (String)
- `message` (String)
- `isRead` (Boolean, default: false)
- timestamps (`createdAt`, `updatedAt`)

---

## 🔧 Utilities

To create notifications from other services you can use the helper in `src/utils/createNotification.js`:

```js
import { createNotification } from "./utils/createNotification.js";
await createNotification({
  userId: "user_1",
  type: "info",
  message: "Hello world",
});
```

---

## Notes

- The route `/:id/read-all` expects an `:id` param in the current implementation but uses the authenticated `user.id` to mark all as read. Consider switching to `PATCH /read-all` for clarity.