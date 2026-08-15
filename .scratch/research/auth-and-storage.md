# Research: ChatGPT/Codex OAuth reuse, SQLite-in-MV3, side panel + identity facts

Date researched: 2026-08-15. Sources were read directly (repos cloned / raw files fetched) unless marked "reported" or "unverified".

---

## PART A — "Sign in with ChatGPT" / Codex OAuth reused by third-party tools

### A.1 EvanZhouDev/openai-oauth (https://github.com/EvanZhouDev/openai-oauth) — verified from source @ commit `ec7dab2f` (2026-07-15)

Monorepo. Relevant files:
- `packages/core/src/runtime.ts` — all OAuth + transport logic (constants below come from here)
- `packages/openai-oauth/src/login.ts` — CLI loopback login server
- `packages/web/src/index.ts` — browser-side flow (IndexedDB session store, extension handoff)
- `apps/chrome-extension/` — a real MV3 extension ("Sign in with ChatGPT", store id `odbgboachaefbbbdiffcefhpkekhfcna`) that intercepts the localhost callback with declarativeNetRequest (see A.3 — this is the pattern our extension can copy)

Constants (verbatim from `packages/core/src/runtime.ts`):
```ts
export const DEFAULT_CODEX_BASE_URL = "https://chatgpt.com/backend-api/codex"
export const DEFAULT_OPENAI_OAUTH_CLIENT_ID = "app_EMoamEEZ73f0CkXaXp7hrann"
export const DEFAULT_OPENAI_OAUTH_ISSUER = "https://auth.openai.com"
export const DEFAULT_OPENAI_OAUTH_SCOPE = "openid profile email offline_access"
```

| Item | Value |
|---|---|
| Authorize URL | `https://auth.openai.com/oauth/authorize` |
| Token URL | `https://auth.openai.com/oauth/token` (`${issuer}/oauth/token`) |
| client_id | `app_EMoamEEZ73f0CkXaXp7hrann` (same as official Codex CLI) |
| scope | `openid profile email offline_access` |
| PKCE | yes — `code_verifier` = 48 random bytes base64url, `code_challenge` = base64url(SHA-256(verifier)), `code_challenge_method=S256`; `state` = 24 random bytes base64url |
| Extra authorize params | `id_token_add_organizations=true`, `codex_cli_simplified_flow=true` (both on by default). Note it deliberately *strips* `originator` from extraParams. |
| redirect_uri | `http://localhost:1455/auth/callback` (CLI binds `::1` and `127.0.0.1` on port 1455; fails if port busy). README: "the local callback URL accepted by OpenAI OAuth". |
| Code exchange | `POST /oauth/token`, `application/x-www-form-urlencoded`: `grant_type=authorization_code&code=…&redirect_uri=…&client_id=…&code_verifier=…` |
| Refresh | `POST /oauth/token`, **JSON** body: `{"grant_type":"refresh_token","refresh_token":"…","client_id":"app_EMoamEEZ73f0CkXaXp7hrann"}` (codex CLI also posts JSON for refresh; opencode plugin posts form-encoded — both apparently accepted) |
| Token response fields used | `access_token`, `refresh_token`, `id_token`, `expires_in` |
| Account id derivation | `deriveAccountId(idToken) ?? deriveAccountId(accessToken)`: parse JWT payload (base64url part[1]) → `claims["https://api.openai.com/auth"].chatgpt_account_id` → else `claims.chatgpt_account_id` → else `claims.organizations[0].id` |
| FedRAMP flag | `claims["https://api.openai.com/auth"].chatgpt_account_is_fedramp === true` → adds header `X-OpenAI-Fedramp: true` |

How the access token is used (`applyAuthHeaders` in runtime.ts):
```ts
headers.set("Authorization", `Bearer ${auth.accessToken}`)
headers.set("chatgpt-account-id", auth.accountId)
// optional: X-OpenAI-Fedramp: true
// optional: x-openai-internal-codex-responses-lite: true (only for models whose catalog says useResponsesLite)
```
- **No `OpenAI-Beta` header** is set by this project (it explicitly deletes any incoming `openai-beta`). Requests still work, so `OpenAI-Beta: responses=experimental` is not required (opencode-openai-codex-auth does send it; official codex only uses `OpenAI-Beta` for `responses_websockets=…`).
- Base URL: `https://chatgpt.com/backend-api/codex` — `/v1/responses` → `…/codex/responses`, `/v1/models` → `…/codex/models?client_version=<codex version>` (client_version is required for the models endpoint). NOT api.openai.com.
- Body normalisation for `/responses` (`normalizeCodexResponsesBodyInternal`): forces `store: false`, ensures `include` contains `"reasoning.encrypted_content"`, string `input` → `[{role:"user",content:[{type:"input_text",text}]}]`, sets `instructions` (defaults to `""`), forces `stream: true` upstream, deletes `max_output_tokens`. (7shi/codex-oauth README independently confirms: `store=false` mandatory, `instructions` required, content type must be `input_text`.)

Token lifetime / refresh policy:
- `expires_in` from the token response is stored as `expiresAt`. Refresh is triggered when `expiresAt` (or the access-token JWT `exp`) is within 5 min, or when `lastRefresh` is older than 55 min (`refreshExpiryMarginMs = 5*60*1000`, `refreshIntervalMs = 55*60*1000` in web/index.ts and local/auth-file.ts).
- **Actual `expires_in` value: not verified** by me. opencode falls back to 3600 s when it's missing; the official codex CLI proactively refreshes only when `last_refresh` is older than **8 days** (`TOKEN_REFRESH_INTERVAL: i64 = 8` in `codex-rs/login/src/auth/manager.rs`) and otherwise on 401 — which suggests access tokens live substantially longer than an hour, but I could not confirm the number.
- Refresh failure codes classified by codex CLI: `refresh_token_expired`, `refresh_token_reused`, `refresh_token_invalidated` (→ user must log in again). Refresh tokens rotate (response may include a new `refresh_token`; keep the old one if absent).

CORS facts (probed with curl 2026-08-15):
- `OPTIONS https://auth.openai.com/oauth/token` with `Origin: https://example.com` → `access-control-allow-origin: *`, `access-control-allow-headers: content-type`. So the code exchange/refresh **works from any browser page** (that is how `packages/web` does `completeLogin()` in-page).
- `OPTIONS https://chatgpt.com/backend-api/codex/responses` → 400 with no `access-control-allow-origin` for a foreign origin. openai-oauth README: "Model requests cannot be made directly from a browser due to CORS." **An MV3 extension with `host_permissions: ["https://chatgpt.com/*"]` is exempt from CORS** for fetches made from the service worker/extension pages, so this limitation does not apply to us.

### A.2 opencode / numman-ali/opencode-openai-codex-auth

The X post `x.com/thsottiaux/status/2009742187484065881` returned HTTP 402 to WebFetch; not readable. Search results only confirm the topic (opencode's ChatGPT/Codex login).

**opencode built-in** (`packages/opencode/src/plugin/openai/codex.ts` on `dev`, fetched raw):
```ts
const CLIENT_ID = "app_EMoamEEZ73f0CkXaXp7hrann"
const ISSUER = "https://auth.openai.com"
const CODEX_API_ENDPOINT = "https://chatgpt.com/backend-api/codex/responses"
const OAUTH_PORT = 1455
```
- Authorize params identical to A.1 plus `originator: "opencode"` (openai-oauth strips originator; codex CLI sends `codex_cli_rs`).
- Two login methods: "ChatGPT Pro/Plus (browser)" — loopback server on 1455 — and **"ChatGPT Pro/Plus (headless)" — device-code flow** (see A.3). Third method: API key.
- Request rewrite: any `/v1/responses` or `/chat/completions` URL → `CODEX_API_ENDPOINT`; headers `authorization: Bearer <access>`, `ChatGPT-Account-Id: <accountId>`; via `chat.headers` hook: `originator: opencode`, `User-Agent: opencode/<ver> (…)`, `session-id: <sessionID>`; `maxOutputTokens = undefined` ("Match codex cli"). Optional WebSocket transport (`OPENAI-Beta: responses_websockets=…`, mirrors codex).
- Refresh: `POST /oauth/token` `{grant_type:"refresh_token", refresh_token, client_id}`; refresh when `expires < Date.now()`; `expires = now + (expires_in ?? 3600)*1000`.
- Model mapping under OAuth: filters provider catalog (`ALLOWED_MODELS`/`DISALLOWED_MODELS`, gpt-5.x > 5.4), sets `cost` to 0 and custom `limit`s (gpt-5.5: 400k ctx / 272k in / 128k out) — i.e. subscription usage is "free" from the app's point of view; quota is enforced server-side (429s with usage-limit messages).
- accountId: `chatgpt_account_id || claims["https://api.openai.com/auth"].chatgpt_account_id || organizations[0].id` from `id_token`, fallback `access_token`.

**numman-ali/opencode-openai-codex-auth** (plugin, commit `bec2ad69`, 2026-01-09): `lib/auth/auth.ts` same CLIENT_ID/URLs/scope/redirect (`http://localhost:1455/auth/callback`), authorize adds `originator=codex_cli_rs`; `lib/constants.ts` `CODEX_BASE_URL = "https://chatgpt.com/backend-api"` + `/codex/responses`; headers `Authorization`, `chatgpt-account-id`, `OpenAI-Beta: responses=experimental`, `originator: codex_cli_rs`, optional `session_id`/`conversation_id` = cache key, `accept: text/event-stream`. Body: `store:false`, `include:["reasoning.encrypted_content"]`, `instructions` = Codex system prompt fetched from GitHub per model family, `reasoning.effort/summary` from config. It also supports "Manual URL paste" login (user pastes the full `localhost:1455/...?code=` URL when no server can bind). README "Usage Notice": "for personal development use with your own ChatGPT Plus/Pro subscription. For production or multi-user applications, use the OpenAI Platform API."

Differences vs EvanZhouDev: `originator` sent (`opencode` / `codex_cli_rs`) vs stripped; opencode/plugin add `OpenAI-Beta`/`session-id`; openai-oauth adds model-catalog discovery (`/models?client_version=`), image endpoints, responses-lite header, FedRAMP header, and a stateless-replay cache. Core auth is byte-for-byte the same.

### A.3 Official openai/codex (`codex-rs/login/src/*`, fetched raw from `main`)

- `auth/manager.rs`: `pub const CLIENT_ID: &str = "app_EMoamEEZ73f0CkXaXp7hrann";` override env `CODEX_APP_SERVER_LOGIN_CLIENT_ID`; `REFRESH_TOKEN_URL = "https://auth.openai.com/oauth/token"`; refresh POST is JSON `{client_id, grant_type:"refresh_token", refresh_token}`; response `{id_token?, access_token?, refresh_token?}`.
- `server.rs`: `DEFAULT_ISSUER = "https://auth.openai.com"`, `DEFAULT_PORT: u16 = 1455`, `FALLBACK_PORT: u16 = 1457` with comment **"Keep in sync with the Codex CLI Hydra redirect URI allow-list."** → the redirect_uri is server-side allow-listed; `redirect_uri = http://localhost:{actual_port}/auth/callback`. Authorize scope is broader than third parties use: `"openid profile email offline_access api.connectors.read api.connectors.invoke"`; params `id_token_add_organizations=true`, `codex_cli_simplified_flow=true`, `originator=<codex_cli_rs>`, optional `allowed_workspace_id`. Exchange: form-encoded `grant_type=authorization_code&code&redirect_uri&client_id&code_verifier`. Also `obtain_api_key()` = RFC 8693 token exchange (`grant_type=urn:ietf:params:oauth:grant-type:token-exchange`, `requested_token=openai-api-key`, `subject_token=<id_token>`) to mint a platform API key.
- `token_data.rs`: id-token claims struct `#[serde(rename = "https://api.openai.com/auth")]` with `chatgpt_account_id`, `chatgpt_plan_type`, `chatgpt_user_id`, …
- **Device-code flow exists** (`device_code_auth.rs`; also documented at https://learn.chatgpt.com/docs/auth: "select Sign in with Device Code" / `codex login --device-auth`):
  1. `POST https://auth.openai.com/api/accounts/deviceauth/usercode` JSON `{"client_id":"app_EMoamEEZ73f0CkXaXp7hrann"}` → `{device_auth_id, user_code, interval}`
  2. Show user `user_code`; open `https://auth.openai.com/codex/device`
  3. Poll `POST https://auth.openai.com/api/accounts/deviceauth/token` JSON `{device_auth_id, user_code}` every `interval` s (403/404 = pending; max 15 min) → `{authorization_code, code_verifier, code_challenge}`
  4. Exchange at `/oauth/token` with `redirect_uri = https://auth.openai.com/deviceauth/callback`, `code_verifier` from step 3.
  opencode implements this identically ("ChatGPT Pro/Plus (headless)").

**What a Chrome extension can do (cannot bind localhost:1455):**
1. **Device-code flow (cleanest, fully in-extension).** Needs `host_permissions: ["https://auth.openai.com/*"]` so the SW/side panel can call the deviceauth endpoints without CORS. UX: show code, `chrome.tabs.create({url:"https://auth.openai.com/codex/device"})`, poll. No redirect URI problem at all. (Unverified whether the deviceauth endpoints send CORS headers — irrelevant with host permission.)
2. **DNR redirect of the localhost callback (proven in production by EvanZhouDev's "Sign in with ChatGPT" extension).** Manifest: `"permissions":["declarativeNetRequestWithHostAccess"]`, `"host_permissions":["http://localhost:1455/*"]`, static rule:
   ```json
   {"id":1,"priority":1,
    "action":{"type":"redirect","redirect":{"regexSubstitution":"chrome-extension://<EXT_ID>/src/confirm.html#\\0"}},
    "condition":{"regexFilter":"^http://localhost:1455/auth/callback(\\?.*)?$","resourceTypes":["main_frame"]}}
   ```
   plus `web_accessible_resources` for the target page with `"matches":["http://localhost/*", …]` (DNR docs: "A declarativeNetRequest rule cannot redirect from a public resource request to a resource that is not web accessible"). DNR redirects happen **before** the network request, so nothing needs to listen on 1455. The extension page then reads `code`/`state` from `location.hash`, and the SW exchanges the code (`POST auth.openai.com/oauth/token`, CORS `*` anyway). Firefox variant uses `updateDynamicRules` at startup because the extension id isn't fixed. Caveat: if the user actually has Codex CLI listening on 1455 the DNR rule still wins (redirect happens in-browser).
3. **Observe the tab instead of redirecting:** `chrome.tabs.onUpdated` / `chrome.webNavigation.onBeforeNavigate` will see the `http://localhost:1455/auth/callback?code=…&state=…` URL even though the connection is refused; extract the code, close the tab. Works with only `tabs`/`webNavigation` permission but leaves a "connection refused" flash. Not seen used in the wild; DNR is nicer.
4. **`chrome.identity.launchWebAuthFlow` — does NOT work with this client_id**, because completion is detected only on redirect to `https://<ext-id>.chromiumapp.org/*` and the Codex client's redirect_uri allow-list is `localhost:1455`/`1457` (see A.3). You'd need OpenAI to register your own client with a chromiumapp.org redirect (no public self-serve registration found — see A.4).

### A.4 Terms / grey area — honest status

- **No official OpenAI statement found either permitting or forbidding third-party use of client_id `app_EMoamEEZ73f0CkXaXp7hrann`.** OpenAI's Codex auth docs (https://learn.chatgpt.com/docs/auth) only describe sign-in from "the ChatGPT desktop app, Codex CLI, or IDE extension"; no third-party "connected apps" program or client registration is documented.
- OpenAI dev-community thread "Best practice for ClientID when using Codex OAuth" (https://community.openai.com/t/best-practice-for-clientid-when-using-codex-oauth/1371778, 2026-01-16, sam.saffron): "consumers of the OpenAI OAuth bridge need to specify a ClientID. At the moment both Roo Code and Codex reuse 'app_EMoa…' Should other 3rd parties just piggy back on this?" — **no OpenAI staff answer**; a follow-up thread (2026-08-08) "Independent native OAuth public-client registration request for agent" shows it's still unresolved.
- 7shi/codex-oauth README: "As of the time this repository was created, OpenAI does not explicitly prohibit third-party OAuth usage with these credentials, but this policy may change at any time. USE AT YOUR OWN RISK."
- openai-oauth README "Legal": "unofficial… not affiliated with, endorsed by, or sponsored by OpenAI… Each person must use their own ChatGPT account… Do not pool, share, or redistribute access tokens… You are responsible for complying with OpenAI's Terms of Use, Usage Policies… Do not bypass rate limits, restrictions, or safeguards." Their extension is nevertheless **listed on the Chrome Web Store** (id `odbgboachaefbbbdiffcefhpkekhfcna`), so Google's review has not blocked this pattern.
- Contrast with Anthropic: Anthropic changed terms (Feb 20 2026) to prohibit subscription OAuth in third-party tools and (Apr 4 2026) started billing such traffic as overage; OpenCode dropped Claude OAuth (reported by zbuild.io / kersai.com; not primary sources). Secondary sources (zbuild.io citing abit.ee, which I could not fetch — 403) claim OpenAI "officially partnered with OpenCode and extended Codex subscription support to OpenCode, OpenHands, RooCode" in Feb–Mar 2026 — **I could not find a primary OpenAI source for this; treat as unverified.** What is verifiable: Roo Code (https://roocodeinc.github.io/Roo-Code/providers/openai-chatgpt-plus-pro) and OpenHands (https://docs.openhands.dev/sdk/guides/llm-subscriptions) publicly document "Sign in to OpenAI Codex" with ChatGPT Plus/Pro, and OpenAI's own developer blog lists "OpenCode, Cline, pi, OpenClaw" as tools developers may use (https://developers.openai.com/blog/openai-for-developers-2025) — tolerance, not an explicit license.
- **Account flagging/bans:** I found no credible report of ChatGPT accounts being banned specifically for using the Codex client_id from third-party tools. Known enforcement is server-side: subscription rate limits (429 usage-limit responses), plan gating (Free accounts rejected by some tools), and endpoint/format churn.
- Bottom line: **known grey area.** Widely done (opencode, Roo Code, OpenHands, OpenClaw, openai-oauth incl. a Web Store extension), not explicitly permitted, not explicitly forbidden, no client-registration path, and OpenAI can revoke at any time. Design so ChatGPT login is optional (API-key fallback) and never pool tokens.

---

## PART B — SQLite inside a Chrome MV3 extension

Two hard platform constraints:
1. **The MV3 service worker cannot spawn dedicated Workers** (`new Worker()` → `ReferenceError: Worker is not defined`; nested workers in SWs are unsupported — https://github.com/whatwg/html/issues/8362, https://groups.google.com/a/chromium.org/g/chromium-extensions/c/g4C4QU8JgNo). And OPFS `createSyncAccessHandle` is only exposed in dedicated Workers (https://groups.google.com/a/chromium.org/g/chromium-extensions/c/WsxV-5CqAko). (The specific tracker id `issues.chromium.org/40772041` could not be opened without sign-in — unverified id.)
2. **Offscreen documents are normal DOM pages and can spawn Workers.** `chrome.offscreen.createDocument({reasons:["WORKERS"], …})` — `WORKERS` is a listed reason ("spawning workers"); one offscreen document per extension at a time; only `chrome.runtime` API inside; no lifetime limit except `AUDIO_PLAYBACK` (https://developer.chrome.com/docs/extensions/reference/api/offscreen).

OPFS on `chrome-extension://` origins: **works** when used from a dedicated Worker spawned by an extension page/offscreen document (Google's Jackie Han in the thread above; working sample https://github.com/clmnin/sqlite-opfs-mv3 — "we have to use an offscreen page to create a web worker"). Content scripts can't (wrong origin). Gap formalised in https://github.com/w3c/webextensions/issues/352 ("SQLite via OPFS for Chrome Extension isn't quite supported" from background/content scripts).

Cross-origin isolation: extension pages are **not** cross-origin isolated by default; MV3 has manifest keys `cross_origin_embedder_policy: {"value":"require-corp"}` and `cross_origin_opener_policy: {"value":"same-origin"}` (Chrome 93+) to opt the extension origin in so SharedArrayBuffer is available (https://developer.chrome.com/docs/extensions/reference/manifest/cross-origin-embedder-policy, …/cross-origin-opener-policy). Jackie Han reports SAB works in extensions even without them — reported, not doc-verified; set the keys if you use a SAB-based VFS.

| Library / VFS | Needs Worker | Needs SAB/COOP-COEP | Multi-connection | SW | Offscreen doc | Side panel / ext page |
|---|---|---|---|---|---|---|
| `@sqlite.org/sqlite-wasm` `opfs` VFS | yes (+ `sqlite3-opfs-async-proxy.js` helper worker) | **yes** | yes (but not same file twice) | no | yes (spawn Worker; add manifest COOP/COEP) | yes (same) |
| `@sqlite.org/sqlite-wasm` `opfs-sahpool` VFS | yes | **no** | **no — exclusive** | no | yes (best) | yes, but only one context may hold it |
| `@sqlite.org/sqlite-wasm` kvvfs (localStorage) | main thread | no | — | no | ~5 MB, not useful | — |
| wa-sqlite `IDBBatchAtomicVFS` (IndexedDB) / `OPFSAnyContextVFS` / `MemoryVFS` | "All contexts" (main, worker, SW) | no | yes | in principle yes (asyncify build; SW lifetime makes it a poor fit; not independently verified in an ext SW) | yes | yes |
| wa-sqlite `OPFSCoopSyncVFS` / `AccessHandlePoolVFS` / `OPFSAdaptiveVFS` / `OPFSWriteAheadVFS` | Worker only | no | yes except AccessHandlePool | no | yes | yes |
| sql.js | no | no | n/a (in-memory) | yes | yes | yes — persistence only by `db.export()` → IndexedDB/`chrome.storage`; whole-DB rewrite each save; SW may die before flush |

Sources: https://sqlite.org/wasm/doc/trunk/persistence.md ("opfs… only available when sqlite3.js is loaded from a Worker thread… COOP and COEP response headers"; "opfs-sahpool… Does not require COOP/COEP HTTP headers… Does not support multiple simultaneous connections"), https://github.com/sqlite/sqlite-wasm, https://github.com/rhashimoto/wa-sqlite/tree/master/src/examples (VFS table: all "No COOP/COEP requirements"), https://github.com/sql-js/sql.js.

### B.6 IndexedDB (Dexie) vs SQLite — recommendation

- IndexedDB **is available in the MV3 service worker** ("IndexedDB and Cache Storage APIs are accessible in service workers"; localStorage is not) — https://developer.chrome.com/docs/extensions/develop/concepts/storage-and-cookies. `unlimitedStorage` "exempts extensions from both quota restrictions and eviction" for web storage too. `chrome.storage.local` = 10 MB (unlimited with `unlimitedStorage`), `storage.session` 10 MB, `storage.sync` ~100 KB — https://developer.chrome.com/docs/extensions/reference/api/storage.
- Dexie is a thin IndexedDB wrapper and runs wherever IndexedDB does, incl. workers/SWs (Dexie Cloud has an SW mode: https://dexie.org/cloud/docs/db.cloud.usingServiceWorker). No Chrome doc says "Dexie in MV3 SW" verbatim, but MV3 migrations use IndexedDB from the SW routinely (e.g. https://devblogs.microsoft.com/engineering-at-microsoft/learnings-from-migrating-accessibility-insights-for-web-to-chromes-manifest-v3/). DevTools' IndexedDB pane can look empty for the SW even when data exists.

**Recommendation for "persist pinned notes and stored documents locally, queryable, survives restarts, no server": IndexedDB via Dexie in the service worker + `unlimitedStorage`.** Direct from SW (no offscreen doc / worker plumbing / COOP-COEP), durable, indexed queries, reachable from side panel and content-script-via-message alike. Only reach for real SQLite if you need SQL joins/FTS5; then the proven pattern is **offscreen document (`reasons:["WORKERS"]`) → dedicated Worker → sqlite-wasm `opfs-sahpool`** (or wa-sqlite `OPFSCoopSyncVFS`), with every other context talking to it via `chrome.runtime` messages, and manifest COOP/COEP only if you choose the SAB-based `opfs` VFS. Avoid sql.js except for tiny read-mostly data.

---

## PART C — quick facts

### C.7 Side panel vs injected overlay (328 px "dossier" panel)

- **Width: cannot be set by the extension.** The sidePanel API reference (https://developer.chrome.com/docs/extensions/reference/api/sidePanel) has no width option; user drags it and Chrome remembers it. Chromium team on the extensions list ("Programmatically control width of sidePanel?", https://groups.google.com/a/chromium.org/g/chromium-extensions/c/UcHL2GmjHiI): Patrick Kettner, 2024-03-27: "this is still something we are discussing as a team." Minimum width is ~360 px in practice (https://issues.chromium.org/issues/40926440, https://github.com/GoogleChrome/chrome-extensions-samples/issues/1011) — so a **fixed 328 px panel is not achievable with the Side Panel API**; you'd get ≥360 px, user-resizable. An injected content-script overlay (fixed-position `<div>`/shadow DOM, or shifting `document.documentElement` margin) is the only way to guarantee 328 px sitting beside page content.
- **Opening programmatically from a content-script click:** `chrome.sidePanel.open({tabId|windowId})` (Chrome 116+) "may only be called in response to a user action." User activation **does** carry over a `chrome.runtime.sendMessage` from a content-script click to the SW's `onMessage` listener, but only if `open()` is called **synchronously in the listener before any `await`/Promise** — after an awaited `chrome.storage.get`, `tabs.sendMessage` callback, etc. it throws "sidePanel.open() may only be called in response to a user gesture" (Jackie Han's working example + thdoan's "using callback works" in https://groups.google.com/a/chromium.org/g/chromium-extensions/c/d5ky9SiZlqQ; https://github.com/GoogleChrome/chrome-extensions-samples/issues/1001; Chrome-127 regression thread https://groups.google.com/a/chromium.org/g/chromium-extensions/c/WRGFOAHxoaY, crbug 355266358 — page requires sign-in). Pattern:
  ```js
  chrome.runtime.onMessage.addListener((msg, sender) => {
    if (msg.type === "open-panel") chrome.sidePanel.open({ tabId: sender.tab.id }); // no await before this
  });
  ```
  Also `chrome.sidePanel.setPanelBehavior({openPanelOnActionClick:true})` for the toolbar icon; `setOptions({tabId, path, enabled})` for per-tab panels. `close()`, `getLayout()`, `onOpened/onClosed` are Chrome 141–142+.

### C.8 `chrome.identity.launchWebAuthFlow` with non-Google providers

- Yes: it "enables auth flows with non-Google identity providers" — no Google client needed, no `oauth2` manifest block (that's only for `getAuthToken`, which is Google-only). It opens the URL in a popup and resolves when the provider redirects to a URL matching **`https://<app-id>.chromiumapp.org/*`**; `chrome.identity.getRedirectURL(path?)` returns that URL. Options: `interactive`, `abortOnLoadForNonInteractive` (113+), `timeoutMsForNonInteractive` (113+). https://developer.chrome.com/docs/extensions/reference/api/identity
- Constraint: the provider must accept `https://<ext-id>.chromiumapp.org/…` as a registered redirect URI. The Codex client only allows `http://localhost:1455|1457/auth/callback` (A.3), so **launchWebAuthFlow is not usable for ChatGPT login unless OpenAI issues you a client id** — use device-code (A.3 option 1) or the DNR localhost redirect (option 2) instead.

---

## Suggested MV3 auth design (derived from the above)

- Manifest: `host_permissions: ["https://auth.openai.com/*", "https://chatgpt.com/*", "http://localhost:1455/*"]`, `permissions: ["declarativeNetRequestWithHostAccess", "storage", "unlimitedStorage", "sidePanel"]`.
- Login option A (default): device-code flow entirely from the SW/side panel. Option B: authorize URL in a new tab with `redirect_uri=http://localhost:1455/auth/callback` + DNR rule redirecting that main_frame to `chrome-extension://<id>/auth-callback.html#<full url>`; page posts `{code,state}` to SW; SW verifies state, exchanges code (form-encoded), stores `{access_token, refresh_token, id_token, account_id, expires_at, last_refresh}` in `chrome.storage.local` (or session for access token).
- Calls: `POST https://chatgpt.com/backend-api/codex/responses` with `Authorization: Bearer`, `chatgpt-account-id`, `Content-Type: application/json`, `Accept: text/event-stream`; body `{model, instructions, input:[{role,content:[{type:"input_text",text}]}], store:false, stream:true, include:["reasoning.encrypted_content"]}`. Refresh on 401 or 5 min before `exp`; handle `refresh_token_expired|reused|invalidated` by forcing re-login.
- Keep an API-key path to `api.openai.com` as fallback given A.4.
