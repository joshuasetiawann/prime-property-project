<div align="center">

# 🏡 Prime Property

**A property website and an internal listing workspace for agents.**

![Next.js 16](https://img.shields.io/badge/Next.js-16-111827?style=flat&logo=nextdotjs&logoColor=white)
![React 19](https://img.shields.io/badge/React-19-149ECA?style=flat&logo=react&logoColor=white)
![TypeScript 5](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat&logo=typescript&logoColor=white)

</div>

---

Prime Property pairs a public real-estate catalog with an agent portal. Visitors can browse and filter listings; staff can review properties, while superadmins manage listings, administrator accounts, and audit history. The interface uses Indonesian, Rupiah prices, and Jakarta time.

![Prime Property public homepage](docs/screenshots/overview.png)

*Public demo homepage captured on December 6, 2026. Property artwork is bundled demonstration imagery.*

## Explore the app

| Area | Features |
| --- | --- |
| Public website | Home, property catalog, listing detail, company profile, and contact form |
| Catalog | Search, filters, sorting, and pagination |
| Agent portal | Dashboard, listing detail, and role-aware actions |
| Superadmin | Create/edit/delete properties, manage admins, and inspect audit events |

## Run locally

Use Node.js compatible with the pinned Next.js 16 release and npm.

```bash
git clone https://github.com/joshuasetiawann/prime-property-project.git
cd prime-property-project
npm ci
npm run dev
```

Open **http://localhost:3000**. The demo seeds its own data and does not require an external database.

| Page | Path |
| --- | --- |
| Property catalog | `/properti` |
| Agent sign-in | `/agent/login` |
| Agent dashboard | `/agent/dashboard` |

The login page provides demo-account autofill. Demo credentials are documented in the [original setup guide](README.id.md).

## Data and deployment status

The current store is **in memory**, held on `globalThis` for development reloads. It is not a persistent production database: restarting the process loses edits, and separate server instances do not share state. Replace this store and the seeded demo accounts before using the app for real agency records.

Bundled property images are demonstration artwork. Replace them with actual listing photographs for a real deployment. The contact form and listing workflows should be reviewed with the intended backend before launch.

## Development

| Command | Purpose |
| --- | --- |
| `npm run dev` | Development server |
| `npm run build` | Production build |
| `npm start` | Serve the build |
| `npm run lint` | ESLint checks |

Built with Next.js App Router, React, TypeScript, Tailwind CSS, and bcryptjs.

- `src/app/`: public pages, agent portal, and API routes.
- `src/components/portal/`: listing forms, tables, and account controls.
- `src/lib/store.ts`: demo data store.
- `src/lib/auth.ts`: session and role handling.
- `public/properties/`: bundled demonstration images.

See [README.id.md](README.id.md) for the full route map, data fields, and design notes.
