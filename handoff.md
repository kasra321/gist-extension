# Slice 1 takeover

Vocabulary: worktree `CONTEXT.md` (Card, Badge, Prompt, Extraction).

## Takeover

**Work here:** `C:\Users\kasra\Documents\Projects\gist-extension-cursor` on `cursor/round-3`. Slice 1 source and the uncommitted fixer live only in this worktree.

**Read here:** `c:\Users\kasra\Documents\Projects\gist extension` (`main`) — design, `research_claude/`, Claude snapshot. Reload Chrome from the worktree `.output/chrome-mv3`. `verify-ext/` is a stale bundle.

**Already true**

- Slice 1 at `82c4ed4`: Popup, Settings, Reader, Badge, Alt+G, ChatGPT device-code. Model picker is Settings-only. Footer `Enabled on {host}` is status, not a grant.
- Uncommitted fixer on `82c4ed4` (Analyze gesture, analyzing races, catalog-first models, Codex timeouts). Last run: `npm test` 27/27, `npm run typecheck` clean, `npm run build` (`.output/chrome-mv3` newer than sources as of 2026-08-15 18:01).
- Reviews on `a8f38bd...82c4ed4` — use them; start at live-verify. Fixer closed Analyze-never-sent, analyzing/storage race, empty models. Remaining: [Open](#open--skipped). Adversarial write-up: worktree `.scratch/gist-v1/issues/10-adversarial-review.md`.

**Product:** gist is a personal Article reader — three Levels per Section, Analysis once, cache. Not a chat app, Side Panel, Dossier, or auto-summarizer.

**Handoff done when:** Sage live-verify in [Steps](#steps) passes or the first failing step is recorded; ship-blockers, commit, push, and merge run only on those step branches.

---

## Steps

### 1. Confirm the worktree

`cd` to `C:\Users\kasra\Documents\Projects\gist-extension-cursor`. Read `git status`, `git rev-parse HEAD`, and the dirty list.

**Done when:** HEAD is `82c4ed4dda43a2b98dc46406e7458e25dbe1ea90` on `cursor/round-3`, and the dirty set matches [State](#state) (update State in this file if disk drifted).

### 2. Reload unpacked gist

ID and path: [State](#state). If any Slice 1 file is newer than `.output/chrome-mv3/manifest.json`, `npm run build` then reload.

**Done when:** `chrome://extensions` shows that ID loaded from the worktree `.output/chrome-mv3` after a reload.

### 3. Live-verify Analyze → cache → Reader

Page: `https://journals.sagepub.com/doi/10.1177/0272989X17711928` (paywalled; extractor may treat the abstract as the Article). Use the human Chrome profile (ChatGPT already signed in last session).

On that tab: open Popup → Analyze → Reader.

**Done when every item is observed, or the first failure is written (which item, Popup status, SW error):**

- Popup stays open through Analyze (SW `permissions.request` is the gesture; Popup sends `{ type: 'analyze', host }`).
- Status goes analyzing, Analyze disabled, then `ready` with the cached check.
- Reader covers the Page with Cards; Esc / ✕ / light-dismiss returns to the Page.
- Tooltip Mode: pills change; Page headings stay bare (specified no-op).
- Footer `Enabled on journals.sagepub.com` as status.
- Second Analyze on the same URL is a cache hit (no second Codex call).

### 4. MCP DevTools (user-ask only)

Add `--autoConnect` to the existing `chrome-devtools` args in workspace `.mcp.json`. The user clicks **Allow remote debugging?** on the real profile. Last session: `--browserUrl` → `127.0.0.1:9222` returned HTTP 404; `--autoConnect` is the attach path.

**Done when:** skipped (no user ask), **or** `--autoConnect` is in that file, the dialog was allowed, and MCP `list_pages` sees the Sage tab.

### 5. Remaining ship-blockers

Code a blocker from [Open](#open--skipped) only when the user asks **or** step 3 failed for that reason. After an edit: `npm test`, `npm run typecheck`, `npm run build`, then steps 2–3.

**Done when:** no extra blockers were coded, **or** each requested/failing blocker meets its [Open](#open--skipped) criterion.

### 6. Commit / push / merge

User-ask only. Live Slice 1 behaviour is the dirty fixer; `82c4ed4` is the last commit.

- **Commit:** stage the [State](#state) dirty files; message = why (Analyze gesture + analyzing races + catalog). `git status` clean except files the user left out.
- **Push:** from the worktree, `git push -u origin HEAD` on `cursor/round-3` (existing `origin` in State). Ask before adding any other remote.
- **Merge:** stay on `cursor/round-3` until the user asks. `main` diverged at `a8f38bd` (`a4a17f5` = research + `verify-ext`).

**Done when:** the asked git action succeeded and the unasked ones were left alone.

---

## State

Verified 2026-08-15 ~18:10 local.

| Tree | Path | Git |
|---|---|---|
| Workspace | `c:\Users\kasra\Documents\Projects\gist extension` | `main` @ `a4a17f5` (`push 1`), clean, `origin/main` |
| worktree | `C:\Users\kasra\Documents\Projects\gist-extension-cursor` | `cursor/round-3` @ `82c4ed4` + dirty fixer; no upstream |

`origin` (both trees): `https://github.com/kasra321/gist-extension.git`. Remote tips: `origin/main` only.

**Dirty (worktree)** — modified: `entrypoints/background.ts`, `src/auth/index.ts`, `src/background/handlers.ts`, `src/background/storage.ts`, `src/domain/messages.ts` (`analyze.host?`), `src/provider/codex.ts`, `src/provider/index.ts`, `src/ui/popup/App.tsx`, `src/ui/popup/Settings.tsx`, `src/ui/popup/usePopup.ts`, `tests/auth.test.ts`. Untracked: `tests/provider/catalog.test.ts`.

**Chrome:** ID `opeaknidjmojcjnpofaggjcfbliecgpm` ← worktree `.output/chrome-mv3`.

**Auth / cache (last live — re-read storage; leave tokens in the SW):** JWT-shaped access token, `account_id` set, cache empty. Brand word is **gist** (Caprasimo; reads as “glat”).

### Analyze (current fixer)

Popup `usePopup.analyze` sets local analyzing and sends `{ type: 'analyze', host }` immediately. SW listener starts `permissions.request({ origins: ['*://' + host + '/*'] })` as the first call when `type === 'analyze'` and `host` is set, then awaits it before `handleMessage`. Denied/invalid still runs Analyze (`activeTab` / existing grant).

`handleAnalyze` `writeAnalyzing(true)` before detect/Codex; `finally` writes false. `statusFor` prefers analyzing. `detect` during analyzing does not persist `lastDetect`. Popup `pull` keeps analyzing when `getState` returns `analyze`. `writeAnalyzing` no-ops when the value already matches; SW boot `writeAnalyzing(false)` clears only a stuck true.

Timeouts: 8s `/models`, 90s Analysis. `getState` hydrates from `CODEX_CATALOG` first; `listCodexModels` has an in-flight lock. Catalog is never empty. `saveSettings` skips an unchanged write. Popup ignores settings-only `storage.onChanged`. Settings uses `patchSettings` + exported `isSignedIn`. Codex helpers inlined; `analyzeArticle` stub gone.

### Login poll (current)

`login-poll` alarm (1 min) + `resumeLoginPoll` on SW start and on `token-refresh`. In-flight guard (`loginPollTask`) so two loops cannot race. Ticks still use `waitInterval` (`setTimeout`) and SW globals (`loginPollGeneration`, `loginPollAbort`, `loginPollTask`, `loginPollEpoch`).

---

## Pointers

| Branch | File |
|---|---|
| Product / stories / seams | worktree `.scratch/gist-v1/spec.md` |
| Ticket map (01–10 resolved) | worktree `.scratch/gist-v1/map.md` → `issues/NN-*.md` |
| Intent research | workspace `research_claude/original-intents-and-mvp.md` |
| Design | `Chrome extension reader and summarizer/Chrome Demo.dc.html` (Organic: `_ds/organic-*/styles.css`) |
| Domain locks | worktree `CONTEXT.md`, `docs/adr/0001-chatgpt-oauth-device-code.md`, `src/domain/` |
| MV3 | worktree `.claude/skills/chrome-extensions/SKILL.md` |
| HTML/CSS / client JS | workspace `.claude/skills/modern-web-guidance/SKILL.md` (first on those edits) |
| MCP argv | workspace `.mcp.json` |
| MCP `install_extension` | issue 10 Comments: copy `.output/chrome-mv3` → `%TEMP%\gist-chrome-mv3` |

---

## Open / skipped

### Open (code only after step 5)

- **Login poll / SW globals** — alarms already resume. Remaining: ticks from `chrome.alarms`; drop SW login-poll `let`s and `setTimeout` wait. **Done when:** a SW kill mid-device-code still finishes login from session `loginPoll`, and `handlers.ts` holds no login-poll `let`.
- **Paywall / abstract-as-Article** — Sage abstract can extract and cache as the Article (URL key; issue 03). **Done when:** cache key or extractor distinguishes abstract-only vs full text so a later full Article is not served the abstract Analysis.
- **Disconnect** — Settings shows connected; no locked message clears tokens. **Done when:** signed-in Settings clears `auth.tokens` and returns signed-out (`clearTokens`; add a message only if the locked union cannot express it).
- **Normal Extraction** — `extractArticle` returns `null` when `!isProbablyReaderable` before the Normal branch. Spec: Normal = visible text as-is. **Done when:** Normal skips that gate; chrome-only empty Pages still return `null` via empty title/text.

### Skipped (Slice 1)

- Tooltip Mode (story 24 later; story 23 ships without it).
- Side Panel, Dossier / Pin / Draft, Cursor Provider, API keys, `<all_urls>`, Tailwind/shadcn, Dexie/SQLite.
- Auto-Analysis on visit.

---

## Guardrails

- Edit Slice 1 in the worktree. Workspace `main` is snapshot + research + design.
- Commit, push, merge: [step 6](#6-commit--push--merge) only.
- Reuse `src/domain/messages.ts` and `src/domain/storage-keys.ts`. Session extras `lastDetect` / `loginPoll` / `models` already live in `storage.ts` — fold into `SESSION_KEYS` only when already editing that file.
- Tokens stay in the SW (`src/auth`, `src/background/storage.ts`, Codex `Authorization`). Surfaces read `getState`.
- Host defaults stay OpenAI-only; optional host is the Analyze fallback. `permissions.request` stays the first call in the analyze listener.
