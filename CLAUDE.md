# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is — read this first

This is **yuebing v1**: the original Nuxt 2 (JavaScript, options-API Vue 2 + Vuetify) media-server application, last substantively committed 2023-05 (the 2026 commit is README-only). **It does not use any of the extracted yuebing-\*/mobiletto-orm libraries** in this workspace — it predates them, running on `mobiletto-lite` 1.x, Bull queues over Redis, and its own in-repo copies of what later became the libraries:

- `shared/` — ancestor code of the libraries: `locale.js` (message proxy + `{{ }}` templating — ancestor of hokey-runtime, but via **safe-eval**), `shared/messages/` (ancestor of yuebing-messages), `shared/media*` (ancestor of yuebing-media/-video's profile system: media type registry, transform profiles, DASH/thumbnail configs), `auth.js`, `validation.js`.
- `serverMiddleware/` — the entire backend as Nuxt serverMiddleware handlers: `api/` (REST endpoints: user auth/registration/verify/reset, admin config/users/queues/migrate, source list/scan/mediainfo/stream/thumbnail), `user/` (userUtil.js: bcryptjs passwords, Redis-backed sessions + per-user session sets, verify/reset tokens), `asset/` (the v1 transform pipeline: Bull job queue, `xform.js` spawns ffmpeg, upload/manifest/cleanup), `source/` (scan/reindex/migrate), `util/` (api helpers, redis, email via nodemailer + the per-locale `templates/email/` tree — ancestor of yuebing-messages' templates), `filters/`.
- `services/` + `store/` + `pages/` + `components/` — axios client services, Vuex stores, Nuxt pages/components.
- Storage: everything (users, sources, metadata, assets) lives on mobiletto volumes + Redis; no SQL (the `sqlite` dep is vestigial).

**The v2 rewrite** is what the workspace libraries exist for: yuebing-model's `orm-gen` writes into a Nuxt-3-style tree (`$YUEBING_DIR/server/api/model`, `stores/`, `utils/services`) that is *not* this repo's layout. Treat this repo as the behavioral reference + the thing being replaced; REVIEW.md is written accordingly (top risks + what v2 must preserve), not as a line-by-line audit.

## Commands

- Dev: `yarn dev` (Nuxt 2 dev server); build/start: `yarn build` / `yarn start`. Docker: `yarn docker-build` / `yarn docker-run` (see `docs/` for deployment; `env.example` lists the YB_* environment).
- Lint: `yarn lint` (eslint for js+vue). **No tests exist.** Package manager is yarn (`yarn.lock`), unlike the pnpm workspace.
- Needs Redis; config comes from env (`serverMiddleware/util/config.js` assembles `SYSTEM`, including the mobiletto connection for the assets volume).

## Gotchas

- `shared/` code runs on **both** server and client (Nuxt universal) — including the safe-eval templating (see REVIEW.md Y1).
- Asset/stream URLs encode storage paths directly (`/api/source/stream/<path>`); the session token is also accepted as a **query parameter**.
- Media type/profile conventions here (`shared/media*.js`: asset name prefixes, `additionalAssets` regexes, DASH segment naming) are the contract the v2 libraries reimplemented — behavior diffs between this and yuebing-media/-video are migration findings, not necessarily bugs in either.
