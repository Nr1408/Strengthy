# Strengthy

Strengthy is a strength-focused workout tracker built for lifters. Log your training, follow routines, and see your progress without the noise of a social feed.

## What you can do

- Record workouts, exercises, sets, reps, and weights.
- Build reusable routines and use them to plan training.
- Track personal records and review exercise and workout history.
- Log cardio sessions alongside strength training.
- Use a responsive interface designed for web and mobile screens.

## Tech stack

- **Frontend:** React, TypeScript, and Vite
- **Backend:** Django and Django REST Framework
- **Authentication/data integrations:** Supabase

## Run the frontend

Requirements: Node.js and npm.

```bash
git clone https://github.com/Nr1408/Strengthy.git
cd Strengthy
npm install
npm run dev
```

By default, the frontend connects to the hosted Strengthy API. To use a different API, create `strenghty-frontend/.env.local` and set its base URL:

```dotenv
VITE_API_BASE=http://localhost:8000/api
```

If configuring Supabase authentication for your own environment, provide `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in the frontend environment. Never expose a Supabase service-role key in the frontend.

## Common commands

Run these from the repository root:

```bash
npm run build
npm --workspace=strenghty-frontend run lint
```

## Repository layout

- `strenghty-frontend/` — React web app and Capacitor configuration
- `backend/` — Django REST API
- `strenghty-expo/` — Expo app package
- `supabase/` — Supabase functions and configuration
- `supabase_migration/` — Supabase migration and integration artifacts
