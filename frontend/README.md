# Notification System — Frontend ✨

This is the React + TypeScript frontend for the Notification System demo. Built with Vite for fast refresh and a minimal component set to list, preview, and mark notifications as read.

---

## 🧩 Stack

- React 19 + TypeScript
- Vite for bundling
- Tailwind + utility components

---

## 🚀 Development

1. Install dependencies

```bash
cd frontend
npm install
```

2. Run dev server

```bash
npm run dev
```

Open the app (default Vite port 5173). The frontend expects the backend API at `http://localhost:5500` by default — see `src/api/notifications.ts` and update if your backend runs on a different port.

---

## API Integration

Endpoints used by the frontend:

- GET `/api/notifications?userId=<id>` — fetch notifications
- PATCH `/api/notifications/:id/read` — mark one as read
- PATCH `/api/notifications/:id/read-all` — mark all as read

Tip: There is a small typo in the current `src/api/notifications.ts` implementation for `markAsRead` (`notifications`). Update it to:

```ts
export const markAsRead = async (id: string) => {
  await fetch(`http://localhost:5500/api/notifications/${id}/read`, {
    method: "PATCH",
  });
};
```

---

## 🧪 Notes & Known Issues

- Auth is stubbed on the backend (dummy user). Replace `auth.middleware.js` with your real auth flow for production.
- No optimistic UI handling currently; marking as read refreshes from the API.

---

## Contributing

PRs welcome — please add tests or a short description of changes.