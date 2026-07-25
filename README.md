# Insta Insights

**Author:** Parth Mishra ([github.com/parthmishra9942](https://github.com/parthmishra9942))

A full-stack, license-gated mobile analytics application — an Instagram-style
app with an editable engagement dashboard, backed by a Node.js/Express API
with an admin panel for managing access. Built as a pnpm-workspaces monorepo
with a React Native (Expo) frontend and a TypeScript backend.

---

## What it does

Insta Insights lets a user view and edit Instagram-style engagement metrics
(views, likes, comments, shares) through a native-feeling mobile app, with
derived analytics (reach, audience breakdown, engagement rate) generated
deterministically from those core numbers. Access to the app is gated by a
server-issued license key, managed through a dedicated admin dashboard.

## Architecture

- **Mobile client**: React Native (Expo), Expo Router (file-based routing), TypeScript, React Context, custom SVG charts (react-native-svg), expo-video, expo-image-picker, AsyncStorage
- **Backend**: Node.js, Express, TypeScript — JWT authentication, license key generation/validation/revocation, server-rendered admin dashboard
- **Database**: PostgreSQL (hosted on Supabase)
- **Deployment**: Render, public HTTPS endpoint
- **Monorepo**: pnpm workspaces, TypeScript project references (composite builds)

## Key technical work

### Backend / API
- Designed and built a license-key system: key generation, validation, and revocation endpoints.
- Built a JWT-authenticated admin dashboard (server-rendered HTML/JS) for generating and managing license keys without needing a CLI.
- Deployed on Render with a public HTTPS endpoint, structured as a pnpm workspaces monorepo with TypeScript project references.

### Mobile app
- License-gated app-unlock flow with device fingerprinting.
- A custom video reel player (play/pause, tap to seek) with an inline "edit stats" mode for engagement metrics.
- A media-upload flow that reads a picked video's real duration for use elsewhere in the app.
- An editable, Instagram-style profile screen: photo upload, inline-editable bio/name/stats, and a dedicated Edit Profile screen.

### Data visualization / algorithms
- A "nice number" axis-scaling algorithm built from scratch (no charting library) that generates human-readable chart tick marks adapting to the magnitude of the data (e.g. a max of 200 produces ticks at 50/100/150/200; a max of 15,000 produces ticks at 5,000/10,000/15,000).
- Custom SVG line and area charts (react-native-svg), including a retention/watch-time curve that dynamically scales its x-axis to each video's actual duration.

### Data architecture
- Core engagement metrics are edited in one place; derived analytics (reach, audience breakdown, engagement rate) are generated deterministically from those core numbers, keeping the two always in sync.
- A schema-drift-safe persistence layer: older saved records are automatically backfilled with new fields instead of crashing when the data model evolves.

## A production issue I found and fixed

While working on the deployed version, I discovered that a real database
password and API secret had been committed to a public GitHub repository.
I rotated the exposed credentials and rewrote the git history to permanently
remove the exposure, rather than just patching forward. I also independently
root-caused two separate deployment-blocking bugs after release: a hardcoded
local-IP address that silently broke license activation once the app left
my development machine, and a missing environment variable that was quietly
breaking the login flow in production.

## Status

This is an active, evolving personal project — not yet published to an app
store or used by external users. It's the flagship project in my portfolio
as a final-year B.Tech CSE (AI & ML) student.

## License

MIT — see LICENSE.
