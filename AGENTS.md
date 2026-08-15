# gist — Chrome extension

Reader & summarizer Chrome extension (Manifest V3). Design source of truth is the
Claude Design export in `Chrome extension reader and summarizer/` (primary spec:
`Chrome Demo.dc.html`; design system: Organic, `_ds/organic-*/styles.css`).

## Agent skills

### Issue tracker

Issues and specs live as local markdown under `.scratch/<feature>/` in this repo (no remote). See `docs/agents/issue-tracker.md`.

### Triage labels

The five canonical labels, unchanged: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `CONTEXT.md` plus `docs/adr/` at the repo root. See `docs/agents/domain.md`.
