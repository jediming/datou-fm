# datou-fm
datou.fm website

- `index.html` — the whole site, in both languages. Every piece of text carries a Chinese and an English version
  (`<span class="zh">…</span><span class="en" lang="en">…</span>`); `<html lang>` decides which is shown.
- `en/index.html` — **paused since 2026-12-09** (deleted; see "English: paused" below). When English is back:
  **generated**, never edited by hand. After any change to `index.html` run
  `python3 tools/build-en.py` and commit both files (`--check` tells you if it is stale).
- Mandarin is always the default at `/`; English lives at `/en/`. The header switch flips the language in place.

Landing-page rule:
1. `/` opens in Mandarin and `/en/` in English — an explicit URL always wins.
2. First visit on `/`: if the browser lists no Chinese language at all, a small "Read in English →" hint appears
   under the header. Nothing switches on its own. Dismissing the hint is remembered.
3. A language chosen via the switch (or the hint) is remembered on that device and applied on later landings
   on `/` (the address bar is updated to `/en/` to match). Nothing is stored until the visitor chooses.

## English: paused (2026-12-09)

The English page is switched off while we focus on the Mandarin site. What is off: _redirects sends /en/ to /; one CSS rule at the end of the <style> block hides the language switch and the hint; the head script clears a remembered English choice; en/index.html is deleted; the English hreflang link and the /en/ sitemap entry are removed. The English text inside index.html is kept.

To bring English back: write English titles and notes for every episode added since (tools/build-en.py stops without them); delete the _redirects lines and the CSS rule; restore the head script line, the hreflang link and the sitemap entries from this commit's parent; run python3 tools/build-en.py; commit.
