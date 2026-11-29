![RailMate Docs](docs/static/readme-header.png)

# RailMate Bangladesh: Documentation

Documentation for **RailMate**, a Bangladesh Railway companion app for Android: timetables, fares, a 3D live train map, Dhaka Metro Rail tools, community reports, alarms and rewards.

- App: [Google Play](https://play.google.com/store/apps/details?id=com.railmate.bd)
- Website: [railmatebd.com](https://railmatebd.com)
- Docs: [docs.railmatebd.com](https://docs.railmatebd.com)

## What this repo contains

The public user guide, built with [Retype](https://retype.com). It explains every feature, its limits and how your data is handled, so people know what to expect before installing.

## Structure

```
railmate-docs/
├── docs/
│   ├── index.md                  # Home
│   ├── getting-started.md        # Install, sign-in, first journey
│   ├── features/
│   │   ├── index.md              # All features and status
│   │   ├── search-and-planning.md
│   │   ├── live-map.md
│   │   ├── dhaka-metro.md
│   │   ├── community.md
│   │   ├── station-board.md
│   │   ├── lost-and-found.md
│   │   ├── alerts-and-alarms.md
│   │   ├── rewards.md
│   │   ├── pro-and-ads.md
│   │   └── settings.md
│   ├── website.md                # railmatebd.com and app vs website
│   ├── privacy-and-safety.md
│   ├── limitations.md
│   ├── faq.md
│   ├── changelog.md
│   └── static/                   # Logo and favicon
├── retype.yml                    # Site configuration
└── package.json
```

## Local development

Requires Node.js 18 or later.

```bash
git clone git@github.com:najmulhasandev/railmate-docs.git
cd railmate-docs
npm install
npm start
```

Open `http://localhost:5000`. The site reloads when you edit a `.md` file.

## Build

```bash
npm run build
```

The static site is written to `.retype/`.

## Deploy (Vercel)

Import the repo and use:

| Setting | Value |
|---|---|
| Install Command | `npm install` |
| Build Command | `npm run build` |
| Output Directory | `.retype` |

Every push to `main` redeploys. If you use a different domain, update `url` in `retype.yml`.

## Writing rules

- Describe only what the current release does. Mark anything estimated, limited or not delivered as such.
- Bump the version in `docs/index.md` and add a row to `docs/changelog.md` only once the release is live on Google Play.
- Keep internal details (database tables, server thresholds, anti-fraud rules) out of these pages.
