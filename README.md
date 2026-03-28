# Robfej Express Logistics

Multi-platform logistics management platform built with Node.js, React, and Flutter.

## Project overview

This monorepo contains three applications:

- **Backend** ([backend/](backend/)) — Express.js REST API server (port 5000)
- **Admin Dashboard** ([admin-dashboard/](admin-dashboard/)) — React + Vite web UI (port 5173)
- **Mobile App** ([mobile-app/](mobile-app/)) — Flutter cross-platform app

## Quick Start (local development)

### 1. Start the backend
```bash
cd backend
npm install
npm run dev
```
✅ Server runs on `http://localhost:5000`

### 2. Start the admin dashboard
```bash
cd admin-dashboard
npm install
npm run dev
```
✅ Dashboard runs on `http://localhost:5173`

### 3. Run the mobile app
```bash
cd mobile-app
flutter pub get
flutter run
```

### 4. Verify connectivity
```bash
# From repo root
node tools/check_endpoints.js
```
Or from `backend/`:
```bash
npm run check:endpoints
```

## Architecture & Integration

- **Backend** listens on `http://localhost:5000` and serves JSON/REST APIs
- **Admin Dashboard** calls the backend via `src/services/api.js` using the `VITE_API_BASE` environment variable
- **Mobile App** calls the backend via `lib/client/api_client.dart` (HTTP client)
- **CORS** is enabled on the backend — no proxy needed for local dev

### API Contract

All apps call the same backend endpoints:

```
GET /api/health
```
Returns:
```json
{
  "status": "ok",
  "uptime": 123.45,
  "time": "2026-01-22T12:00:00.000Z"
}
```

## Environment setup

Each app has an `.env.example` file. Copy and customize as needed:

- [backend/.env.example](backend/.env.example)
- [admin-dashboard/.env.example](admin-dashboard/.env.example)

## Development workflow

### Backend
- Run: `npm run dev` (auto-reload via nodemon)
- Test endpoints: `npm run check:endpoints`
- See [backend/README.md](backend/README.md) for details

### Admin Dashboard
- Run: `npm run dev` (Vite dev server)
- Build: `npm run build`
- See [admin-dashboard/README.md](admin-dashboard/README.md) for details

### Mobile App
- Run: `flutter run`
- Build: `flutter build apk` (Android) or `flutter build ios` (iOS)
- See [mobile-app/README.md](mobile-app/README.md) for details

## Project structure conventions

- **Backend routes**: add files under `src/routes/`, call them from `server.js`
- **Backend logic**: organize business logic in `src/controllers/`
- **Frontend API calls**: centralize in `src/services/` (React) or `lib/client/` (Flutter)
- **Environment variables**: use `.env` files, see `.env.example` for reference

## Common tasks

### Add a new backend route
1. Create `backend/src/routes/shipments.js` with your handlers
2. Import and mount in `backend/server.js`: `app.use('/api', require('./src/routes/shipments'))`
3. Test with `npm run check:endpoints` or `curl http://localhost:5000/api/<route>`

### Add a new React component/page
1. Create in `admin-dashboard/src/pages/` or `admin-dashboard/src/components/`
2. Import in the page that needs it
3. API calls should go through `admin-dashboard/src/services/api.js`

### Call backend from Flutter
1. Use `ApiClient.getHealth()` (or add new methods)
2. Handle async/await and errors
3. For Android emulator, replace `localhost` with `10.0.2.2`

## Scripts & commands

### Backend
- `npm start` — Production server
- `npm run dev` — Dev server with auto-reload
- `npm run check:endpoints` — Test backend and frontend connectivity

### Admin Dashboard
- `npm run dev` — Vite dev server
- `npm run build` — Production build
- `npm run preview` — Preview production build

### Mobile App
- `flutter run` — Run on device/emulator
- `flutter build apk` — Android build
- `flutter build ios` — iOS build
- `flutter pub get` — Get dependencies

## Notes

- **No test/CI setup** yet — be conservative and test manually before committing
- **CORS enabled** on backend — no proxy needed for local dev
- **Hot reload** available in React (Vite HMR) and Flutter (`r` key in terminal)
- **Environment-specific config** — use `.env` files and build flavors for different environments

## Troubleshooting

**Backend won't start?**
- Check port 5000 is not in use: `lsof -i :5000` or `Get-NetTCPConnection -LocalPort 5000` (Windows)
- Ensure dependencies are installed: `npm install`

**Admin Dashboard won't start?**
- Check port 5173 is not in use
- Ensure dependencies are installed: `npm install`
- Clear Vite cache: `rm -rf node_modules/.vite`

**Mobile app can't reach backend?**
- On Android emulator: use `10.0.2.2` instead of `localhost`
- On physical device: use your machine's local IP (e.g., `192.168.1.100`)

---

For more details, see the individual README files in each app folder.
