# gist

A Chrome extension that reads the article on the current page and offers three summary
levels for every section — instantly on hover, or as a full reader view.

## Language

### Content

**Page**:
The raw browser tab and its DOM, exactly as the site serves it.
_Avoid_: document, site, website

**Article**:
The main readable content extracted from a Page — title, byline, and an ordered list of Sections. Only Pages that yield an Article are summarized.
_Avoid_: page, document, content, paper

**Section**:
One heading plus the paragraphs beneath it, up to the next heading of the same or higher rank. The unit of summarization.
_Avoid_: chapter, block, chunk

**Section group**:
A heading with no body of its own that only groups Sections beneath it (e.g. "Methods" above several h3 Sections). Rendered as a label, never summarized.
_Avoid_: parent section, header

**Paragraph**:
One body paragraph of a Section, verbatim from the Page.

### Summaries

**Level**:
How compressed a Section is shown. Exactly three: L1 Original, L2 Condensed, L3 Takeaways.
_Avoid_: mode, depth, zoom, tier

**Original (L1)**:
The Section's Paragraphs, verbatim.
_Avoid_: full, raw

**Condensed (L2)**:
A single paragraph of prose that restates the Section at reduced length.
_Avoid_: summary, abstract, tl;dr

**Takeaways (L3)**:
Two to five short bullet points capturing the Section's key claims, numbers and terms.
_Avoid_: bullets, highlights, key points

**Ratio**:
How aggressively Condensed cuts: Light, Medium, or Tight. Applied to a Condensed text without another model call.
_Avoid_: compression, density, length

**Analysis**:
The job that turns an Article into Condensed and Takeaways for every Section, with word counts per Level. Runs once per Article and is cached; nothing computes on hover.
_Avoid_: summarization, processing, pipeline, generation

### Surfaces

**Mode**:
How summaries are surfaced on a Page: Tooltip or Reader.
_Avoid_: view, layout

**Tooltip**:
The Mode where hovering a Section heading on the unmodified Page shows that Section's summary at the current default Level.
_Avoid_: popover, hover card

**Reader**:
The Mode where the Page is covered by a themed overlay showing every Section as a card whose Level the user can cycle. Light and Dark themes.
_Avoid_: reader mode, overlay, takeover, focus view

**Popup**:
The panel opened from the toolbar icon: article status, Mode, default Level, Ratio, theme, and Settings.
_Avoid_: menu, panel

**Settings**:
The Popup sub-page for model provider, sign-in, and per-site behaviour.
_Avoid_: options, preferences, config

### Behaviour

**Enabled site**:
A hostname the user has allowed gist to run on. Analysis is manual on every site unless the user turns on automatic Analysis for that site in Settings.
_Avoid_: whitelisted, allowed, active

**Provider**:
The model backend that performs Analysis (e.g. ChatGPT sign-in, OpenAI API key). Swappable behind one interface.
_Avoid_: model, backend, LLM

### Deferred (phase 2 — terms reserved, not yet built)

**Pin**:
Saving one Takeaway or one Section's text at its current Level to the Dossier.

**Dossier**:
The persistent collection of Pins, organised per Article, that outlives the tab.
_Avoid_: notes, clipboard, collection, scratchpad

**Draft**:
The summary composed from the Dossier's Pins.
_Avoid_: compose, export, digest
