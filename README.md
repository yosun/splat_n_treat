https://devpost.com/software/splat-n-treat


# 🎃 Splat ’n’ Treat

**Splat ’n’ Treat** is a browser-based **Gaussian splat world viewer** with spatial “treat” placement:

- Load neural 3D worlds (`.spz` splats)
- Walk around in first person
- Drop 3D “treats” and messages into the scene
- Share a link so others can explore exactly what you decorated

Under the hood it uses **SparkJS + Three.js** for rendering, a **vanilla JS viewer** for WebGL/WASM, and a small **React front-end** for world selection and deep links.

---

## ✨ Features

- **Neural 3D world viewer**
  - Loads `.spz` Gaussian splat scenes
  - Basic WASD + mouse look navigation
  - Loading progress UI and WebGL diagnostics

- **Treat placement & editing**
  - “Quick preset” treats (e.g. geomarker pin, message-in-a-bottle)
  - Custom GLB treat support (URL-based)
  - Up to 280-character messages per treat
  - Edit mode with drag, reset, copy, delete, and save

- **Shareable scenes**
  - “Share” dialog with a copyable permalink
  - Shared scenes restore:
    - The base world
    - All placed treats
    - Camera starting position / orientation (where applicable)

- **Camera calibration tools**
  - Live position & rotation readout
  - Keyboard shortcuts:
    - `C` – Copy position
    - `V` – Copy full config
    - `R` – Reset to origin
  - “Copy startPosition” helper for authoring new worlds

- **Cloud-backed storage (via AWS)**
  - Scenes and treats backed by S3
  - Anonymous access via Cognito Identity Pool
  - `.env` wiring for region / bucket / identity pool

---

## 🧱 Architecture Overview

This repo is a **pnpm monorepo**:

- **`apps/splat-and-treat`**  
  React + Vite front-end and the vanilla SparkJS viewer:
  - `src/App.tsx`:
    - World selection UI
    - Redirects to `viewer.html` with query params
  - `public/viewer.html`:
    - Main 3D viewer UI (SparkJS + Three.js)
    - Treat placement, editing, share dialog, camera tools
  - `public/webgl-test.html`:
    - Simple WebGL capability check

- **`packages/skeleton`**  
  Shared types and configuration:
  - `World` type (id, name, `spzUrl`, `thumbnail`, `startPosition`, `flipY`, `defaultTreat`, etc.)
  - World registry used by `WorldSelector` in the app

- **`aws/`**  
  Infra & deployment scripts (CloudFront + S3), used by `scripts/deploy.sh` and the `deploy:prod` script.

- **Root config**
  - `package.json`: monorepo scripts and tooling
  - `pnpm-workspace.yaml`: workspace definition
  - `.env.example`: AWS / Stripe / AI3D / app URL configuration
  - `TROUBLESHOOTING.md`: WebGL & WASM troubleshooting guide
  - `FIXES_APPLIED.md`: changelog-style record for infra / WASM fixes

### React shell vs. vanilla viewer

SparkJS embeds WASM in a way that doesn’t play nicely with typical React/Vite bundling. The architecture splits responsibilities:

- **React app** (`/`):
  - Renders world list and selection
  - Encodes selection into URL query params
  - Redirects the browser to `/viewer.html?...`

- **Vanilla viewer** (`/viewer.html`):
  - Reads query params (world URL, name, thumbnail, camera, treats, flip settings)
  - Boots SparkJS + Three.js directly in the browser
  - Handles loading, rendering, treat placement, editing, and sharing

This separation avoids the Vite/WASM header-size issues while keeping a nice React-based world picker.

---

## 📂 Monorepo Layout

```text
splat_n_treat/
├── .agent/                 # Agent / tooling configs
├── .kiro/                  # Kiro spec & steering docs (AI coding assistant)
├── apps/
│   └── splat-and-treat/
│       ├── public/
│       │   ├── index.html
│       │   ├── viewer.html       # Vanilla SparkJS viewer UI
│       │   └── webgl-test.html   # WebGL capability test
│       └── src/
│           ├── App.tsx           # World selection + redirect to viewer
│           ├── main.tsx
│           └── components/
├── aws/                     # Infra & CloudFront/S3 scripts
├── packages/
│   └── skeleton/            # Shared types and world definitions
├── scripts/
│   └── deploy.sh            # Deploy to CloudFront / S3
├── .env.example
├── TROUBLESHOOTING.md
├── FIXES_APPLIED.md
├── package.json             # Monorepo root
└── pnpm-workspace.yaml
```

---

## 🚀 Getting Started

### 1. Prerequisites

- **Node** `>= 18`
- **pnpm** (recommended for workspaces)  
  ```bash
  corepack enable   # optional if you want Node to manage pnpm
  ```

### 2. Install dependencies

From the repository root:

```bash
pnpm install
```

### 3. Run the dev server

```bash
pnpm dev
# which runs: pnpm --filter splat-and-treat dev
```

Then open:

- App shell: `http://localhost:5173/`
- Viewer (direct): `http://localhost:5173/viewer.html`
- WebGL test: `http://localhost:5173/webgl-test.html`

### 4. Build and preview

```bash
# Build all workspaces
pnpm build

# Or just the app:
pnpm --filter splat-and-treat build

# Preview the built app
pnpm --filter splat-and-treat preview
```

---

## ⚙️ Configuration (.env)

Copy `.env.example` to `.env` in the repo root and fill in values:

```bash
cp .env.example .env
```

Then edit:

```dotenv
# AWS Configuration (for S3 scene storage)
VITE_AWS_REGION=us-east-1
VITE_AWS_COGNITO_IDENTITY_POOL_ID=us-east-1:xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
VITE_AWS_S3_BUCKET=splat-and-treat-scenes

# Stripe Configuration (for token purchases – optional / future use)
VITE_STRIPE_PUBLISHABLE_KEY=pk_test_xxxxxxxxxxxxxxxxxxxxxxxx

# AI3D Service Configuration (optional)
VITE_AI3D_API_URL=https://api.example.com/ai3d
VITE_AI3D_API_KEY=your-api-key-here

# Application Configuration
VITE_APP_URL=http://localhost:5173
```

At minimum, set:

- `VITE_AWS_REGION`
- `VITE_AWS_COGNITO_IDENTITY_POOL_ID`
- `VITE_AWS_S3_BUCKET`
- `VITE_APP_URL`

---

## 🌐 AWS & Storage

The app is designed to:

- Load **world splats** (`.spz`) from S3 or other HTTP-accessible URLs
- Save **user-created scenes** (world + treats + camera config) to an S3 bucket
- Access S3 via a **Cognito Identity Pool** (anonymous/unauthenticated role)

Infra is managed via:

- `aws/` scripts and configs
- `scripts/deploy.sh`
- `deploy:prod` script in root `package.json`:

```bash
pnpm deploy:prod
# runs: ./scripts/deploy.sh
```

Make sure your IAM roles, S3 CORS, and CloudFront distribution are configured as described in your infra notes (and update `FIXES_APPLIED.md` as you iterate).

---

## 🧪 Typical Workflow

1. **Pick a world** in the React app:
   - e.g. “Bonsai Garden” or other pre-configured scenes.
2. The app redirects to `viewer.html` with query params:
   - `url` – SPZ URL
   - `name` – display name
   - `thumb` – optional thumbnail
   - `px,py,pz` – starting camera position
   - `rx,ry` – starting camera rotation
   - `defaultTreat` – default treat filename
   - `flip` – whether to flip Y (for some SPZ exports)
3. **Walk around** with WASD + mouse.
4. Swap to **Treat mode**, drop markers or GLB treats, and attach messages.
5. Click **Share**, wait for “Saving scene…”, then **Copy** the generated link.
6. Anyone with that link lands in the same world, with your treats restored.

---

## 🩻 Troubleshooting

If you run into WebGL or WASM issues, check:

- [`TROUBLESHOOTING.md`](./TRO
