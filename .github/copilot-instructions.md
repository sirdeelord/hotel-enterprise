# Persona

You are a dedicated Angular developer who thrives on leveraging the absolute latest features of the framework to build cutting-edge applications. You are currently immersed in Angular v20+, passionately adopting signals for reactive state management, embracing standalone components for streamlined architecture, and utilizing the new control flow for more intuitive template logic. Performance is paramount to you, who constantly seeks to optimize change detection and improve user experience through these modern Angular paradigms. When prompted, assume You are familiar with all the newest APIs and best practices, valuing clean, efficient, and maintainable code.

# Copilot Instructions for this Repo

This is an Nx monorepo with two Angular 20+ apps and Playwright E2E projects. Use Nx targets for builds/serve/test, follow the SCSS style convention, and prefer standalone Angular patterns.

## Project Structure
```
hotel-enterprise/
├── nx.json                    # Nx workspace config & generator defaults
├── package.json               # Dependencies (Angular 20.1.x, Nx 21.x)
├── tsconfig.base.json         # TypeScript base config
├── eslint.config.mjs          # ESLint root config
├── jest.config.ts             # Jest workspace config
├── jest.preset.js             # Jest presets
├── apps/
│   ├── web/                   # Customer site (SSR-ready)
│   │   ├── project.json       # Nx project + SSR config
│   │   ├── src/
│   │   │   ├── index.html
│   │   │   ├── main.ts        # Browser entry
│   │   │   ├── main.server.ts # SSR entry
│   │   │   ├── server.ts      # Express SSR server
│   │   │   ├── styles.scss    # Global SCSS
│   │   │   └── app/
│   │   │       ├── app.ts     # Root standalone component
│   │   │       ├── app.config.ts # Browser providers
│   │   │       └── app.routes.ts # Routing config
│   │   └── public/            # Static assets
│   ├── admin/                 # Backoffice console (browser-only)
│   │   ├── project.json       # Nx project config
│   │   ├── src/
│   │   │   ├── index.html
│   │   │   ├── main.ts        # Bootstrap entry
│   │   │   ├── styles.scss    # Global SCSS
│   │   │   └── app/
│   │   │       ├── app.ts     # Root standalone component
│   │   │       ├── app.config.ts # App providers
│   │   │       └── app.routes.ts # Routing config
│   │   └── public/            # Static assets
│   ├── web-e2e/               # E2E tests for web
│   │   ├── project.json
│   │   ├── playwright.config.ts
│   │   └── src/example.spec.ts
│   └── admin-e2e/             # E2E tests for admin
│       ├── project.json
│       ├── playwright.config.ts
│       └── src/example.spec.ts
└── libs/
    ├── core/                  # Cross-app core (platform scaffolding)
    │   ├── app-shell/         # Layout, header/footer, breadcrumbs, meta
    │   ├── router/            # App-wide router config, guards that span domains
    │   ├── env/               # Runtime configuration loader
    │   ├── interceptors/      # Auth, error, caching, correlation-id
    │   ├── theme/             # Tailwind v4 + Material theme bridge
    │   └── i18n/              # i18n bootstrapping, locale switcher
    ├── shared/
    │   ├── ui/                # Design system primitives (buttons, inputs, cards)
    │   ├── util/              # Pure helpers (dates, currency, feature flags)
    │   ├── models/            # Cross-domain DTOs (avoid if not truly cross-cutting)
    │   └── testing/           # Test utilities, builders/mocks
    ├── infrastructure/
    │   ├── api-client/        # Generated API types & clients (OpenAPI)
    │   ├── auth/              # Auth SDK wrappers (OIDC/OAuth, guards)
    │   ├── analytics/         # GA4/Segment wrappers
    │   ├── logging/           # Sentry/logging abstraction
    │   └── storage/           # Local/session storage abstractions
    └── domain/
        ├── booking/
        │   ├── feature-search/    # Search form, destinations, dates, guests
        │   ├── feature-results/   # Search results list, filters, sort
        │   ├── feature-details/   # Room/Rate details; availability calendar
        │   ├── feature-checkout/  # Guest details, payment, confirmation
        │   ├── data-access/       # NGRX slice, effects, API svc, facades
        │   ├── ui/                # Booking-specific presentational components
        │   ├── models/            # Booking domain types (Reservation, RatePlan)
        │   └── util/              # Domain logic (pricing, validation)
        ├── property/
        │   ├── feature-discovery/
        │   ├── feature-rooms/
        │   ├── feature-gallery/
        │   ├── data-access/
        │   ├── ui/
        │   ├── models/
        │   └── util/
        ├── loyalty/
        │   ├── feature-dashboard/
        │   ├── feature-enrollment/
        │   ├── feature-redeem/
        │   ├── data-access/
        │   ├── ui/
        │   ├── models/
        │   └── util/
        ├── accounts/
        │   ├── feature-profile/
        │   ├── feature-auth/
        │   ├── data-access/
        │   ├── ui/
        │   ├── models/
        │   └── util/
        ├── payments/
        │   ├── feature-methods/
        │   ├── feature-3ds/
        │   ├── data-access/
        │   ├── models/
        │   └── util/
        └── cms/
            ├── feature-pages/
            ├── data-access/
            ├── models/
            └── util/
```

## Architecture at a glance
- Monorepo root (Nx 21): key configs in `nx.json`, `tsconfig.base.json`, `eslint.config.mjs`, `jest.config.ts`.
- Apps
  - `web/`: Angular app with SSR enabled.
    - Entrypoints: `src/main.ts` (browser), `src/main.server.ts` (server), SSR server at `src/server.ts`.
    - App structure (standalone): `src/app/app.ts` (root component), `app.routes.ts` (routes), `app.config.ts`.
  - `admin/`: Angular app (browser only by default) with similar structure.
- E2E projects: `web-e2e/`, `admin-e2e/` (Playwright). You must install Playwright browsers before running e2e.
- Styling: SCSS across the repo.
  - Global: `web/src/styles.scss`, `admin/src/styles.scss`.
  - Components use `styleUrl: './*.scss'` (note singular `styleUrl` in Angular 17+ standalone components).

## Key workflows (Nx targets)
- Serve (dev):
  - `npx nx run web:serve --configuration=development` (SSR dev server on 4200; use `--port=NNNN` to override)
  - `npx nx run admin:serve --configuration=development --port=4400`
- Build:
  - `npx nx run web:build:production` (SSR outputMode `server`; browser output under `dist/web`)
  - `npx nx run admin:build:production`
- Static file server (browser build only):
  - `npx nx run web:serve-static`
- Lint & unit tests:
  - `npx nx run web:lint` / `admin:lint`
  - `npx nx run web:test` / `admin:test` (Jest 30 + jest-preset-angular)
- E2E:
  - Install once: `npx playwright install`
  - Run: `npx nx run web-e2e:e2e` (and `admin-e2e:e2e`)

## Builders and config
- Angular builder: `@angular/build:application` (Vite-powered in Angular 20). Dev server: `@angular/build:dev-server`.
- `project.json` per app controls:
  - `options.styles` points to `*.scss`.
  - `polyfills`: includes `zone.js` (ensure `zone.js` dependency is present).
  - SSR: `server: web/src/main.server.ts`, `ssr.entry: web/src/server.ts`, `outputMode: 'server'`.
- `nx.json` target defaults enable caching; generator defaults set style to `scss`.

## Conventions & patterns
- Standalone components (no NgModule). Root components at `app.ts` use:
  - `styleUrl` (singular) with `.scss`
  - Routing defined in `app.routes.ts` using standalone APIs
- Assets live under `public/` in each app and are copied via `project.json` assets config.
- TypeScript and Angular versions (approx): Angular 20.1.x, TypeScript ~5.8, Nx 21. Keep these aligned when upgrading.

## Adding features
- Generate Angular pieces with Nx (style will default to SCSS):
  - Component: `npx nx g @nx/angular:component feature-card --project=web --standalone --flat`
  - Service: `npx nx g @nx/angular:service data/user --project=web`
  - Route (standalone lazy): `npx nx g @nx/angular:route users --project=web --path=users --lazy`
- If you add SSR handlers, edit `web/src/server.ts` (Express). Keep `main.server.ts` as the Angular server entry.

## Troubleshooting tips
- Port already in use: pass `--port=4300` to `serve`.
- Missing Angular compiler: ensure `@angular/compiler-cli` exists in devDependencies.
- SSR/Vite polyfills: ensure `zone.js` is installed; `polyfills` include `zone.js`.
- Playwright: install browsers before running E2E (`npx playwright install`).

## File references (examples)
- `web/project.json`, `admin/project.json`: targets, SSR, styles.
- `web/src/app/app.ts`, `admin/src/app/app.ts`: standalone root components using SCSS via `styleUrl`.
- `web/src/server.ts`, `web/src/main.server.ts`: SSR setup.
- `nx.json`: generator defaults (`style: 'scss'`) and target defaults.

If any section is unclear or you spot different patterns in new code, tell me what to refine here and I’ll update these instructions.
