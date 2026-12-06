# CampusAssist

**Campus errands, handled by the campus.** Students post a request, a fellow student picks it up, and helpers earn credits and ratings for every job done. Version 1 ships the **Parcel Pickup** module on an architecture built to add more services without touching the core.

**Live demo:** https://campusassist-9c37c.web.app/

## Features

- **Parcel pickup requests:** create, edit and track a request through its status flow (open → accepted → completed).
- **Open request board:** see what other students need and accept a request in one tap.
- **Per-request chat:** real-time messaging between requester and helper, backed by Firestore listeners.
- **Credits, ratings and leaderboard:** helpers earn credits and a rating for each completed request, and both roll up into a campus leaderboard.
- **Request history** and **live notifications** with a notification bell.
- **Polished, responsive UI:** glassmorphism design, dark and light themes, desktop sidebar and mobile tab bar.
- **Secure by design:** Firebase Auth with protected routes, plus Firestore and Storage security rules in the repo.

## Architecture

The app is split into a reusable **core** (auth, layout, routing, notifications, ratings, user profiles, shared components) and self-contained **modules**. Adding a new service such as food pickup or lost & found means adding a module, not refactoring the core.

```
apps/web/src/
├── core/                    # auth, router, layout, theme, notifications, ratings, users, components
└── modules/
    ├── auth/                # login and registration
    ├── dashboard/           # home dashboard
    ├── parcelAssistance/    # v1 service: requests, status flow, chat
    └── community/           # leaderboard, history, ratings
backend/                     # Express + Firebase Admin: visitor analytics API
firestore.rules · storage.rules · firestore.indexes.json
```

## Tech stack

| Layer | Used |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, React Router, Lucide icons |
| Backend | Firebase (Auth, Firestore, Storage, Hosting), Express + Firebase Admin analytics API |
| Quality | ESLint, Prettier, strict TypeScript |

## Run it locally

```bash
cd apps/web
npm install
cp .env.example .env.local   # fill in your Firebase project's web config
npm run dev                  # http://localhost:5173
```

Optional analytics API:

```bash
cd backend
npm install
npm start
```

The API needs a Firebase service account: either set `FIREBASE_SERVICE_ACCOUNT` to the key's JSON, or save the key as `backend/serviceAccountKey.json` (gitignored). Never commit it.

Checks (from the repo root):

```bash
npm ci
npm run lint
npm run build
```

## Roadmap

Food pickup, library help, lost & found, document collection and medicine pickup, each as a new module on the same core.
