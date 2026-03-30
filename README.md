# Constellation Focus

A playful pomodoro + mood check-in app where each completed focus session adds a glowing “star” to a personal constellation, forming lines into named patterns based on streaks and session types. Users can start/pause timers, tag sessions (study, creative, chores), log a 1–5 mood/energy rating, and review a simple dashboard showing weekly focus minutes and constellation growth. Everything runs client-side with localStorage, using modular components for Timer, Session Tagging, Mood Slider, Constellation Canvas, and Stats/History views.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
