# Code Review: yuebing (v1 application)

Reviewed: 2026-11-29 (fresh clone of origin/master, bd1c1da — code last touched 2023-05). Scope: architecture pass over the whole repo; deep reads of the security-relevant server code (`serverMiddleware/user/userUtil.js`, `api/user/authenticate.js`, `api/source/stream.js`, `asset/xform.js` spawn paths, `util/api.js`, `shared/locale.js`, `shared/index.js`); structural pass over `shared/`, `services/`, `store/`, pages/components.

**Framing:** this is the legacy Nuxt 2 app that the workspace's libraries were extracted from; the v2 rewrite (Nuxt-3 layout targeted by yuebing-model's `orm-gen`) replaces it. Accordingly this review lists (A) risks worth knowing about while v1 remains deployed/referenced, and (B) behaviors the v2 rewrite must consciously preserve or change — not a per-file audit of ~130 legacy files.

---

## Part A — top risks in the v1 code

### Y1. `safe-eval` evaluates message-template expressions — known-vulnerable sandbox, fed by machine-translated content (HIGH, security)

`shared/locale.js:28-31`: `parseMessage` resolves every `{{ expression }}` in a localized message by running it through **safe-eval** (`safeEval('ctx.' + expr, context)`, falling back to `safeEval(expr, ctx)`). Two problems compound:

1. `safe-eval` has unfixed, publicly known sandbox escapes (multiple advisories; the package is effectively "do not use") — an evaluated expression can reach `process` and execute arbitrary code, and this runs **server-side** (and client-side, since `shared/` is universal).
2. The expressions come from the locale bundles (`shared/messages/*_messages.js`) — 21 of 22 of which are **machine-translated by hokeylization**. Any translation that mangles or injects content inside `{{ }}` becomes evaluated code; so would a malicious upstream translation. This is a realistic injection path, not just a hardening nit.

**v1 mitigation (small):** replace `evalInContext` with the dumb-lookup substitution hokey-runtime uses (`ctx[expression]` with `?!expr` fallback) — the bundles' actual expressions are simple variable references, so behavior is preserved while deleting the eval. **v2:** already solved — hokey-runtime's `parseMessage` is lookup-only; just make sure no v2 code path reintroduces evaluation, and drop `safe-eval` (and the also-vestigial `sqlite`) from any carried-over package.json.

### Y2. Session tokens in query parameters; sessions readable from three places (MEDIUM-HIGH, security)

`serverMiddleware/user/userUtil.js:127-139`: the session id is accepted from a header, a **query parameter**, or the cookie. Query-string tokens leak into access logs, browser history, and `Referer` headers; the streaming endpoints encourage exactly this (media URLs with `?session=`). Tokens are `uuid.v4() + '.' + Math.floor(Math.random() * 1e6)` — uuid v4 is fine entropy-wise, the suffix adds nothing. **v1:** scope the query-param acceptance to the media-stream endpoints only (its reason to exist: `<video>` tags can't set headers), and prefer short-lived signed URLs. **v2 must decide this explicitly** — the generated session filter in yuebing-model/typedef-gen should support a deliberate mechanism for media URLs rather than inheriting "token in any query string".

### Y3. Auth endpoint: whole-body-in-one-chunk parsing, user enumeration, no rate limiting (MEDIUM)

`serverMiddleware/api/user/authenticate.js`:

- `req.on('data', (data) => { JSON.parse(data.toString()) ... })` — assumes the entire body arrives in a single `data` event; a chunked/large body makes `JSON.parse` throw inside the event handler (uncaught → process-level error), and only the first chunk is ever parsed. The same body-reading pattern appears across the API handlers. v1 fix: accumulate chunks until `end` (one shared helper), with try/catch → 400.
- Distinct `accountNotFound` vs wrong-password responses → account enumeration; combined with no rate limiting/lockout on `checkPassword`, online guessing is unimpeded. v2: uniform failure response + throttling (the bcrypt time-target config in privateConfig is good; it isn't a substitute for rate limiting).

### Y4. Stream endpoint path handling is prefix-checked but not normalized (MEDIUM)

`serverMiddleware/api/source/stream.js`: the storage path is `req.url` minus query/leading slash, gated by `p.startsWith(system.assetsPrefix) && basename(p).startsWith(ASSET_PREFIX)` — **or** by `PROFILE_ADDITIONAL_REGEXES` matching the basename. Nothing normalizes `..` segments, so containment rests entirely on the storage layer (mobiletto-lite 1.x local driver did **not** enforce containment — that guard was added in mobiletto-driver-local 2.x). An attacker needs a basename matching the additional-assets regexes, which narrows but doesn't close it. Also two small bugs: the non-`/`-prefixed branch assigns `p = req.url` (query string included), and `res.end(head)` in `head()` writes an object. **v1:** normalize (`path.posix.normalize`) and reject `..` before the prefix checks. **v2:** serve assets through mobiletto 2.x connections (containment enforced) and keep the normalize-then-check pattern anyway.

### Y5. Legacy dependency surface (MEDIUM, mostly addressed by the rewrite)

Nuxt 2 / Vue 2 / Vuetify 2 / webpack 4-era toolchain (EOL), `mobiletto-lite` 1.x (carries every pre-2.x mobiletto bug documented in this workspace's reviews — the s3 pagination loop, local-driver flush race, etc., all apply to v1's storage layer), `bull` 3.x, `safe-eval`, `md5`/`shasum` for keys (fine for keying, but note `shasum(user.email)`-derived Redis keys mean email changes orphan session sets). No tests at all. None of this is worth piecemeal upgrading given v2; the actionable subset is Y1's eval removal and Y2–Y4 if v1 stays reachable from the internet in the meantime.

### Y6. Operational notes while v1 runs (LOW-MEDIUM)

- `stream.js` ignores `Range` headers (logged "NOT SUPPORTED") and pipes whole objects per request with a TODO for caching — seeking in large non-DASH files re-downloads from the origin volume each time.
- `xform.js` spawns ffmpeg argv-style (no shell — good; `shell-escape` is for logging only, same convention the v2 libs kept), but like v2's `runExternalCommand` has no timeout; Bull's job timeout is the only backstop.
- The local-admin bypass (`system.allowLocalAdmin()` in authenticate.js) must never be enabled on a public deployment — it mints admin sessions with no credentials; worth an explicit startup warning.

---

## Part B — things the v2 rewrite must consciously carry or decide

1. **Asset naming/layout contracts:** v1's `shared/media.js` conventions (asset name prefixes, profile `additionalAssets` regexes, DASH segment names, text-track filename grammar) were reimplemented in yuebing-media/-video. Existing destination volumes were written by **v1** — if v2 is to serve/extend existing libraries in place, diff `shared/media*` against yuebing-media's `util.ts`/`properties.ts` (e.g. v2's `ybAssets/<sha-fanout>` destination layout vs v1's `assetsPrefix` layout — they are **not** the same) and either migrate assets or teach v2 both layouts.
2. **Message keys:** `shared/messages/en_messages.js` vs yuebing-messages' `en_messages.ts` — v2 screens generated from yuebing-model reference the new key names; any v1 keys still referenced by carried-over components will render `???key`. A one-off key-diff report is cheap insurance.
3. **Account/session semantics:** v1 stores users in mobiletto under shasum'd keys with Redis session sets and email-verification/reset tokens in Redis; v2's account/session typedefs (yuebing-model) move identity into mobiletto-orm. A migration path for existing users (password hashes are bcryptjs — compatible) + invalidating v1 sessions needs an explicit plan.
4. **Config:** v1's env-driven `privateRuntimeConfig`/`publicRuntimeConfig` maps roughly onto yuebing-model's three config singletons — build the mapping table once (env var → typedef field) and generate the v1→v2 config importer from it.
5. **The v1 repo has no tests** — the v2 stack's per-library suites (especially yuebing-scan's and yuebing-media-video's integration specs) are the regression net; any behavior worth preserving from v1 should be pinned there, not here.

---

## Suggested actions

1. If v1 remains deployed anywhere reachable: Y1 (delete safe-eval — small, surgical), Y3's body-parsing helper, Y4's normalize — in that order; Y2 scoped to stream endpoints.
2. For the rewrite: treat Part B as the migration checklist; start with B1 (asset-layout diff) since it determines whether v2 can serve existing volumes at all.
3. No general dependency-bump effort on this repo — the workspace libraries are the successor.
