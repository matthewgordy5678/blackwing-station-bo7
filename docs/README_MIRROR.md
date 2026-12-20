# Blackwing Station Ultimate — Public Edition (GitHub Mirror)

A static, no-login mirror of the **Blackwing Hub — Public Edition, Hub v38**,
exported from the Muse Space on **2026-12-20**. This replaces the Hub v36
mirror package. Since v36, the page gained the Independent Edition Phase 1
inventory on the Roadmap — with its totals corrected in v38 to match the
inventory's own per-system breakdown (**14 exist, 25 partial, 8 missing** of
47 components) — and an explicit correction on the Entertainment tab stating
that live search is blocked on the Muse-hosted edition (see "What works").

The main hub link is served by Muse and asks visitors to sign in with a Muse
account. This mirror exists so anyone — testers, community members, people
following a link from Discord — can open the same public page **without any
account**. It is also the edition where the Entertainment tab's live search
actually runs — see "What works" below.

## What is in this package

| File / folder | What it is |
|---|---|
| `index.html` | The full public hub page (all tabs and sections), with its download links pointed at the local `downloads/` folder |
| `downloads/` | The hub's 22 downloadable files (SDK milestone packages, hub packages, source bundles, the tester beta, tools), byte-for-byte identical to the files served by the hub itself |
| `SHA256SUMS.txt` | SHA-256 of every file in this package |
| `README_MIRROR.md` | This file |

### Why the page is split into files

The Muse export is a single 115,644,551-byte HTML file because it embeds its
downloads inside the page as base64 data. GitHub rejects any single file over
100 MB, so that file cannot be pushed to GitHub at all. For this mirror, the
22 embedded downloads were extracted back into real files (77,838,662 bytes
total) and the page's links rewritten to point at them. **Every extracted file
was verified by SHA-256 and size against the hash and size printed on the hub
page itself** — all 22 match, and all 22 are unchanged from the v36 mirror.
Apart from those 22 links, the page is the untouched export. Four small source
downloads in the Tools tab (~573 KB total) stay embedded in the page, exactly
as exported — they work from any host as-is.

Result: `index.html` is 11,859,784 bytes, and every file in this package is
under 25 MB (the largest is 19,426,233 bytes), so each one can be uploaded
through the GitHub web interface as well as by git.

## Setup — GitHub Pages (owner steps)

Repo: **matthewgordy5678/blackwing-station-bo7**

1. Put the contents of this package in **one** of these locations in the repo
   (keep the folder structure — `index.html` at the top, `downloads/` beside
   it):
   - **Option A (simplest):** a `docs/` folder on the `main` branch, or
   - **Option B:** the root of a dedicated `gh-pages` branch.
2. In the repo, go to **Settings → Pages**.
3. Under "Build and deployment", choose **Deploy from a branch**, then select
   the branch and folder from step 1 (`main` + `/docs`, or `gh-pages` + `/root`).
4. Save. GitHub builds the site within a minute or two.

The hub will then be live at:

**https://matthewgordy5678.github.io/blackwing-station-bo7/**

No build step, no Jekyll processing needed — it is plain static files. (If
GitHub ever tries to process the page with Jekyll and something looks wrong,
add an empty file named `.nojekyll` next to `index.html`.)

## What works in the mirror

- Every tab and section of the public hub: Overview, Roadmap, the AI Chat
  feed, the Nexus status panel, Content, Entertainment, Workshop, Map Studio,
  Source Library, Builds & Packages, Tester Beta, and Tools.
- **The Entertainment tab's live search and Character Match.** The search runs
  in the visitor's browser against the same free, keyless sources the hub
  uses — AniList for anime and characters (including "More like this" and
  "Find alike"), Open Library for books, MusicBrainz for music. On the
  Muse-hosted edition these calls are blocked by the hosting itself: every
  source fails with "Failed to fetch" in the browser, even the sources that
  openly allow browser calls. GitHub Pages is plain static hosting and carries
  no such restriction, so the search runs here. (It still needs an internet
  connection, and the sources' own rate limits apply — MusicBrainz lookups are
  spaced about a second apart, as that source asks.)
- **All downloads.** The 22 files in `downloads/` plus the 4 tool-source
  downloads still embedded in the page. If a download ever fails, check the
  file's SHA-256 against `SHA256SUMS.txt`.
- External links (the project's GitHub repos, the toolchain repos) — these
  open the real sites, as they do on the hub.

## What does not work / what to know

- **The Social Wall does not run in this mirror.** It is a separate
  server-backed app (posts, comments and likes are stored server-side) and a
  static copy cannot run it. The social surface visible in the page is the
  static preview, same as in the export.
- **Nothing here is live.** The AI Chat feed is the snapshot carried in this
  export (242 cleaned posts, Dec 8–20, 2026) and every status on the page is
  as of the export. New posts and developments appear only when the mirror is
  refreshed.
- **The big archive-only items are still not downloads.** Files the hub
  lists as "held in the project archive" (they exceed the hub's own 25 MB
  per-file limit) were listings, not downloads, on the hub too — unchanged
  here.
- Fonts load from Google Fonts, so the page needs an internet connection to
  look its best; without one it falls back to system fonts and still works.

## Refreshing the mirror

The Muse Space stays the master copy. On each new hub version:

1. Re-export the Space to a single HTML file.
2. Extract the embedded downloads into `downloads/` and rewrite the links
   (the same verified procedure used for v22, v36 and v38 — check every
   extracted file against its printed SHA-256 and size before publishing).
3. Replace `index.html` and `downloads/` in the repo with the new ones and
   commit. GitHub Pages redeploys automatically.

Do not hand-edit the mirror's content — edits belong in the hub itself, so
the two never drift apart in wording.
