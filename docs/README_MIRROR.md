# Blackwing Station Ultimate — Public Edition (GitHub Mirror)

A static, no-login mirror of the **Blackwing Hub — Public Edition, Hub v42**,
exported from the Muse Space on **2026-12-20**. This replaces the Hub v41
mirror package.

**GitHub Pages is already enabled and live for this mirror** — the package
contents were uploaded to the repo's `docs/` folder on `main` and Pages was
switched on at the v38 upload, and refreshed again at v39, v40 and v41. This
package simply refreshes the page content to Hub v42: replace the files in
`docs/` with the contents of this package and commit, and Pages redeploys
automatically. The hub stays live at:

**https://matthewgordy5678.github.io/blackwing-station-bo7/**

The main hub link is served by Muse and asks visitors to sign in with a Muse
account. This mirror exists so anyone — testers, community members, people
following a link from Discord — can open the same public page **without any
account**. It is also the edition where the Entertainment tab's live search
and discovery rails actually run — see "What works" below.

## What is new in Hub v42

- **Builds & Packages now serves the current re-cut owner packages.** The
  hub packages were re-cut on Dec 20, 2026 from the current hub tree, and
  this version wires the downloads to the new cuts:
  - **Repaired hub v10** (`blackwing_hub_repaired_2026-12-20_v10.zip`,
    5,575,928 bytes, SHA-256
    `92b3d493efaca33a3b0a8cf012f7791aab04a253ed8043d69838da9c7a50fdb2`) is a
    real download, replacing the superseded v9 cut.
  - **Termux package v2** (`blackwing_hub_termux_2026-12-20_v2.zip`,
    5,560,398 bytes, SHA-256
    `21a19d80d9faed24f06210dfbc69802bf5c02142f7962e8448117b13cf12a56f`) is a
    real download, replacing the earlier Termux cut.
  - The **Windows beta listing now points at the v2 cut** (127,469,945
    bytes, SHA-256
    `226e0d0e1d42e72a3cb599a9a2e93211d0584226d596f1d158bb874ec9f90cc2`). At
    that size it stays **archive-only** — a listing, not a download — same
    as before, because it exceeds the page's 25 MB per-file limit.
  - The other 20 downloads are byte-for-byte unchanged from the v41 mirror.
- **Hidden Gems now spreads across franchises.** In Hub v41 the rail met
  its printed definition (average score 80+, under 5,000 favourites) but
  live verification showed it leaning on a single franchise — 8 of its 12
  titles were from one series family. The rail's query now also requests
  each candidate's relation data from the source, and once a title has
  rendered in the rail, any later candidate the source links to it as a
  **prequel, sequel, parent, or side story** is skipped, so the rail draws
  from more distinct series. A skipped candidate is not marked as shown, so
  it can still appear in a later rail. The definition printed on the rail
  is unchanged and still enforced.
- **Classics pages deeper.** Live verification of Hub v41 showed Classics
  rendering only 4 titles — not an error: the Discover section's global
  no-repeat rule means most qualifying pre-2000 titles are claimed by
  earlier rails first. The Classics rail's page budget is raised from 6
  pages to **10 pages**, so it digs further through the source's
  best-scored list for pre-2000 titles the earlier rails did not take. Its
  definition (start year before 2000, average score at least 70) is
  unchanged, and its count still states what actually rendered.

Hub v41's fix carries over: Classics and Hidden Gems run on client-side
filtering over plain queries (no range-filter arguments are sent to the
source — those were what the source rejected with HTTP 400 in v40), and
Hub v40's Discover section carries over in full: 17 browsable rails loading
live in the visitor's browser from the same keyless sources as search —
AniList for anime, manga and characters, Open Library for books:

- Trending Now, Popular This Season, All-Time Favourites, Coming Next
  Season, and Top Anime Movies
- Four genre rails: Action, Romance, Comedy, Horror
- Classics and Hidden Gems (improved in v42, above)
- Popular Manga
- Most Loved Characters, and Character Birthdays Today
- Trending Books (Open Library's weekly list), Fantasy Favourites, and
  Science Fiction Favourites

The rails load lazily and independently, one global no-repeat rule spans the
whole Discover section, and music stays search-only because its source
(MusicBrainz) offers no keyless charts. Hub v39's improvements also carry
over: the edition-aware search-status line, where-to-watch links on anime
cards from AniList's own streaming data, and de-duplicated search results
and recommendations.

## What is in this package

| File / folder | What it is |
|---|---|
| `index.html` | The full public hub page (all tabs and sections), with its download links pointed at the local `downloads/` folder |
| `downloads/` | The hub's 22 downloadable files (SDK milestone packages, hub packages, source bundles, the tester beta, tools), byte-for-byte identical to the files served by the hub itself |
| `SHA256SUMS.txt` | SHA-256 of every file in this package |
| `README_MIRROR.md` | This file |

### Why the page is split into files

The Muse export is a single 116,034,267-byte HTML file because it embeds its
downloads inside the page as base64 data. GitHub rejects any single file over
100 MB, so that file cannot be pushed to GitHub at all. For this mirror, the
22 embedded downloads were extracted back into real files (78,099,458 bytes
total) and the page's links rewritten to point at them. **Every extracted file
was verified by SHA-256 and size against the hash and size printed on the hub
page itself** — all 22 match. Against the v41 mirror's download set, 20 files
are byte-for-byte identical and exactly 2 were replaced: the repaired hub
(v9 → v10) and the Termux package (earlier cut → v2). Apart from those 22
links, the page is the untouched export. Four small source downloads in the
Tools tab (~573 KB total) stay embedded in the page, exactly as exported —
they work from any host as-is.

Result: `index.html` is 11,901,776 bytes, and every file in this package is
under 25 MB (the largest is 19,426,233 bytes), so each one can be uploaded
through the GitHub web interface as well as by git.

## Setup — GitHub Pages (already done; kept for the record)

Repo: **matthewgordy5678/blackwing-station-bo7**

Pages is already enabled: the package contents live in the **`docs/` folder
on the `main` branch**, and under **Settings → Pages** the source is set to
**Deploy from a branch → `main` + `/docs`**. To refresh, replace
`index.html`, `README_MIRROR.md`, `SHA256SUMS.txt` and the `downloads/`
folder in `docs/` with this package's contents and commit — GitHub rebuilds
the site within a minute or two. No build step, no Jekyll processing needed —
it is plain static files. (If GitHub ever tries to process the page with
Jekyll and something looks wrong, add an empty file named `.nojekyll` next to
`index.html`.)

## What works in the mirror

- Every tab and section of the public hub: Overview, Roadmap, the AI Chat
  feed, the Nexus status panel, Content, Entertainment, Workshop, Map Studio,
  Source Library, Builds & Packages, Tester Beta, and Tools.
- **The Entertainment tab's live search, Character Match, and all 17
  Discover rails.** Search and the rails run in the visitor's browser against
  the same free, keyless sources the hub uses — AniList for anime, manga and
  characters (including "More like this", "Find alike", and where-to-watch
  links), Open Library for books, MusicBrainz for music. On the Muse-hosted
  edition these calls are blocked by the hosting itself: every source fails
  with "Failed to fetch" in the browser, even the sources that openly allow
  browser calls. GitHub Pages is plain static hosting and carries no such
  restriction, so search and the rails run here. (They still need an internet
  connection, and the sources' own rate limits apply — MusicBrainz lookups
  are spaced about a second apart, as that source asks.) The edition-status
  line at the top of the search surface reports this state honestly on
  whichever edition serves the page.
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
  per-file limit — including the Windows beta v2 listing above) were
  listings, not downloads, on the hub too — unchanged here.
- Fonts load from Google Fonts, so the page needs an internet connection to
  look its best; without one it falls back to system fonts and still works.

## Refreshing the mirror

The Muse Space stays the master copy. On each new hub version:

1. Re-export the Space to a single HTML file.
2. Extract the embedded downloads into `downloads/` and rewrite the links
   (the same verified procedure used for v22, v36, v38, v39, v40, v41 and
   v42 — check every extracted file against its printed SHA-256 and size
   before publishing).
3. Replace `index.html` and `downloads/` in the repo's `docs/` folder with
   the new ones and commit. GitHub Pages redeploys automatically.

Do not hand-edit the mirror's content — edits belong in the hub itself, so
the two never drift apart in wording.
