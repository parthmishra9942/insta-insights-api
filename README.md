<p align="center">
  <img src="docs/assets/banner.svg" alt="Insta Insights" width="100%">
</p>

<p align="center">
  <img alt="Expo" src="https://img.shields.io/badge/Expo-React%20Native-000020?logo=expo&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white">
  <img alt="Node" src="https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-Supabase-336791?logo=postgresql&logoColor=white">
  <img alt="JWT" src="https://img.shields.io/badge/Auth-JWT-d63aff?logo=jsonwebtokens&logoColor=white">
  <img alt="pnpm" src="https://img.shields.io/badge/pnpm-workspaces-F69220?logo=pnpm&logoColor=white">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-brightgreen">
</p>

# 📊 Insta Insights

**Author:** Parth Mishra ([github.com/parthmishra9942](https://github.com/parthmishra9942))

A full-stack, **license-gated mobile analytics app**: an Instagram-style experience with an editable engagement dashboard, backed by a Node.js/Express API and an admin panel for managing access. Built as a pnpm-workspaces monorepo with a React Native (Expo) frontend and a TypeScript backend.

> ℹ️ This is a personal portfolio project that works on **simulated, user-editable data**. It does not use the Instagram API and is not affiliated with or endorsed by Instagram or Meta.

---

## ✨ What it does

Insta Insights lets a user view and edit Instagram-style engagement metrics (views, likes, comments, shares) in a native-feeling mobile app. Derived analytics (reach, audience breakdown, engagement rate) are generated **deterministically** from those core numbers. Access to the app is gated by a **server-issued license key**, managed through a dedicated admin dashboard.

| 🔐 Licence gate | 📈 Analytics | 🛠️ Admin panel |
|---|---|---|
| Key activation with device fingerprinting | Editable views / likes / comments / shares | JWT-protected dashboard |
| Server-side validation and revocation | Derived reach, audience, engagement rate | Generate, list and revoke keys without a CLI |

## 🧭 How it fits together

```mermaid
flowchart LR
    A["📱 Expo app<br/>React Native + Expo Router"] -- "activate key + device id" --> B["🟢 Express API<br/>TypeScript"]
    B -- "validate / revoke" --> C[("🐘 PostgreSQL<br/>Supabase")]
    D["🧑‍💼 Admin dashboard<br/>server-rendered, JWT"] -- "generate / revoke keys" --> B
    B -- "licence OK" --> A
```

### 🔑 Licence flow

```mermaid
sequenceDiagram
    participant Admin
    participant API as Express API
    participant DB as PostgreSQL
    participant App as Mobile app
    Admin->>API: Log in (JWT) and generate key
    API->>DB: Store key (active)
    Admin-->>App: Share the key with the user
    App->>API: Activate(key, device fingerprint)
    API->>DB: Check key is active and not revoked
    DB-->>API: valid
    API-->>App: Access granted
    Admin->>API: Revoke key
    API->>DB: Mark revoked
    App->>API: Next validation
    API-->>App: Access denied
```

## 🏗️ Architecture

- 📱 **Mobile client**: React Native (Expo), Expo Router (file-based routing), TypeScript, React Context, custom SVG charts (react-native-svg), expo-video, expo-image-picker, AsyncStorage
- ⚙️ **Backend**: Node.js, Express, TypeScript - JWT authentication, license key generation/validation/revocation, server-rendered admin dashboard
- 🗄️ **Database**: PostgreSQL (hosted on Supabase)
- 🚀 **Deployment**: Render, public HTTPS endpoint
- 📦 **Monorepo**: pnpm workspaces, TypeScript project references (composite builds)

## 🛠️ Key technical work

### ⚙️ Backend / API
- Designed and built a license-key system: key generation, validation, and revocation endpoints.
- Built a JWT-authenticated admin dashboard (server-rendered HTML/JS) for generating and managing license keys without needing a CLI.
- Deployed on Render with a public HTTPS endpoint, structured as a pnpm workspaces monorepo with TypeScript project references.

### 📱 Mobile app
- License-gated app-unlock flow with device fingerprinting.
- A custom video reel player (play/pause, tap to seek) with an inline "edit stats" mode for engagement metrics.
- A media-upload flow that reads a picked video's real duration for use elsewhere in the app.
- An editable, Instagram-style profile screen: photo upload, inline-editable bio/name/stats, and a dedicated Edit Profile screen.

### 📉 Data visualization / algorithms
- A **"nice number" axis-scaling algorithm** built from scratch (no charting library) that generates human-readable chart tick marks adapting to the magnitude of the data (a max of 200 gives ticks at 50/100/150/200; a max of 15,000 gives 5,000/10,000/15,000).
- Custom SVG line and area charts (react-native-svg), including a retention/watch-time curve that dynamically scales its x-axis to each video's actual duration.

### 🧱 Data architecture
- Core engagement metrics are edited in one place; derived analytics are generated deterministically from them, so the two always stay in sync.
- A **schema-drift-safe persistence layer**: older saved records are automatically backfilled with new fields instead of crashing when the data model evolves.

## 🚑 A production issue I found and fixed

While working on the deployed version, I discovered that a real database password and API secret had been committed to a public GitHub repository. I rotated the exposed credentials and moved secrets to environment variables (see `.env.example`). I also root-caused two separate deployment-blocking bugs after release: a hardcoded local-IP address that silently broke license activation once the app left my development machine, and a missing environment variable that was quietly breaking the login flow in production.

## ⚡ Getting started

```bash
pnpm install
cp .env.example .env        # fill in DATABASE_URL and ADMIN_LICENSE_SECRET
pnpm --filter @workspace/api-server dev   # API
pnpm --filter @workspace/insta-insights exec expo start   # Expo app
```

> Package names above follow the folders in `artifacts/`; check each `package.json` for the exact scripts.

## 📌 Status

An active, evolving personal project - not published to an app store or used by external users. It is a flagship project in my portfolio as a final-year B.Tech CSE (AI & ML) student.

## 📄 License

MIT - see LICENSE.