# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Admin GUI for Fellesdatakatalog (FDK): a React SPA for managing harvest datasources (register, edit, delete, activate/deactivate, trigger harvesting, view harvest status) and, for system admins, delegations. It is a pure frontend; all data comes from the `fdk-harvest-admin` API and a few other FDK services. User-facing text is Norwegian.

## Commands

Node >= 22.15 (required by webpack-dev-server 6). Check `node -v` first: a shell defaulting to an older nvm version will fail in confusing ways.

```bash
npm install
npm start                    # webpack dev server on http://localhost:8137
npm run type:check           # tsc (dev server uses transpileOnly; type errors show via fork-ts-checker)
npm run lint:project         # eslint over ts/tsx/js/json/html
npm run lint:project:fix
npm test                     # jest (ts-jest, config in jest.config.js, setup in test/config/setup.ts)
npx jest path/to/file.test.tsx       # single test file
npx jest -t 'test name'              # single test by name
npm run test:coverage
npm run build:prod           # outputs to dist/
docker compose up -d --build # production nginx image on http://localhost:8137
```

There are currently no test files in the repo. Note that `jest.config.js` sets a **100% global coverage threshold**, and the husky pre-commit hook runs `lint-staged` and then `npm run test:coverage`, so adding a first test will make commits fail until coverage is complete.

Git hooks (husky):
- `commit-msg`: commitlint with `@commitlint/config-conventional`, so commit messages must be conventional (`fix: ...`, `chore: ...`, `feat: ...`).
- `pre-push`: `check-audit --production --audit-level=moderate` (from the globally installed `npm-audit-resolver`). The Docker build runs the same check and fails on unresolved advisories. Accepted advisories are recorded in `audit-resolve.json`. Vulnerable transitive deps are usually fixed with entries in `package.json` `overrides`. An override for a package that is also a direct dependency must reference it as `"$name"` (e.g. `"axios": "$axios"`), or every npm command fails with `EOVERRIDE`. Overrides go stale when the parent package is upgraded, so check them when bumping majors (a leftover `webpack-dev-middleware` override once broke the dev server).

## Architecture

**Entrypoints** (`webpack/base.config.ts`): two bundles.
- `src/entrypoints/main`: the app. `App` wraps `ThemeProvider` (from `@fellesdatakatalog/theme`) → Redux `Provider` → `AuthProvider` → `Router`.
- `src/entrypoints/auth`: a tiny bundle emitted as `silent-check-sso.html` for Keycloak's silent SSO check.

**Runtime config**: `src/env.ts` reads `window.env`, which is set by `/config.js`. In production, `entrypoint.sh` generates `config.js` from `config.template.js` with `envsubst` at container start, so the same image serves every environment. In dev, the dev server returns 204 for `/config.js` and `env.ts` falls back to hardcoded **staging** URLs. A new env var must be added in four places: `src/types/env.d.ts`, the fallback in `src/env.ts`, `config.template.js`, and `docker-compose.yml`.

**Auth**: `src/lib/auth/auth.ts` is a facade over `keycloak-js`. A singleton is created in `src/services/auth-service.ts` (client id `fdk-admin-gui`). `AuthProvider` initialises it with `loginRequired: true` and renders nothing until that finishes. Permissions come from the token's `authorities` claim, a comma-separated list of `resource:resourceId:role` (for example `organization:<orgnr>:admin`, `system:root:admin`). Components get the service through the `withAuth` HOC (`authService` prop). `ProtectedRoute` requires system admin or any organization write permission, and `/delegations` additionally requires system admin.

**State: Redux + redux-saga + Immutable.js, organised by "with-*" HOC features.** Each feature in `src/components/with-*/` (and `organization-finder/`) has:
- `redux/action-types.ts`, `redux/actions.ts` (plain action creators, `*_REQUESTED` / `*_SUCCEEDED` / `*_FAILED`), `redux/reducer.ts` (state is an Immutable `Map`, built with `fromJS`), and `redux/saga.ts` (`takeLatest` watchers that do the HTTP calls with axios).
- `index.tsx`: a HOC that `connect`s the slice, converts Immutable values to plain JS with `.toJS()` in `mapStateToProps`, and injects the bound action creators as an `xxxActions` prop.

A new slice must be registered in both `src/entrypoints/main/redux/reducer.ts` and `src/entrypoints/main/redux/saga.ts`. State keys are the reducer names (`state.DataSourcesReducer`, ...). Pages compose HOCs with `compose(memo, withAuth, withDataSources, ...)` from redux.

**API calls**: there is no shared API client for the backend. Sagas call axios directly with `${env.FDK_HARVEST_ADMIN_HOST}/...` URLs and get the bearer token from the saga context: `const auth = yield getContext('auth'); const authorization = yield call([auth, auth.getAuthorizationHeader]);` (the auth service is injected as saga context in `redux/store.ts`). The only wrapper is `src/api/cms/`, used for service messages from the FDK CMS.

**Pages**: lazy-loaded in `src/entrypoints/main/router/index.tsx` (`/data-sources`, `/delegations`, `/login`; `/` redirects to `/data-sources`). Page folders contain a `components/` subfolder with the page itself and its side bar.

**Styling**: styled-components, with a `styled.ts` next to each component that exports a default `SC` object (`SC.Container`, ...). The UI also uses `@fellesdatakatalog/*` components and Material-UI v4. SVGs in `src/images` are imported as React components via `@svgr/webpack`.

**Types**: shared domain types live in `src/types/*.d.ts` and are re-exported from `src/types`. `Actions<typeof actions>` turns an action-creator module into the union type reducers switch on.

## Conventions

- Prettier is enforced through ESLint: single quotes (including JSX), semicolons, no trailing commas, `arrowParens: avoid`, 2-space indent. ESLint config is airbnb + `@typescript-eslint` + `jsx-a11y/strict`.
- Stack versions are old and pinned: React 17, react-router v5 (`Switch`/`Redirect`), Redux 4 without Redux Toolkit, TypeScript 4, ESLint 7. Don't use APIs from newer versions.

## Deployment

GitHub Actions call reusable workflows in `Informasjonsforvaltning/workflows`: non-draft PRs to `main` deploy to staging, and merges to `main` deploy to prod and then demo. Dependabot PRs build `dev.Dockerfile` instead. The production `Dockerfile` runs the audit check, `npm test` and `build:prod`, then serves `dist/` with nginx on port 8080 inside the container.
