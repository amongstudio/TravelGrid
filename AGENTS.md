# AGENTS.md

## Cursor Cloud specific instructions

### Services Overview

TravelGrid is a React + Express travel platform with MongoDB. Two main services:

| Service | Directory | Dev Command | Port |
|---------|-----------|-------------|------|
| Backend (Express + Socket.IO) | `Server/` | `npm run dev` | 5000 |
| Frontend (Vite + React) | `client/` | `npm run dev` | 5173 |

### Starting Services

1. **MongoDB** must be running before the backend starts. Start with:
   ```
   mongod --dbpath /data/db --logpath /var/log/mongodb/mongod.log --fork
   ```

2. **Backend**: `cd Server && npm run dev` (uses nodemon for hot reload)

3. **Frontend**: `cd client && npm run dev` (Vite proxies `/api` to localhost:5000)

### Environment Files

- `Server/.env` requires `MONGODB_URI` and `JWT_SECRET` at minimum. For local dev: `MONGODB_URI=mongodb://localhost:27017/travelgrid`
- `client/.env` needs `VITE_API_URL=http://localhost:5000/api` for API calls.
- Many optional API keys (Gemini, RapidAPI, AviationStack, etc.) — app works without them; only specific features fail.

### Non-obvious Gotchas

- The backend `index.js` registers routes **twice** (inside `startApp()` and at module level). This is a known codebase issue — don't be confused by duplicate route registrations.
- `req.user` from the auth middleware contains `{ id, role, isEmailVerified }` only — NOT `_id`, `userId`, `email`, or `name`. Many controllers reference wrong fields.
- ESLint exits with code 1 due to ~200+ pre-existing errors (mostly `no-unused-vars`). This is normal for this codebase.
- The frontend build (`npm run build`) succeeds despite lint errors.
- The `Server/` directory is capitalized (not `server/`).
- No systemd in the cloud VM — MongoDB must be started with `--fork` or in a tmux session.

### Lint / Test / Build

- **Frontend lint**: `cd client && npm run lint` (ESLint 9 flat config)
- **Frontend build**: `cd client && npm run build`
- **Backend test**: `cd Server && npm test` (Jest — but no `jest` in devDependencies and no test files exist)
- **Backend start**: `cd Server && npm run dev`
