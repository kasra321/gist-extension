# Claude's last research pass (SQLite in MV3)

Raw tool transcript from the session that hit the usage limit, plus the written findings at the end. Phase-2 only — v1 still uses `chrome.storage.local` for the Analysis cache.

Sources include [sqlite persistence.md](https://sqlite.org/wasm/doc/trunk/persistence.md), [wa-sqlite](https://github.com/rhashimoto/wa-sqlite), [Chrome offscreen API](https://developer.chrome.com/docs/extensions/reference/api/offscreen), [storage and cookies](https://developer.chrome.com/docs/extensions/develop/concepts/storage-and-cookies), [w3c/webextensions#352](https://github.com/w3c/webextensions/issues/352), [Chromium extensions thread](https://groups.google.com/a/chromium.org/g/chromium-extensions/c/WsxV-5CqAko), [clmnin/sqlite-opfs-mv3](https://github.com/clmnin/sqlite-opfs-mv3), [sql.js](https://github.com/sql-js/sql.js), [Chrome storage quotas](https://developer.chrome.com/docs/extensions/reference/api/storage).

---

## Findings: real SQLite in a Chrome MV3 extension vs IndexedDB

### 0. Two hard platform constraints

The MV3 extension service worker cannot spawn dedicated Workers. `new Worker()` in a service worker throws `ReferenceError: Worker is not defined`; the SW spec forbids nested workers (tracked as crbug 1219164 / [whatwg/html#8362](https://github.com/whatwg/html/issues/8362); Chromium extensions group thread ["MV3: creating new Worker from the service worker?"](https://groups.google.com/a/chromium.org/g/chromium-extensions/c/g4C4QU8JgNo)). Also, `createSyncAccessHandle` (the OPFS primitive SQLite needs) is only exposed in dedicated Workers, not service workers ([Chromium extensions thread "SQLite wasm and OPFS"](https://groups.google.com/a/chromium.org/g/chromium-extensions/c/WsxV-5CqAko)).

Offscreen documents are normal DOM pages that can spawn Workers. `chrome.offscreen` reasons include `WORKERS` ("spawning workers"). Only one offscreen document per extension at a time; only `chrome.runtime` extension API available inside; no lifetime limit for any reason except `AUDIO_PLAYBACK` (30 s idle) — but the SW that created it can die, and you must close/recreate it yourself ([offscreen API](https://developer.chrome.com/docs/extensions/reference/api/offscreen)). `WORKERS` is exactly the reason to use for DB work.

OPFS on `chrome-extension://` origins: works, when accessed from a dedicated Worker spawned by an extension page/offscreen doc. Google's Jackie Han advises creating workers in extension pages; content scripts don't work because they're out of the extension origin. Working sample: [clmnin/sqlite-opfs-mv3](https://github.com/clmnin/sqlite-opfs-mv3). The gap is formalised in [w3c/webextensions#352](https://github.com/w3c/webextensions/issues/352).

Cross-origin isolation / SharedArrayBuffer: MV3 has manifest keys `cross_origin_embedder_policy` and `cross_origin_opener_policy` (Chrome 93+) that set COEP/COOP for the extension origin. Use `{"value":"require-corp"}` / `{"value":"same-origin"}`. Jackie Han states SAB "works in extensions without those two HTTP headers" — treat as reported, not doc-verified; adding the manifest keys is the safe path.

### (a) `@sqlite.org/sqlite-wasm`

From [persistence.md](https://sqlite.org/wasm/doc/trunk/persistence.md):

- **opfs VFS:** only available when `sqlite3.js` is loaded from a Worker thread; SharedArrayBuffer required; COOP/COEP headers required; no two database handles can have the same OPFS-hosted database open at one time.
- **opfs-sahpool VFS:** only available in Worker threads; does not require COOP/COEP; does not support multiple simultaneous connections.
- **kvvfs:** main thread only, ~5 MB — not useful here.

Where it works: (1) SW: no; (2) offscreen doc: yes — spawn a Worker, use opfs-sahpool (no COOP/COEP) or opfs (add manifest COOP/COEP keys); (3) side panel/extension page: yes, same as offscreen — but only one context can hold opfs-sahpool, so route all DB access through a single owner (offscreen doc + `chrome.runtime` messaging).

### (b) wa-sqlite

Every VFS in the [examples table](https://github.com/rhashimoto/wa-sqlite/tree/master/src/examples) is "No COOP/COEP requirements". `IDBBatchAtomicVFS`, `OPFSAnyContextVFS`, `MemoryVFS` = all contexts; most OPFS VFSes = Worker only.

Where it works: (1) SW: IDBBatchAtomicVFS / OPFSAnyContextVFS in principle, poor fit for SW lifetime; (2) offscreen doc: yes; (3) extension pages: yes.

### (c) sql.js

Pure in-memory; persistence = `db.export()` → `Uint8Array` you store elsewhere. No Worker or SAB required. Downsides: whole-DB rewrite on each save; SW may be killed before flush.

### IndexedDB / Dexie in MV3

IndexedDB and Cache Storage are accessible in service workers. `chrome.storage.local` = 10 MB, ignored with `unlimitedStorage`. Dexie is a thin IndexedDB wrapper and works wherever IndexedDB does.

### Recommendation

For persist-pins / stored documents later: IndexedDB via Dexie in the service worker + `unlimitedStorage`. Only reach for real SQLite if you truly need SQL/FTS/joins; then: offscreen document (`reasons: ["WORKERS"]`) → dedicated Worker → sqlite-wasm opfs-sahpool (or wa-sqlite OPFSCoopSyncVFS), other contexts talk via `chrome.runtime` messages. Avoid sql.js except for tiny, read-mostly datasets.
