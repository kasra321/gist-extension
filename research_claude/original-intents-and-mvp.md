# Original intents and Slice 1 MVP

Date researched: 2026-08-15. Primary sources only. Claims below name the file (and section) or URL that owns them.

## Where this note lives

This checkout (`gist extension`, Claude’s `main` snapshot) already keeps research in two places:

- `research_claude/` — Claude-session notes (`sqlite_mv3.md`)
- `.scratch/research/` — grilling research (`auth-and-storage.md`, `libs-and-ui.md`)

The ask named `research_claude/original-intents-and-mvp.md`. That path is used here.

## Checkout map (read this first)

The files the brief listed as “must read” are **split across two folders** of the same git repo.

| Path the brief named | In `gist extension` (this folder, `main`) | In sibling worktree `gist-extension-cursor` (`cursor/round-3`) |
|---|---|---|
| `CONTEXT.md` | Yes — shorter glossary | Yes — later glossary (adds Card, Badge, Prompt, Extraction) |
| `docs/adr/` | **Absent** | `docs/adr/0001-chatgpt-oauth-device-code.md` |
| `docs/agents/domain.md` | Yes | Yes (same convention) |
| `AGENTS.md` | Yes | Yes |
| `.scratch/gist-v1/map.md` + `issues/*.md` | **Absent** | Yes — Slice 1 tickets 01–10, all `resolved` |
| `.scratch/gist-v1/spec.md` | **Absent** | Yes — product spec |
| `src/domain/{types,messages,storage-keys}.ts` | **Absent** (no `src/`) | Yes |
| WXT entrypoints | **Absent** | `entrypoints/background.ts`, `gist.content.ts`, `popup/`, `options/` |
| Design export | Yes | Yes (copied) |
| Built extension | `verify-ext/` (older bundled Slice 1) | source + `.output/` after `wxt build` |

Plan that created the tickets: `C:\Users\kasra\.cursor\plans\slice_1_mvp_4e549a93.plan.md` (“Slice 1 MVP on cursor/round-3”). It says: work only in the sibling worktree; leave this folder on `main` for Claude (`slice_1_mvp_4e549a93.plan.md`, Architecture / Tickets). Companion plan: `C:\Users\kasra\.cursor\plans\resume_gist_grilling_2fbccd27.plan.md`.

Unless noted, **implementation citations are the worktree source**. When the live UI may be the older unpacked build sitting in this folder, that is called out as `verify-ext/`.

---

## 1. Product intent

### Who it is for

A **reader** of a long **Article** — especially a paper — who is already on that **Page** in Chrome and does not want to leave the tab or pay for a second **Analysis** on every revisit (`.scratch/gist-v1/spec.md`, Problem Statement; `CONTEXT.md` opening sentence in both checkouts).

The first Page the project cares about is the PMC HTML of van den Broek et al., *Med Decis Making* 2018 (DOI `10.1177/0272989X17711928`, PMC5862065). The design demo hard-codes that paper (`Chrome extension reader and summarizer/Chrome Demo.dc.html`, PMC chrome + DOI line; `article-data.json`). Extraction is still generic Readability, not a PMC-only selector (`spec.md`, Further Notes).

It is a **personal tool**. There is no Web Store listing in v1 (`spec.md`, Out of Scope; ADR-0001 Status / last sentence).

### What job it does

From the glossary (`CONTEXT.md` in the worktree; the `main` snapshot is the same idea with fewer terms):

- Take the current **Page**’s DOM and, if it yields an **Article** (title, byline, ordered **Sections**), offer exactly three **Levels** per Section: **Original (L1)** verbatim paragraphs, **Condensed (L2)** one prose paragraph, **Takeaways (L3)** two to five bullets.
- Surface those Levels in two **Modes**: **Tooltip** (hover a Section heading on the unmodified Page) or **Reader** (themed overlay of **Cards**).
- Run **Analysis** once per Article, cache it, and never compute on hover (`CONTEXT.md`, Analysis; `spec.md`, User Stories 14–15, 19).
- Apply **Ratio** (Light / Medium / Tight) to Condensed in the client, without another model call (`CONTEXT.md`, Ratio; `spec.md`, story 15).
- Let the user start Analysis only by clicking **Analyze** or pressing **Alt+G** — visiting a Page must not spend quota or send text (`spec.md`, story 3).
- Sign in with ChatGPT (Codex device-code), pick a model, optionally edit **Prompt** and **Extraction**, then iterate against a real Reader (`spec.md`, stories 6–13, 23; ADR-0001).

`AGENTS.md` names the product “gist — Chrome extension” and points at the Claude Design export as UI source of truth: `Chrome Demo.dc.html` plus Organic (`_ds/organic-*/styles.css`).

### What it is not

Owned by `spec.md` Out of Scope, `CONTEXT.md` Deferred, ADR-0001, and the Slice 1 plan “Out of this MVP”:

- **Not a Dossier / notes app.** Pin, Dossier, Draft are phase 2. The demo’s right-edge `Dossier · N` chip must not ship in v1 (`spec.md`, Dossier; `CONTEXT.md`, Deferred).
- **Not a Side Panel.** Chrome’s Side Panel API cannot lock a 328 px width; Dossier was designed as an injected overlay anyway (`.scratch/research/auth-and-storage.md`, C.7; ticket 01: “No side panel”). Slice 1 ships a **toolbar Popup** (~312 px), not `chrome.sidePanel` (`spec.md`, UI / Popup; Chrome: [Add a popup](https://developer.chrome.com/docs/extensions/develop/ui/add-popup) — a popup is an action window that closes when focus leaves it).
- **Not the demo’s provider matrix.** Demo Settings are Claude | OpenAI | Local and Sign in | API key (`Chrome Demo.dc.html`, Settings block). v1 is ChatGPT device-code only; Cursor is next and disabled; no API-key field (`spec.md`, Settings; ADR-0001).
- **Not auto-Analysis on every matched Page.** Analysis is manual unless a later per-host automatic toggle is built (`CONTEXT.md`, Enabled site; `spec.md`, Out of Scope / later v1).
- **Not Tooltip in Slice 1.** Heading-hover is in the v1 design but not the first coding slice (`spec.md`, First coding slice vs rest of v1; story 23–24).
- **Not a second ChatGPT chat / Q&A product.** One Provider call returns Condensed + Takeaways for every Section; surfaces never call the model (`spec.md`, Seams; Slice 1 plan Architecture).
- **Not Tailwind/shadcn, SQLite/Dexie, LangChain, or localhost:1455 DNR hijack** (`spec.md`, Out of Scope; ADR-0001 considered options).

Vocabulary to keep: use `CONTEXT.md` terms (Article, Section, Level, Analysis, Mode, Tooltip, Reader, Popup, Settings, Provider). Avoid the glossary’s “Avoid” list (summary, overlay, menu, model-as-the-backend, etc.) (`docs/agents/domain.md`, Use the glossary’s vocabulary).

---

## 2. Canonical UX states and controls (design / spec)

Design layout source of truth: `screenshot/toolbar.png`, `screenshot/reader.png`, `screenshot/tooltip.png`, `screenshot/dossier.png`, plus `Chrome Demo.dc.html`. Tokens/classes: Organic — terracotta `--color-accent` `#c67139`, cream ground, Caprasimo headings / Figtree body, pill `.seg`, `.card`, `.tag`, Lucide stroke 2.75 (`spec.md`, UI; Organic `readme.md`, Color / Type / Icons; worktree `src/ui/organic.css`, `:root, :host`).

The demo’s Mono / Paper / Ink palette switches are editor toys, not product (`spec.md`, UI). Organic is the ship palette.

The demo **fakes** the Popup as an in-page 312 px panel at `top:8px; right:78px`. Ship it as a real toolbar popup (`spec.md`, UI; `Chrome Demo.dc.html`, “extension popup” block). Chrome’s popup is not a sidebar and cannot stay open after click-away ([Add a popup](https://developer.chrome.com/docs/extensions/develop/ui/add-popup)).

### Mark and Badge

Circular terracotta **g** on the toolbar, Reader header, Tooltip header, and Popup header (`Chrome Demo.dc.html`, toolbar button + popup/reader headers; `spec.md`, Mark and Badge). Badge on the toolbar mark: grey when an Article is detected, terracotta when Analysis is cached, none when the Page is not an Article (`spec.md`, Mark and Badge; ticket 06 Answer, Badge).

### Popup — happy-path chrome (screenshots + demo)

Header: mark + word **“gist”** (Caprasimo) + status pill. Demo default pill is `ready` (`Chrome Demo.dc.html`, popup header; `screenshot/toolbar.png`).

Article card: kicker “Article detected”, short title, `{words} · {n} sections · {min} min read`. Demo also shows a three-line checklist (`main text located · 0.2 s`, `3 levels rendered…`, `cached — nothing computes on hover`). Spec: keep only status lines that are true; the 0.2 s / 1.4 s checklist is a happy-path mock (`spec.md`, Popup).

Then, in this order (`Chrome Demo.dc.html`, popup main; `spec.md`, Popup):

1. **Mode** — Tooltip | Reader. Reader opens the takeover and closes the Popup. Tooltip is a no-op until the later slice — keep the control, do not hide it.
2. **Default level** — Original | Condensed | Takeaways. This is the Tooltip default. Reader always opens Cards at Original. Tooltip never shows Original; if Default level is Original, Tooltip shows Condensed (`spec.md`, Popup item 2; worktree `CONTEXT.md`, Tooltip).
3. **Ratio** — Light | Medium | Tight, with live “Condensed ratio — N% of the article · ~M min”. Client-side. Reading time = words / 210, minimum 1 min (`spec.md`, Popup item 3; `src/domain/defaults.ts`, `WORDS_PER_MINUTE` / `readingMinutes`).
4. **Dark reader theme** — switch. Applies to Reader (and later Tooltip chrome), not to the Page.

Footer: `Enabled on {host}` + `Settings ›`. That line is **status, not a host-permission grant** (`spec.md`, Popup footer). Glossary “Enabled site” (a hostname the user allowed) is the later per-site toggle; the footer string is just the current host (`CONTEXT.md`, Enabled site vs spec footer).

Demo Settings (do **not** copy the provider/auth content): Claude | OpenAI | Local; Sign in | API key; a Model dropdown (`Chrome Demo.dc.html`, Settings). v1 Settings instead: ChatGPT selected / Cursor disabled; device-code; model from `/codex/models`; Extraction; Prompt; Clear cache (`spec.md`, Settings).

### Popup — states the screenshots do not show

`spec.md`, Popup, “States the screenshots do not show, but v1 must”:

| State | Required chrome |
|---|---|
| Signed out | Primary “Sign in with ChatGPT” (opens Settings device-code) |
| Not an Article | Refuse Analyze; no Mode / Level / Ratio |
| Article, no cache | Primary **Analyze** |
| Analyzing | **Disable** Analyze; pill `analyzing…` |
| Cached | Screenshot happy path: `ready`, **no** Analyze |
| 429 | Quota copy, not a generic error |
| Dead refresh token | “sign in again” |

There is **no Analyze button and no analyzing pill in the demo**. The only demo use of the string `analyzing…` is the article-card **meta** while `article-data.json` has not loaded yet — and in that case the header pill is still `ready` (`Chrome Demo.dc.html`, `popupMeta` ternary at the `renderVals` assignment). The demo also has **no progress bar**.

### Reader

Full-bleed takeover of the Page viewport. Sticky header: mark + **gist** + `reader mode · click a card to compress it a level` | Light/Dark `.seg` | Collapse all / Expand all | ✕ (`Chrome Demo.dc.html`, reader takeover; `screenshot/reader.png`; `spec.md`, Reader).

Column ~680 px: Caprasimo title, byline, live `{shown} of {total} words · ~M min read`. Section groups are labels, not Cards. Card click cycles L1 → L2 → L3 → L1. Collapse all → Takeaways; Expand all → Original. Footer: words · time · level word · `original ¶ ↗`. Hide `＋ pin` until Dossier. Dismiss: ✕ / Esc / light-dismiss (`spec.md`, Reader). Implementation: native `<dialog closedby="any">` `showModal()`, not Organic `.dialog` (`spec.md`, Stack; ticket 08).

### Tooltip (later v1)

On the live Page. Hover a Section heading: highlight + 352 px panel. Body is Condensed or Takeaways only. Footer: Level Condensed | Takeaways, `Reader ↗`. Hide `＋ Dossier`. Nothing computes on hover (`Chrome Demo.dc.html`, tooltip; `spec.md`, Tooltip).

### Dossier (phase 2)

328 px right sidebar + terracotta edge chip. Do not build. Omit the chip even though every screenshot shows it (`spec.md`, Dossier; `screenshot/reader.png` / `toolbar.png` both show `Dossier · 3`).

---

## 3. Slice 1 MVP scope vs later slices

Owned by `spec.md` “First coding slice vs rest of v1”, the Slice 1 plan “Out of this MVP”, and `.scratch/gist-v1/map.md`.

### Slice 1 (what should ship now)

- WXT scaffold, locked domain types / messages / storage keys (ticket 01).
- Device-code ChatGPT sign-in (ADR-0001; ticket 05 / 06).
- Model picker in **Settings** (not on the main Popup).
- Prompt + Extraction in Settings.
- Analyze on the active tab (`activeTab` + `scripting`; optional host if the gesture is lost).
- Cache by normalized URL, last ~30, clearable.
- Reader takeover with Cards — **even if one Section**.
- Badge + Alt+G.
- Popup chrome matching `screenshot/toolbar.png` (Mode, Default level, Ratio, theme) **plus** the missing Analyze / not-an-Article / signed-out / analyzing / 429 / sign-in-again states.

Extractor may return a single Section (the whole Article). Numbered heading anchors are later (`spec.md`, Seams / Extractor; ticket 02 Answer; `.scratch/round-3-answers.md`, Q23).

### Later v1 (still “v1”, not phase 2)

- Heading splitter + Tooltip hover (`screenshot/tooltip.png`).
- Per-host auto Analysis toggle.
- Options-page polish (`spec.md`, First coding slice).

### Phase 2 / out of v1

Dossier chip / Pin / Draft; SQLite / Dexie; Side Panel; OpenAI API-key Provider; Claude Provider; Cursor Provider (after ChatGPT); Tailwind / shadcn; Web Store listing (`spec.md`, Out of Scope; Slice 1 plan, Out of this MVP).

### How Slice 1 should behave, end to end

1. User opens the toolbar Popup (or Options). If signed out → Sign in with ChatGPT → device code + Open ChatGPT → tokens in `chrome.storage.local` (`spec.md`, stories 5–7; ADR-0001).
2. If signed in, Popup `detect`s the active tab. Not an Article → refuse Analyze. Article → show title + `{words} · {n} section(s) · {min} min read` and primary Analyze (ticket 07 Answer).
3. Analyze (or Alt+G) injects the runtime content script, extracts, calls Codex once, writes cache, terracotta Badge. 429 → quota copy. Dead refresh → sign in again (ticket 06 Answer).
4. **Mode = Reader** opens the takeover and closes the Popup. **Mode = Tooltip** only saves the setting — no hover UI yet (ticket 07 Answer; ticket 10 Spec: “Tooltip Mode is a visible no-op”).
5. Revisit of the same normalized URL reuses cache; no second call (`spec.md`, story 19; ticket 03).
6. Surfaces never call the model. Tokens never leave the service worker (`spec.md`, Seams / Auth; ticket 06 / 10).

Live ChatGPT + real Codex Analyze was a **human gate** in ticket 09 — agents verified fixture-driven Popup/Reader states only (`.scratch/gist-v1/issues/09-devtools-verify.md`, Comments).

---

## 4. Auth / models / analyze / reader / tooltip / cache contracts

### Locked messages

`src/domain/messages.ts` (and ticket 01):

`detect` | `analyze` | `openReader` | `getState` | `startLogin` | `setSettings` | `clearCache`

`onMessage` uses an async IIFE and `return true` (`spec.md`, implied by plan; ticket 06; `entrypoints/background.ts`).

SW → content script (not in the locked popup union): `{ type: 'cs.extract', extraction }` and `{ type: 'cs.openReader', analysis, settings }` (ticket 06 / 08; `entrypoints/gist.content.ts`).

### Storage keys

`src/domain/storage-keys.ts`:

- Local: `auth.tokens`, `settings`, `cache.index`, `cache.entry.<hash>`
- Session: `analyzing`, `userCode`, `lastError`
- Limit: `CACHE_LIMIT = 30`

Ticket 10 notes extra session keys used in production but not in `SESSION_KEYS`: `lastDetect`, `loginPoll`, `models` (`src/background/storage.ts`).

Analyzing flag is session, not local (plan Architecture; `storage-keys.ts`). Token refresh via `chrome.alarms`, not `setTimeout` (plan; ADR-0001; ticket 10 fixed a login-poll alarm because `setTimeout` dies with the SW).

### Domain types (Slice 1)

`src/domain/types.ts`:

- `Article`: `url`, `title`, `byline`, `sections[]` (`heading`, `rank`, `paragraphs[]`; empty paragraphs = Section group)
- `Analysis`: same spine + per-Section `condensed`, `takeaways[]`, `words: [original, condensed, takeaways]`, `createdAt`
- `Settings`: `prompt`, `extraction`, `model`, `theme`, `ratio`, `defaultLevel`, `mode`
- `Tokens`: `access_token`, `refresh_token`, `id_token`, `account_id`, `expires_at`
- `PopupStatus`: `signed-out` | `not-article` | `analyze` | `analyzing` | `ready` | `quota` | `sign-in-again`

Defaults (`src/domain/defaults.ts`): Extraction `readability`, theme `light`, ratio `medium`, defaultLevel `3` (Takeaways), mode **`reader`**, model `''`. Demo editor defaults differ: opening mode Tooltip, default level Takeaways, ratio Medium (`Chrome Demo.dc.html`, `data-props`).

### Auth

ADR-0001: official Codex `client_id` `app_EMoamEEZ73f0CkXaXp7hrann`; device-code grant; not `chrome.identity.launchWebAuthFlow` (Codex redirect allow-list is localhost:1455, not `chromiumapp.org`); not DNR hijack of localhost (would steal Codex CLI).

`src/auth/index.ts` endpoints:

- `POST https://auth.openai.com/api/accounts/deviceauth/usercode`
- `POST https://auth.openai.com/api/accounts/deviceauth/token`
- `POST https://auth.openai.com/oauth/token` (exchange + refresh)
- Verification URL (opened in a tab): `https://auth.openai.com/codex/device`

Same flow OpenAI documents for Codex CLI device auth and that Hermes / pi / opencode use (ADR-0001; `.scratch/research/auth-and-storage.md`, A.3). Tokens stay in the SW (`spec.md`, Auth and tokens; ticket 10).

Ticket 10 ship-blocker: the SW must **not** `tabs.create` the device page on `startLogin` — that closed the Popup before `user_code` rendered. Settings shows the code, then **Open ChatGPT**. Worktree `src/background/handlers.ts` `handleStartLogin` matches that. The older bundled `verify-ext/background.js` still opens the tab from the SW.

### Models

Spec: Settings dropdown from `GET https://chatgpt.com/backend-api/codex/models`; default fastest available 5.x (`spec.md`, Settings / story 9–10; ticket 06).

Worktree `src/provider/codex.ts`: `listCodexModels` parses the live payload, then **unions** it with a hardcoded `CODEX_CATALOG`. On fetch failure it still returns the catalog. `pickDefaultModel` prefers `gpt-5.3-codex`, else a 5.x mini/nano/fast, else first 5.x, else first.

`verify-ext/background.js` (older bundle): `GET .../codex/models` with **no catalog fallback**. `hydrateModels` catch sets `models = []`. Ticket 06 already flagged whether `/models` requires `client_version` as unknown. That is the contract that matches “authorization works, models don’t load” if the loaded build is this older one.

Model picker is **Settings-only**. The main Popup has no model control (`spec.md`, Popup vs Settings; `src/ui/popup/App.tsx` vs `Settings.tsx`). “No model picker visible” on the main Popup is specified, not a bug.

### Analyze

`analyze` (`src/background/handlers.ts` `handleAnalyze`):

1. Need tokens; refresh if `expires_at < now + 5 min`.
2. Detect on the active tab (inject CS, `cs.extract`).
3. Null Article → `{ ok: false, status: 'not-article' }`.
4. Cache hit → return cached Analysis (no Provider call).
5. Else `writeAnalyzing(true)` → Codex → `parseAnalysis` → `setAnalysis` → terracotta Badge. `finally` `writeAnalyzing(false)`.
6. 429 → `QuotaError` / `quota`. `AuthError` → `sign-in-again`.

Popup click path: `permissions.request` for `https://{host}/*` **first** (user gesture), then `{ type: 'analyze' }` (`src/ui/popup/usePopup.ts` `analyze`; ticket 07). Plan/spec wanted that request as the first statement in the **SW** listener with no `await` before it; ticket 06 Answer records that host-access failures return a string and the Popup does the request instead (plan Fog; ticket 10 nit: optional host is `https://${host}`, so `http:` tabs request the wrong origin).

Alt+G: Analyze, then open Reader if ok (`handlers.ts` `handleAnalyzeCommand`).

Worktree Provider: Vercel AI SDK `generateText` + `createOpenAI` at `https://chatgpt.com/backend-api/codex`, custom fetch forces `store: false`, `stream: true`, `include: ["reasoning.encrypted_content"]` (`src/provider/codex.ts`). Ticket 06 originally shipped raw `fetch` with `stream: false`. `verify-ext/background.js` is that raw-fetch, `stream: false`, omit `model` when `settings.model` is empty path. Ticket 06 listed both `stream: false` acceptance and “whether POST requires model” as uncertainties.

Parse: fixture `{ heading, h, paras, l2, l3, w }` or domain shape → `Analysis`; garbage throws `ParseError` (`src/provider/index.ts`; ticket 04). Codex `json_schema` against `/codex/responses` is unverified — fallback is schema-in-Prompt (`spec.md`, Further Notes; map Fog).

### Reader

Content script `registration: 'runtime'` (not a static `<all_urls>` CS). Injected on toolbar / Alt+G / Analyze (`wxt.config.ts` + `entrypoints/gist.content.ts`; `spec.md`, Permissions). Shadow UI `gist-reader`, native dialog, Cards start at L1, L2 uses `applyRatio`, no Dossier/pin (ticket 08). `original ¶ ↗` closes and scrolls to a matching heading.

### Tooltip

No content-script hover UI in Slice 1. Popup Mode=Tooltip only `setSettings { mode }` (ticket 07). Story 26 is “control exists”; story 24 is later v1.

### Cache

`src/cache/index.ts`: normalize URL (strip hash, lowercase host, strip trailing slash except origin, keep query); key `cache.entry.${encodeURIComponent(normalized)}`; index newest-first; evict past 30; `clear` removes index + entries. No Dexie / SQLite in v1 (`spec.md`, Cache; `research_claude/sqlite_mv3.md` is phase-2 only).

---

## 5. Gaps between original intent and current implementation

Cited to files. “Current” means worktree source unless `verify-ext/` is named.

### This `main` checkout has no app

`gist extension` on `main` has glossary, design export, and research — **no** `src/`, **no** spec, **no** tickets (`resume_gist_grilling_2fbccd27.plan.md`, Step 0). Agents looking only here cannot run Slice 1. The runnable source is `gist-extension-cursor`.

### Intentional Slice 1 cuts (not defects)

- Tooltip hover not built (`spec.md`; ticket 10).
- Extractor is one Section, not a heading walk (ticket 02; `src/extractor/index.ts` `toArticle`).
- Dossier chip omitted (ticket 08 / 09).
- Demo Settings providers / API key omitted (ticket 07).
- Disconnect omitted — no locked message clears tokens (ticket 07 / 10).
- Demo checklist timings omitted; only “cached — nothing computes on hover” when Analysis exists (`App.tsx`).
- Live Codex Analyze never fixture-verified (ticket 09).

### Spec / glossary vs shipped defaults

| Item | Spec / demo | Worktree source |
|---|---|---|
| Default Mode | Demo `startMode` default **Tooltip** (`Chrome Demo.dc.html` `data-props`) | `DEFAULT_SETTINGS.mode = 'reader'` (`defaults.ts`) |
| Default Level | Demo default **Takeaways** (same `data-props`) | `defaultLevel: 3` — matches |
| Default Ratio | Demo default **Medium** | `ratio: 'medium'` — matches |
| Footer “Enabled on {host}” | Status only (`spec.md`) | Implemented as status (`App.tsx`) — glossary “Enabled site” (allow-list + auto Analysis) is **not** built |
| Model on main Popup | Never (Settings only) | Correctly absent |

### Auth / models / Analyze drift

- Ticket 06 Answer described raw `fetch` + `stream: false`. Worktree `codex.ts` now uses the AI SDK and forces `stream: true`. `analyzeArticle` in `src/provider/index.ts` still throws `'provider: not implemented'` (ticket 10 nit).
- Worktree `listCodexModels` falls back to `CODEX_CATALOG`. `verify-ext/background.js` does not — failed `/models` ⇒ empty picker. User report “auth logs in, models don’t load” matches the **older bundle**, not the current worktree function.
- Ticket 10 fixed: device-code visibility, quota retry, login-poll alarm. `verify-ext/background.js` still opens the ChatGPT tab from `startLogin` and has no `login-poll` alarm.
- Quota status order differs: worktree `statusFor` treats `analyzing` and cached `ready` before `quota`; `verify-ext` treats `quota` before `analyzing` (the trap ticket 10 fixed).

### Extractor vs “paper on Sage Journals”

`extractArticle` returns `null` unless `@mozilla/readability` `isProbablyReaderable` is true — **including for Extraction = Normal** (`src/extractor/index.ts`; ticket 10: “Normal Extraction still gates on `isProbablyReaderable`”). Slice 1 always emits **one** Section (`toArticle`). A Sage publisher Page that Readability accepts will show “1 section” even when the PMC demo fixture is 23 Cards (`screenshot/toolbar.png` meta `5,636 words · 23 sections · 27 min read` vs Slice 1 one-blob).

### Popup vs spec while analyzing

Spec: disable Analyze; pill `analyzing…`. Worktree `App.tsx`: Analyze **stays in the DOM** for `analyze | analyzing | quota`, with `disabled={status === 'analyzing'}`. Organic `.btn:disabled { opacity: 0.45; cursor: not-allowed }` (`organic.css`). Ticket 09 table: analyzing → pill `analyzing…`; Analyze disabled. There is **no** `<progress>` / bar in `src/ui` (search of `src/` for `progress` is empty).

### Reader / Mode

Mode=Reader always `window.close()` even when `openReader` returns `{ ok: false }` (ticket 10 Comments). Without a cached Analysis, Reader does nothing visible and the Popup vanishes.

### Permissions vs “Enabled on journals.sagepub.com”

Default host permissions are only `https://auth.openai.com/*` and `https://chatgpt.com/*` (`wxt.config.ts`; ticket 01). The footer does not grant the Sage origin. Analyze must use `activeTab` or `permissions.request` for that origin. If the gesture is lost and the user denies the optional host, extract/Analyze fail (plan Fog; ticket 06).

### Branding

Every shipped string is **gist**, not another name. See §6.

---

## 6. “glat” vs “gist” — design name, bug, or different build?

**Not a design name.** Zero occurrences of `glat` in either checkout (content search of `gist extension` and `gist-extension-cursor`). The design export, screenshots, spec, manifest, Popup, Reader, and Organic mark all say **gist**:

- `Chrome Demo.dc.html` — popup/reader/toolbar titles are the literal `gist`; mark is `g`.
- `screenshot/toolbar.png` and `screenshot/reader.png` — Caprasimo word **gist**, terracotta **g**.
- `spec.md` — Header: mark + "gist".
- `wxt.config.ts` — `name: 'gist'`, `default_title: 'gist'`.
- `src/ui/popup/App.tsx` — `<span className="popup-brand">gist</span>`.
- `src/ui/reader/Reader.tsx` — `reader-brand` `gist`.
- `verify-ext/manifest.json` — `"name": "gist"`.

Brand type is **Caprasimo** (`organic.css` `@import '@fontsource/caprasimo'`; `.popup-brand { font-family: var(--font-heading) }` in `gist.css`; Organic `readme.md`, Type). Caprasimo is a display face with a heavy `i` and a closed `s`. A glance or OCR of that word can read as “glat”. That is the only in-repo explanation that does not invent a second product.

**Not this repo’s Slice 1 bug.** There is no alternate brand string to flip.

**Not a second build in these folders.** `verify-ext/` is named gist. A published Chrome Web Store listing “Gist: Read More. Learn Faster” (`gist.is`, id `iilleobakpmdhineleplnjifbpoiioga`) is a **different** product (pre-read / steelman, server-side) and is out of scope here. No first-party “glat” extension turned up against that name.

If the live UI literally renders the four letters `glat` in Figtree/system UI (not Caprasimo), that build is **not** the gist source in either checkout. Treat it as a different unpacked extension until a screenshot of the DOM text is checked.

People (and the design screenshot descriptions) also call the 312 px Popup a “sidebar”. Spec + Chrome docs: it is a **toolbar popup**, not `sidePanel`, not the 328 px Dossier.

---

## 7. What “analyzing…” + Analyze still clickable implies

### What the spec requires

`spec.md`, Popup states:

- Article, no cache → primary **Analyze** (enabled).
- Analyzing → **disable** Analyze; pill `analyzing…`.
- Cached → `ready`, **no** Analyze.

Disable ≠ hide. A large Analyze button **may remain visible** while analyzing. It must not accept a new click.

### What Slice 1 implements

`App.tsx`: the same primary Analyze button is rendered for `analyze`, `analyzing`, and `quota`; `disabled={status === 'analyzing'}`. `usePopup.analyze` sets `status: 'analyzing'` **optimistically**, then awaits `{ type: 'analyze' }`. The SW sets `chrome.storage.session.analyzing = true` only after detect + cache miss, and clears it in `finally` (`handlers.ts` `handleAnalyze`). Ticket 09 fixture: `session.analyzing=true` → pill `analyzing…`, Analyze **disabled**.

There is no orange progress bar in spec, demo, or `src/ui`. The analyzing chrome is a 10 px Organic `.tag` pill (`organic.css` `.tag`; `App.tsx` `STATUS_PILL.analyzing = 'analyzing…'`). Accent `#c67139` is terracotta / orange-brown. If the live UI shows a **bar**, that widget is not from this spec or the worktree Popup.

### How to read the live Sage Journals capture

Given facts (not invented): real Chrome; `journals.sagepub.com/doi/10.1177/0272989X17711928`; header “analyzing…”; article card with title + “1,000 words | 1 section | 3 min read”; large Analyze still visible; Mode Tooltip; Detail Original; Ratio Light; Dark reader theme Off; footer `Enabled on journals.sagepub.com` + Settings; no model picker; auth works; models don’t load; “extension doesn’t run”.

Against the spec, that layout is **mostly the Slice 1 analyzing Popup**, with these implications:

1. **Detect succeeded.** An Article card with word/section/time means `detect` returned an Article, not `not-article`. “1 section” is exactly Slice 1 extractor behaviour (`src/extractor/index.ts`). The DOI is the **same paper** as the PMC demo (`Chrome Demo.dc.html` DOI line) but the **publisher** host, so Readability can yield a much shorter blob than the 5,636-word / 23-section demo (`screenshot/toolbar.png`).
2. **Analyze was started** (button or Alt+G). Header `analyzing…` is the `analyzing` status, not the demo’s meta placeholder (the demo replaces stats with `analyzing…`; this capture has **both** stats and analyzing).
3. **Analyze still visible is specified.** If it is only visible (dimmed, `not-allowed`), that matches spec + `App.tsx` + ticket 09. If it is **still clickable** (a second Analysis can start), that **contradicts** `spec.md` (“disable Analyze”) and is a bug: either `status` is not actually `'analyzing'` (pill from somewhere else), `disabled` is not applied, or the loaded build is not this Popup.
4. **No progress bar in spec.** Treat “orange progress bar” as either the terracotta status pill mis-described, or chrome that is not gist.
5. **“Detail: Original”** — spec/demo/implementation label is **Default level**, not Detail (`Chrome Demo.dc.html`; `App.tsx` `label="Default level"`). Likely paraphrase. Original selected is allowed; it only matters for later Tooltip (`spec.md`, Popup item 2).
6. **Pipes vs middle dots.** Implementation formats `1,000 words · 1 section · 3 min read` (`stats.ts` `formatArticleMeta`). Pipes in the fact list are almost certainly paraphrase.
7. **3 min vs 1,000 words.** `readingMinutes` is `max(1, round(words / 210))` (`defaults.ts`). `round(1000 / 210) = 5`, not 3. If the UI literally shows both numbers, either the word count is not 1000 or the loaded build is not this helper. Do not invent a second formula.
8. **Tooltip selected + analyzing ⇒ “doesn’t run” is expected in Slice 1.** Tooltip Mode is a no-op until the heading splitter (`spec.md` story 23; ticket 07 / 10). Analysis, if it ever finishes, only fills the cache. Hover will not show a panel. The user must switch Mode to **Reader** (and have a cached Analysis) to see Cards. Staying on Tooltip while Analyze hangs looks like a dead extension.
9. **No model picker on this screen is specified.** Models live under Settings (`Settings.tsx`). Empty Settings `<select>` plus “auth works” matches `verify-ext` `/models` failure with no catalog fallback, or worktree `hydrateModels` never attaching models (tokens missing in `getState` — less likely if Analyze started). Worktree Analyze can still call `DEFAULT_CODEX_MODEL` (`codex.ts`) when `settings.model` is empty; `verify-ext` **omits** `model` on the POST if unset — and ticket 06 did not know whether Codex accepts that.
10. **Stuck analyzing** is a plausible SW-lifetime bug, not a spec state. If the service worker dies after `writeAnalyzing(true)` and before `finally`, session `analyzing` stays true and every Popup reopen shows analyzing + disabled Analyze (`handlers.ts`; ticket 06 Codex uncertainty: “SW idle-kill”). A hanging Codex request (wrong `stream` / missing `model` / quota without a 429) looks the same until `finally` runs.
11. **Footer is not permission.** `Enabled on journals.sagepub.com` does not mean the Sage host is granted (`spec.md`, footer). Analyze still needs `activeTab` or an optional-host grant.

### Practical reading of the user’s three symptoms

| User report | Against spec / contracts |
|---|---|
| Authorization logs in | Device-code path can succeed while `/codex/models` and `/codex/responses` fail (separate hosts/headers; ADR-0001 vs ticket 06 uncertainties). |
| Models don’t load | Expected empty on the **main** Popup. Empty in **Settings** matches the older `verify-ext` bundle (no catalog fallback) or a failed `GET /codex/models`. |
| Extension doesn’t run | Slice 1 Tooltip is a no-op; Reader only opens after a cached Analysis; Analyze can sit in `analyzing` until Codex returns. The capture is that in-between state, not the demo’s `ready` screenshot. |

---

## Live UI vs spec (fact table)

Only the listed live facts. “Spec / Slice 1” is `spec.md` + worktree Popup unless noted.

| Live fact | Spec / Slice 1 | Implication |
|---|---|---|
| Real Chrome, Sage Journals DOI `10.1177/0272989X17711928` | Demo/fixture is the PMC copy of the same paper | Same Article, different Page; Extraction is generic |
| Sidebar branded “glat” | Brand is **gist** (Caprasimo); Popup is a 312 px **toolbar popup**, not a sidebar | Misread of Caprasimo, or a different extension — not a design alias |
| Header “analyzing…” + orange progress bar | Pill `analyzing…`; **no** progress bar; terracotta `.tag` | Analyzing state; bar is unspecified |
| Title + 1,000 words / 1 section / 3 min | `{words} · {n} section(s) · {min} min read`; Slice 1 = 1 Section; 210 wpm | Detect worked; 1 section expected; 1000 words ≠ 3 min under 210 wpm |
| Large Analyze still visible | Allowed; must be **disabled** | Visible = ok; clickable = spec bug |
| Mode Tooltip | Control kept; no-op in Slice 1 | Hover will not run; switch to Reader after cache |
| “Detail” Original | Label is **Default level** | Paraphrase or other build |
| Ratio Light; Dark Off | Valid settings; defaults are Medium + Light theme + (source) Reader mode | User-changed or non-default build |
| Footer Enabled on journals.sagepub.com + Settings | Specified | Status string, not a grant |
| No model picker | Specified on main Popup | Open Settings to see models |
| Auth ok, models empty, doesn’t run | Auth ≠ catalog ≠ Analyze; Tooltip no-op; analyzing can stick | See §7 |

---

## Source list

### This checkout (`gist extension`)

- `CONTEXT.md`
- `AGENTS.md`
- `docs/agents/domain.md`, `docs/agents/issue-tracker.md`, `docs/agents/triage-labels.md`
- `Chrome extension reader and summarizer/Chrome Demo.dc.html` (popup ~L324–427, reader ~L208–271, tooltip ~L134–163, `popupMeta` ~L645, DOI ~L117)
- `Chrome extension reader and summarizer/_ds/organic-09bb373d-6e9a-4fea-bb4f-db4234faa47b/readme.md`
- `screenshot/toolbar.png`, `screenshot/reader.png`
- `research_claude/sqlite_mv3.md`
- `.scratch/research/auth-and-storage.md`, `.scratch/research/libs-and-ui.md`
- `verify-ext/manifest.json`, `verify-ext/background.js` (older bundled Slice 1)

### Sibling worktree (`gist-extension-cursor`)

- `CONTEXT.md` (later glossary)
- `.scratch/gist-v1/spec.md`, `map.md`, `issues/01`–`10`
- `.scratch/round-3-answers.md`, `.scratch/grilling-status.md`
- `docs/adr/0001-chatgpt-oauth-device-code.md`
- `src/domain/{types,messages,storage-keys,defaults}.ts`
- `src/{auth,cache,extractor,provider,background,ui}/**`
- `entrypoints/{background.ts,gist.content.ts,popup,options}`
- `wxt.config.ts`

### Plans

- `C:\Users\kasra\.cursor\plans\slice_1_mvp_4e549a93.plan.md`
- `C:\Users\kasra\.cursor\plans\resume_gist_grilling_2fbccd27.plan.md`

### Official / first-party (platform)

- Chrome popup: https://developer.chrome.com/docs/extensions/develop/ui/add-popup
- Codex device-code (cited by ADR-0001 / auth research): https://learn.chatgpt.com/docs/auth
- Organic tokens in-repo: `src/ui/organic.css` / DS `readme.md` (not a third-party blog)
