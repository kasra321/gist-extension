# Research: LLM client library + UI stack for the "gist" MV3 extension

Date researched: 2026-08-15. Companion to `auth-and-storage.md` (Codex OAuth facts referenced as A.1–A.3 there). Facts below were read from primary sources (npm registry, GitHub source, official docs) unless marked "reported" or "unverified".

---

## PART A — LLM client for the service worker

Requirements recap: no DOM, worker-safe, small, must hit BOTH `https://chatgpt.com/backend-api/codex/responses` (Bearer + `chatgpt-account-id` header, body forced to `store:false` + `include:["reasoning.encrypted_content"]`) AND plain `api.openai.com` with an API key; streamed structured JSON output wanted.

### A.1 Vercel AI SDK (`ai` + `@ai-sdk/openai`) — RECOMMENDED

Versions at research time (npm registry `/latest`): **`ai` 7.0.66** (deps: `@ai-sdk/gateway`, `@ai-sdk/provider`, `@ai-sdk/provider-utils`; engines `node>=22`; ESM-only since v7) and **`@ai-sdk/openai` 4.0.42** (deps: provider + provider-utils only). Note: the task said "v5/v6" — the current major is **7** (v6 deprecated `streamObject`, v7 renamed `experimental_output` → `output`; migration guide: https://ai-sdk.dev/docs/migration-guides/migration-guide-7-0).

**Bundle size** (bundlephobia API, minified/gzip):
- `ai@7.0.66`: **361 KB min / 89 KB gz**
- `@ai-sdk/openai@4.0.42`: **206 KB min / 49 KB gz**
These overlap in shared deps and tree-shake; you don't need most of `ai` if you only use `streamText`/`Output`. Realistic worker bundle contribution: well under the sum. (Exact tree-shaken number unverified — no Node toolchain was available on this machine to run esbuild; worth measuring once the project scaffolds.)

**Browser/worker compatibility:** No Node APIs in the request path.
- The whole HTTP layer goes through a caller-suppliable fetch: `FetchFunction = typeof globalThis.fetch` (`packages/provider-utils/src/fetch-function.ts`, quoted verbatim — that's the entire file).
- `undici` appears in `@ai-sdk/provider-utils` deps, but it is imported **type-only**; runtime loading happens via `createRequire(...)('undici')` only inside `getDefaultDownloadFetch()` (used for *file downloads*, not LLM calls) and only on a detected Node runtime; in non-Node it returns `globalThis.fetch` (`packages/provider-utils/src/safe-node-fetch.ts`). So bundlers won't pull undici into a worker bundle; mark `undici` as external in the bundler config to be safe.
- `engines: node>=22` is advisory (npm engines field), not a runtime dependency. The SDK is widely run on Cloudflare Workers/edge (V8 isolates ≈ MV3 SW environment). Community articles show the pattern "popup initiates, MV3 service worker runs the SDK call and streams back via messages" (e.g. https://zenn.dev/kesin11/articles/20250228_ai_sdk_chrome_extension). No official "MV3 service worker" support statement exists — **unverified as an official claim, but structurally sound**: the only ambient requirements are `fetch`, `ReadableStream`, `TextDecoder`, all present in MV3 SWs. No `eval`/dynamic codegen (MV3 CSP-safe) — I found no reports of CSP violations from `ai`/`@ai-sdk/openai`.

**Responses API + structured streaming:**
- "Since AI SDK 5, the OpenAI responses API is called by default (unless you specify e.g. 'openai.chat')" — https://ai-sdk.dev/providers/ai-sdk-providers/openai. `openai('gpt-5')` = `openai.responses('gpt-5')`.
- `generateObject`/`streamObject` are **deprecated** (AI SDK 6, vercel/ai#10025); the current API is `streamText({ output: Output.object({ schema }) })` → `partialOutputStream` (partial JSON objects as they stream; not schema-validated until complete) and `Output.array()` → `elementStream` (each element complete + validated). Docs: https://ai-sdk.dev/docs/ai-sdk-core/generating-structured-data.
- Structured output on the Responses API is sent as `text: { format: { type: 'json_schema', strict: strictJsonSchema, name, schema } }` with `strictJsonSchema` defaulting to `true` (verified in `packages/openai/src/responses/openai-responses-language-model.ts`). Docs caveat: optional Zod props must be `.nullable()`, not `.optional()`/`.nullish()`.

**Custom baseURL / fetch / headers — exactly what the Codex endpoint needs:**
```ts
import { createOpenAI } from '@ai-sdk/openai';
const codex = createOpenAI({
  apiKey: 'dummy',                                // header will be overwritten
  baseURL: 'https://chatgpt.com/backend-api/codex', // /responses appended by the responses model? — see note
  headers: { 'chatgpt-account-id': accountId },
  fetch: myFetch, // full interception: rewrite URL, refresh token, mutate body
});
```
`createOpenAI({ headers, baseURL, fetch })` is documented (https://ai-sdk.dev/providers/ai-sdk-providers/openai), and the responses model provably routes every call through `config.fetch` via `postJsonToApi({ ..., fetch: this.config.fetch })` (verified in `openai-responses-language-model.ts`). A custom `fetch(input, init)` can therefore rewrite `${baseURL}/responses` → `https://chatgpt.com/backend-api/codex/responses`, set `Authorization`/`chatgpt-account-id`, and `JSON.parse(init.body)` → mutate → re-stringify.
- **Body rewriting is mostly unnecessary**: `providerOptions: { openai: { store: false, ... } }` sets `store`, and the model **automatically adds `include: ['reasoning.encrypted_content']` when `store === false` and the model is a reasoning model** — verified line: `if (store === false && isReasoningModel) { addInclude('reasoning.encrypted_content'); }` (`openai-responses-language-model.ts`). The docs' listed `include` enum only shows `file_search_call.results`/logprobs values, but the automatic path covers our case; forcing it via custom fetch remains the belt-and-braces option.
- **Precedent — this is exactly how opencode does it (confirmed):** opencode instantiates providers with `import("@ai-sdk/openai").then(m => m.createOpenAI)` and passes `options.baseURL`, `options.apiKey`, `options.fetch`, where the plugin auth loader for ChatGPT OAuth returns `{ apiKey: OAUTH_DUMMY_KEY, async fetch(...) }`; that fetch deletes incoming `authorization`, refreshes the token if `expires < Date.now()`, sets `Bearer` + `ChatGPT-Account-Id`, and rewrites any `/v1/responses` or `/chat/completions` URL to `https://chatgpt.com/backend-api/codex/responses` (verified in `packages/opencode/src/provider/provider.ts` and `packages/opencode/src/plugin/openai/codex.ts` on `dev`). The `numman-ali/opencode-openai-codex-auth` plugin does the same from the outside: custom fetch + `transformRequestForCodex()` setting `body.store = false; body.stream = true; body.instructions = codexInstructions; body.include = resolveInclude(...) /* defaults ["reasoning.encrypted_content"] */; body.max_output_tokens = undefined` (verified in `lib/request/request-transformer.ts`, `lib/request/fetch-helpers.ts`).
- Dual endpoints: instantiate the factory twice — `createOpenAI({ apiKey })` for api.openai.com and the custom-fetch instance for Codex. Same call sites, same `Output.object` streaming.

### A.2 `@mariozechner/pi-ai` / `@earendil-works/pi-ai` (badlogic/pi-mono)

- **`@mariozechner/pi-ai` is deprecated** — npm deprecation notice: "please use @earendil-works/pi-ai instead going forward". Last `@mariozechner` version 0.73.1. Current **`@earendil-works/pi-ai` 0.84.2**, engines node >= 22.19, bundlephobia **183 KB min / 50 KB gz** (tree-shaken entry; the dep tree is heavy: `@anthropic-ai/sdk`, `@aws-sdk/client-bedrock-runtime`, `@google/genai`, `openai`, `undici`, `proxy-agent`, `chalk` — 11 deps). Since 0.80.0 "The root entrypoint … is now core-only and side-effect free" with per-provider subpath exports (`./providers/*`, `./oauth`), so importing only the codex provider avoids most of that.
- **openai-codex provider with Codex OAuth built in: YES.** `src/providers/openai-codex.ts` (base `https://chatgpt.com/backend-api`) + `src/api/openai-codex-responses.ts`: resolves to `https://chatgpt.com/backend-api/codex/responses`, headers `chatgpt-account-id` (from JWT), `originator: "pi"`, `OpenAI-Beta: responses=experimental` (or `responses_websockets=…`), `session-id`, `x-client-request-id`; body always `store:false`, `include` reasoning content, `instructions`, `stream:true`. Streaming = raw `fetch` + own SSE parser (plus optional WebSocket transport). Matches the A.1/A.2 facts in `auth-and-storage.md`.
- **Login flows: all three.** `src/auth/oauth/openai-codex.ts`: (1) browser/localhost callback on **port 1455** (default), (2) **device-code flow** — added in **0.77.0** ("Added OpenAI Codex subscription device-code login as a selectable headless alternative"), 15-min poll timeout, (3) manual paste of code/redirect URL ("Complete login in your browser, or paste the authorization code / redirect URL here:"). `authFlow: "mixed"` on the provider.
- **Browser/worker compatibility: partial.** README: "pi-ai works in browsers. In browser environments, you must pass `apiKey` explicitly" — but also (README, quoted): "OAuth login flows are Node-only." Source shows care taken: `node:http`/`node:crypto` are imported **conditionally** behind `typeof process !== "undefined" && process.versions?.node` guards; `node:zlib` via `process.getBuiltinModule?.()` guard in the responses API. No `browser` field in package.json. So the **request path** should bundle into a worker, and the device-code flow is plain `fetch` (poll callback abstraction in `auth/oauth/device-code.ts` uses only Promises/AbortSignal) — but running the *login* in a browser/SW is **not a supported configuration per the README**; you'd be off the paved path (unverified in practice).
- **Structured JSON output:** tool-call constrained sampling only — "Strict JSON-schema constrained sampling is supported for OpenAI, Anthropic, … Mistral, and Gemini 3 tool calls" via `Tool.constrainedSampling` (added 0.82.0, `strict: 'prefer'|'require'`). The openai-codex responses API file shows **no `text.format`/json_schema response-format support** — structured output there means "define a tool with a schema". No `partialOutputStream`-style typed partial-object streaming.
- Net: great as a *reference implementation* for the Codex wire format (it independently confirms our A.1 facts), but as a dependency it brings a heavy dep tree, a Node-centric OAuth story, fast-moving 0.x churn (rename mid-flight), and weaker structured-output ergonomics than AI SDK.

### A.3 LangChain.js — too heavy, no benefit here

`@langchain/openai@1.5.8` is **421 KB min / 100 KB gz** (bundlephobia) *before* adding `@langchain/core` (peer) — and it wraps the official `openai` npm SDK internally, so you carry both an abstraction layer and the SDK it abstracts. LangChain targets chains/agents/retrievers; for "stream one structured object from two endpoints" it adds a second schema/abstraction layer while still requiring the same custom-fetch work for the Codex endpoint (LangChain exposes `configuration: { baseURL, fetch }` passthrough to the openai client — reported, standard usage; not re-verified in docs during this session). LangChain docs historically list browser/Cloudflare-Workers among supported environments, but the current docs site reorg meant I could not re-verify the environments page (**unverified**). Verdict: ~2x the bytes of AI SDK for less fit. Skip.

### A.4 opencode's provider layer — not reusable

`packages/opencode/package.json`: **`"private": true`**, exports are a wildcard into raw TS source (`"./*": "./src/*.ts"`), deps pinned to Bun-flavored infra and `@opencode-ai/*` workspace packages; the Codex logic lives in `src/plugin/openai/codex.ts` and is wired through opencode's own plugin/auth-loader machinery (`@opencode-ai/plugin`), not a standalone lib. Confirmed **embedded, not importable**. Copy the ~200 lines of custom-fetch logic instead (or the equivalent from `numman-ali/opencode-openai-codex-auth`, MIT-style plugin, same mechanism).

### A.5 Recommendation table

| | AI SDK (`ai`+`@ai-sdk/openai`) | `@earendil-works/pi-ai` | LangChain.js | opencode provider | hand-rolled fetch+SSE |
|---|---|---|---|---|---|
| Worker-safe (no Node APIs in request path) | ✅ verified (undici type-only/guarded) | ✅ request path; OAuth "Node-only" per README | ⚠️ likely, unverified | n/a (private pkg) | ✅ trivially |
| Size (min/gz) | 361+206 KB / 89+49 KB pre-treeshake | 183 KB / 50 KB (+heavy dep tree unless subpath imports) | 421 KB / 100 KB + core | n/a | ~0 |
| Codex endpoint (`chatgpt.com/backend-api/codex/responses`) | via `createOpenAI({baseURL, headers, fetch})` — proven pattern (opencode) | **built in**, incl. device-code login | custom fetch work, no precedent found | built in but locked away | copy A.1 facts |
| Plain api.openai.com w/ API key | ✅ first-class | ✅ | ✅ | — | ✅ |
| Streamed structured JSON | ✅ `Output.object` → `partialOutputStream` / `elementStream`, strict json_schema | tool-call constrained sampling only | via withStructuredOutput (heavier) | — | DIY partial-JSON parsing |
| Churn risk | v7 stable, huge ecosystem | 0.x, renamed packages mid-year | stable | upstream app internals | none |
| **Verdict** | **Use this** | reference impl for wire format | skip | skip | fallback if bundle budget screams |

**Recommendation:** Vercel AI SDK. Two `createOpenAI` instances (API-key and Codex-custom-fetch), `streamText + Output.object`, `providerOptions.openai.store = false` (which auto-adds `reasoning.encrypted_content`). Keep `numman-ali/opencode-openai-codex-auth`'s `request-transformer.ts` open as the crib sheet for Codex body quirks (instructions required, `max_output_tokens` deleted). One caveat to test early: whether the Codex backend accepts `text.format: json_schema` (structured output) — none of the surveyed tools use response-format json_schema against the Codex endpoint (they use tool calls); **unverified whether chatgpt.com/backend-api/codex/responses honors it**. Fallback if rejected: schema-in-prompt + `Output.object`'s repair, or a tool-call with the schema.

---

## PART B — UI stack (extension pages + content-script Shadow DOM UI)

### B.5 What Chrome's official docs say

- Content scripts run in an **isolated world** — "a private execution environment that isn't accessible to the page or other extensions" — which isolates **JavaScript only**; injected CSS and the DOM are shared with the page (https://developer.chrome.com/docs/extensions/develop/concepts/content-scripts). The page discusses CSS injection order ("injected … before any DOM is constructed") but contains **no Shadow-DOM-for-your-UI recommendation and no framework recommendation** — confirmed absent.
- Chrome's extension APIs acknowledge Shadow DOM only via `chrome.dom.openOrClosedShadowRoot()` (https://developer.chrome.com/docs/extensions/reference/api/dom) — for *reading* page shadow roots, not for building UI.
- So: Shadow DOM as content-script UI isolation is **community best practice**, not an official mandate. Chrome recommends no framework at all. The ecosystem's standard answer is a ShadowRoot host element + your CSS injected inside it (WXT wraps exactly this).

### B.6 Tailwind v4 in a Shadow root — current state

- **Verified in source:** Tailwind v4 emits theme variables on **`:root, :host`** (`packages/tailwindcss/src/index.ts`: `styleRule(':root, :host', [])`) and preflight uses `html, :host`. Changelog **v4.0.15 (2025-03-20): "Ensure CSS theme variables are available within shadow roots" (PR #15975)**. So the ":root vs :host" problem from early v4 is fixed *provided the compiled CSS is injected inside the shadow root* (`:host` then matches the host element).
- **Remaining real problem: `@property`.** Tailwind v4 registers `--tw-*` defaults with `@property`, and "@property declarations do not do anything when attached within a shadow-root" (spec limitation; tracked in tailwindlabs/tailwindcss#15005, discussions #16772/#17479). Symptoms: `border` (missing `--tw-border-style`), `shadow-*`, gradients, transforms silently break inside shadow roots.
  - Tailwind's own mitigation: it emits **fallback rules for `@property`** (the `Polyfills.AtProperty` flag in `src/index.ts`, emitted for older-browser support); whether the current fallback output fully covers shadow roots was **not conclusively verified** — test `border`/`shadow` early.
  - Known-good workarounds: (a) hoist the `CSSPropertyRule`s into the top document (`document.adoptedStyleSheets`) while the rest of the sheet goes into `shadowRoot.adoptedStyleSheets` — walkthrough: https://meefik.dev/2025/03/19/tailwindcss-and-shadow-dom/; (b) manually redeclare the `--tw-*` defaults on `:host` (community reset list in discussion #15556).
- **WXT + Tailwind:** setup = `@tailwindcss/vite` plugin in `wxt.config.ts` + `@import "tailwindcss"` in an asset CSS + `cssInjectionMode: 'ui'`; WXT bundles all CSS the content script imports into one file, fetches it as text and puts it in a `<style>` inside the shadow root (maintainer, wxt-dev/wxt#636: "that file is fetched as text and added inside the shadow root"). No dedicated official WXT "Tailwind guide" page — coverage is the FAQ + discussions (#819, #636) + community guides (e.g. https://zenn.dev/junk/articles/d5d6e1f73ecd51). WXT FAQ rem gotcha: `rem` resolves against the host page's `<html>` font-size, so Tailwind UIs change scale on sites like Reddit; fix = `postcss-rem-to-responsive-pixel` (https://wxt.dev/guide/resources/faq.html).

### B.7 shadcn/ui (Radix) in a Shadow root — footgun

- Radix overlays (Dialog/Popover/Tooltip/DropdownMenu/HoverCard) **portal into `document.body` by default**, i.e. *outside* your shadow root, where none of your shadow-scoped styles apply. Radix primitives do expose a `container` prop on their `Portal` parts, but **shadcn's generated wrappers don't pass it through** — open feature request shadcn-ui/ui#9964 (filed 2026-03-11, still open, PR #9966 unmerged) and discussion #7313. Real-world confirmation in extension land: wxt-dev/wxt#1154 (HoverCardContent renders unstyled; closed "not planned").
- Workaround is possible because shadcn code is vendored into your repo: edit each overlay component to accept/forward `container={shadowRootContainer}`, provide the container via React context from `createShadowRootUi`'s `onMount(container, shadow, shadowHost)`. WXT's FAQ documents the React portal-container pattern. But you must ALSO carry the Tailwind `@property` fixes (B.6) and CVA class generation, and every `npx shadcn add` re-vendors components you must re-patch. Community verdict: "You have to choose: Shadow DOM or portals. Can't have both [without patching]" (https://dev.to/ujja/i-know-this-will-upset-some-devs-but-tailwind-shadcnui-shadow-dom-pain-44l7). **Practical for popup/options pages (normal documents, no shadow root); a footgun inside content-script shadow roots.**

### B.8 WXT vs CRXJS

- **WXT 0.21.4** (npm; engines node>=22, Vite 8). React via `modules: ['@wxt-dev/module-react']` (`@wxt-dev/module-react@1.2.2` wrapping `@vitejs/plugin-react`). Entrypoints are file-convention based: `entrypoints/popup/index.html`, `entrypoints/options/index.html`, `entrypoints/background.ts`, `entrypoints/*.content.ts` — WXT generates the manifest, builds each entrypoint, zips for store upload. `createShadowRootUi(ctx, { name, position, anchor, css, isolateEvents, inheritStyles, onMount(container, shadow, shadowHost) })` — async "because it has to load the CSS via a network call" (https://wxt.dev/api/reference/wxt/utils/content-script-ui/shadow-root/functions/createShadowRootUi.html; overview: https://wxt.dev/guide/essentials/content-scripts.html). HMR: full HMR for HTML pages (popup/options); content scripts get per-file **reload** ("registers content scripts dynamically so they can be reloaded individually when a file is saved without reloading your entire extension" — FAQ), and true HMR only for iframe-mode UIs. Notable complaints: shadow-root UI table itself marks HMR ❌ for shadow UIs; the rem-scaling FAQ issue; occasional shadow-UI breakage reports (wxt#2041).
- **CRXJS in 3 lines:** `@crxjs/vite-plugin@2.7.1`, Vite 3–8. Near-death in Feb 2025 ("without a new maintenance team in place by March 31, 2025, this repository will be archived" — jacksteamdev), then revived: coordinator @colearendt joined Mar 2025, v2.0 shipped Jun 2025, and releases continue through 2026 (2.7.x, Vite 8 support) — community-maintained, smaller team (crxjs/chrome-extension-tools#974). It is a *Vite plugin*, not a framework: best content-script HMR, but no `createShadowRootUi` equivalent, no manifest conventions, no zip/publish tooling (WXT's own comparison: https://wxt.dev/guide/resources/compare.html — take with a grain of salt, but the feature gaps are factual). Choose CRXJS only if you want bare Vite; WXT is the safer default for a first extension.

### B.9 Recommendation given the Organic design system (plain CSS classes + custom properties)

The DS is already framework-free: `.btn`, `.tag`, `.card`, `.seg` + tokens (`--color-accent`, …). That changes the calculus — Tailwind would be a *second* styling system layered on top of an existing one.

| Option | Popup/Options | Content-script shadow UI | Cost |
|---|---|---|---|
| **React + plain DS CSS (+ CSS Modules for layout)** | trivial — link the stylesheet | trivial — pass DS css into `createShadowRootUi` `css` / import it; tokens on `:root` need a `:root, :host` selector tweak (one-line change in the DS sheet) | none beyond what exists |
| React + Tailwind v4 (`@theme` mapping Organic tokens) | fine | works but: `@property`/`--tw-*` shadow issues, rem scaling, duplicated token source of truth | medium, ongoing |
| React + Tailwind + shadcn | fine in pages | portal patching + Tailwind caveats + re-patching on component updates | high |

**Recommendation for both (a) popup/options and (b) Tooltip/Reader overlays: React + the plain Organic CSS + CSS Modules for component-local layout.** One stylesheet, injected as a `<link>` in extension pages and into the shadow root via WXT's `cssInjectionMode: 'ui'` for content scripts. Only DS change needed: declare tokens on `:root, :host` (mirroring Tailwind's own fix) so they resolve inside the shadow root; use `px`-based sizing in overlay components (avoids the WXT rem gotcha entirely — plain CSS makes this easy, unlike Tailwind's rem-based scale). No @property anywhere, no portal problem (write the tooltip/dialog inside the shadow tree; for a full-viewport reader overlay, `position: fixed` on an element *inside* the shadow root works fine — no portal needed). If a complex primitive is ever needed (combobox, focus trap), pull a headless lib (Radix primitive directly, or Floating UI) and style it with DS classes — that keeps the portal `container` under your control instead of shadcn's wrappers. This is also the lowest-concept-count path for a developer new to extensions: the only new ideas are WXT entrypoints and `createShadowRootUi`.

---

## PART C — quick facts

### C.10 Built-in Reading mode / Readability API — NO

Chrome's Reading-mode side panel is a user feature with **no extension API**; the extension API surface has `chrome.readingList` (https://developer.chrome.com/docs/extensions/reference/api/readingList) which manages the *reading-list bookmarks*, not content extraction — nothing like `chrome.readingMode` exists in the API reference (https://developer.chrome.com/docs/extensions/reference/api). All reader-mode extensions ship their own extractor, typically Mozilla Readability.
- **`@mozilla/readability` 0.6.0**: zero runtime deps, 155 KB unpacked, **34 KB min / 11 KB gz** (bundlephobia). It requires a live `Document`: "To parse a document, you must create a new `Readability` object from a DOM document object" and "The `parse()` method works by modifying the DOM … you can avoid this by passing the clone of the `document` object" (README). MV3 service workers have **no DOM/DOMParser**, so run it **in the content script** on `document.cloneNode(true)` (optionally gate on `isProbablyReaderable()`), then message the extracted article to the SW. (Alternative if SW-side parsing were ever needed: an offscreen document has DOMParser — same pattern as the SQLite findings in auth-and-storage.md Part B — but content-script-side is simpler and has the real page context for relative URLs.)

### C.11 chrome.commands shortcuts

- User-configurable: yes — "The user can manually add more shortcuts from the `chrome://extensions/shortcuts` dialog", and users can remap/global-ize any command there. Max **4 suggested** default shortcuts per extension; `chrome.commands.getAll()` reports which are active. https://developer.chrome.com/docs/extensions/reference/api/commands
- Opening that page: Chrome has no `commands.openShortcutSettings()` (that's Firefox-only), but MDN's compat note states: "Chrome doesn't support this function. In Chrome, `chrome://extensions/shortcuts` can be opened using the `tabs.create` function." → `chrome.tabs.create({ url: 'chrome://extensions/shortcuts' })` works (extension API context bypasses the renderer block on chrome:// URLs). https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/commands/openShortcutSettings

### C.12 Cache for <5 MB JSON per article

- `chrome.storage.local`: "The storage limit is 10 MB (5 MB in Chrome 113 and earlier), but can be increased by requesting the `"unlimitedStorage"` permission." With `unlimitedStorage` the quota "will be ignored". No documented per-item limit for `local` (unlike `sync`: 100 KB total / 8 KB per item / write-rate limits; `session`: 10 MB in-memory). Values must be JSON-serializable; docs warn "Storing data has performance costs". https://developer.chrome.com/docs/extensions/reference/api/storage
- IndexedDB: also available in the MV3 SW, unlimited with `unlimitedStorage`, indexed queries, structured clone (no stringify) — but more ceremony (or a Dexie dep). See auth-and-storage.md B.6.
- **v1 recommendation: `chrome.storage.local` + `unlimitedStorage`**, one key per article (e.g. `article:<urlHash>` → `{meta, json, savedAt}`) plus a small LRU index key. It's the simplest possible API (`await chrome.storage.local.get/set`), survives SW restarts, and 5 MB values are fine once the 10 MB cap is lifted. Two caveats: each `get` deserializes the whole value (fine at ~5 MB, don't put *all* articles under one key), and if the roadmap already includes the pinned-notes IndexedDB/Dexie store from auth-and-storage.md B.6, putting article JSON in the same Dexie DB instead is equally reasonable — choose storage.local only when it's the *only* store, choose Dexie when Dexie is already there.

---

## Source list (primary)

- npm registry: `ai@7.0.66`, `@ai-sdk/openai@4.0.42`, `@earendil-works/pi-ai@0.84.2`, `@mariozechner/pi-ai@0.73.1` (deprecated), `@langchain/openai@1.5.8`, `wxt@0.21.4`, `@wxt-dev/module-react@1.2.2`, `@crxjs/vite-plugin@2.7.1`, `@mozilla/readability@0.6.0` — via registry.npmjs.org + bundlephobia.com/api/size
- https://ai-sdk.dev/providers/ai-sdk-providers/openai · https://ai-sdk.dev/docs/ai-sdk-core/generating-structured-data · https://ai-sdk.dev/docs/migration-guides/migration-guide-7-0 · vercel/ai issues #10025, #12380
- vercel/ai source: `packages/openai/src/responses/openai-responses-language-model.ts`, `packages/provider-utils/src/{fetch-function,safe-node-fetch,fetch-with-validated-redirects,is-browser-runtime}.ts`, `packages/provider-utils/package.json`
- opencode source (`anomalyco/opencode@dev`): `packages/opencode/src/provider/provider.ts`, `src/plugin/openai/codex.ts`, `package.json` (`private: true`)
- numman-ali/opencode-openai-codex-auth: `lib/request/{fetch-helpers,request-transformer}.ts`
- badlogic/pi-mono (earendil-works/pi): `packages/ai/README.md`, `CHANGELOG.md` (0.71.0/0.75.5/0.77.0/0.80.0/0.82.0), `src/auth/oauth/{openai-codex,device-code}.ts`, `src/api/openai-codex-responses.ts`, `src/providers/openai-codex.ts`; issue #2635; oauth docs mirror https://mintlify.wiki/badlogic/pi-mono/ai/oauth
- Chrome docs: /docs/extensions/develop/concepts/content-scripts · /docs/extensions/reference/api/{dom,commands,storage,readingList} · MDN commands/openShortcutSettings
- Tailwind: source `packages/tailwindcss/src/index.ts` (`:root, :host`), `preflight.css` (`html, :host`), CHANGELOG 4.0.15 (PR #15975), issue #15005, discussions #15556/#16772/#17479/#17755, https://meefik.dev/2025/03/19/tailwindcss-and-shadow-dom/
- WXT: https://wxt.dev/guide/essentials/content-scripts.html · /guide/resources/faq.html · /guide/essentials/frontend-frameworks.html · /guide/resources/compare.html · API ref createShadowRootUi · discussions #636/#819, issues #1154/#2041
- shadcn/Radix: shadcn-ui/ui issue #9964, discussion #7313; https://dev.to/ujja/i-know-this-will-upset-some-devs-but-tailwind-shadcnui-shadow-dom-pain-44l7
- CRXJS: crxjs/chrome-extension-tools discussion #974
- Community: https://zenn.dev/kesin11/articles/20250228_ai_sdk_chrome_extension · https://zenn.dev/junk/articles/d5d6e1f73ecd51
