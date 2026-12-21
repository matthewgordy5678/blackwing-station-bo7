# Blackwing Station Ultimate — Public Edition (GitHub Mirror)

A static, no-login mirror of the **Blackwing Hub — Public Edition, Hub v53**,
exported from the Muse Space on **2026-12-20**. This replaces the Hub v52
mirror package.

**GitHub Pages is already enabled and live for this mirror** — the package
contents were uploaded to the repo's `docs/` folder on `main` and Pages was
switched on at the v38 upload, and refreshed again at v39, v40, v41, v42,
v45, v46, v47, v48, v49, v50, v51 and v52. This package simply refreshes the
page content to Hub v53: replace the files in `docs/` with the contents of this
package and commit, and Pages redeploys automatically. The hub stays live at:

**https://matthewgordy5678.github.io/blackwing-station-bo7/**

The main hub link is served by Muse and asks visitors to sign in with a Muse
account. This mirror exists so anyone — testers, community members, people
following a link from Discord — can open the same public page **without any
account**. It is also the edition where the Entertainment tab's live search,
discovery rails and For You recommendations actually run — see "What works"
below.

## What is new in this package

### Hub v53 — Repair: the dedicated Anime search returns results again

Hub v53 is a repair, not a new feature. Since the search controls arrived
in Hub v49, the dedicated Anime search sent its sort, format, and adult
settings to AniList as query variables — with the unset format and adult
filters passed as explicit nulls — and AniList answers that query shape
with an empty page, even for titles with many matches. Every other lookup
on the tab (the rails, Everything mode, More like this) kept working,
because those write their values into the query itself.

- The dedicated Anime search now builds its query in the same shape as the
  tab's working lookups: the sort order is written into the query as a
  literal, the format filter is written in only when one is selected, and
  the adult exclusion is written in only while Hide adult is on. An unset
  filter is left out of the query entirely rather than sent as a null
  variable.
- Nothing else about the search changes: the controls themselves, the
  franchise spread, the main-entry ranking, and Load more all behave
  exactly as they did — they were never the problem; the query shape was.

Everything else on the page is unchanged from Hub v52, and **the download
set is byte-for-byte identical to the v52 mirror's** — all 22 files,
including `blackwing_hub_repaired_2026-12-20_v10.zip` and
`blackwing_hub_termux_2026-12-20_v2.zip`.

## What was new in Hub v52, v51 and v50

### Hub v52 — Search results now lead with the main entry

The Entertainment tab's Live Search covers one more item of the Owner's
search-completeness push: **main-entry ranking** — a tidy of the order
results render in, applied in the browser to the results the source
actually returned.

- Within one query's **Anime** results, the fetched results are re-ranked
  after fetching and after the existing franchise spread and no-repeat
  rule, before anything renders. Three tiers, with the existing order
  preserved inside each tier, so this is a tidy and not a replacement
  sort: (1) an entry whose displayed title — the English or romaji title
  the card shows — matches the query exactly, compared trimmed and without
  regard to letter case, comes first; (2) among the rest, main formats
  come before side formats — TV series and Movie entries rank above OVA,
  Special, TV Short, Music, and the other non-main formats; (3)
  everything else keeps the order it already had — the source order, or
  the order from the visitor's chosen Anime sort control. The point,
  plainly: a character-name or franchise search should lead with the main
  series or movie rather than a special or OVA side entry.
- The tidy runs everywhere Anime results render from a search: the
  dedicated Anime mode, each batch of results a Load more click appends
  (cards already on screen are never re-ordered — each new batch is
  tidied as it arrives), and the Anime group inside Everything mode.
  Because the tidy runs before the "go deeper" strip is built, that
  strip's "Shows like …" button now names the tidied top result.
- **Manga gets the same tidy**, because the manga data the source returns
  already carries the same format field the anime data does — no new data
  is invented for it. Manga formats distinguish the long-form entries
  (Manga and Novel) from the one-shot side entries, so within a Manga
  query's results — the dedicated Manga mode, its Load more pages, and
  the Manga group inside Everything — an exact title match comes first,
  then the long-form entries ahead of one-shot entries, with the existing
  order kept inside each tier.
- Nothing else about search changes in this version: the six modes with
  Anime as the default, Everything's grouped rendering with its per-kind
  errors, Manga cards without where-to-watch or "More like this", the
  Anime controls sent as real source parameters, Load more on Anime,
  Manga, and Characters only with repeats skipped by source ID and page 1
  on a new search, and the manual Retry behaviour all stay exactly as they
  were. Still to come in the search-completeness push, and not claimed
  shipped here: recent searches and rate-limit resilience.

### Hub v51 — Nacht der Untoten status, from a reviewed handoff

The hub's Nacht entries now carry the figures from a handoff package that
was reviewed against its actual files:

- a complete visual build of **13 zones holding 63 models** (about 1.8 GB
  of zone data), each zone with a build report and file hashes, all
  internally consistent;
- **all 13 zones served and loaded** in the hosted test on the Ashes of the
  Damned host;
- the gaps named just as plainly: the build is **visual only** — the
  collision payload was not in the handoff, and the reference collision
  data's names match none of this build's models;
- **zero registered own maps** — Nacht is not yet a selectable map of its
  own, and its status is unchanged at **NOT READY**.

### Hub v50 — Manga search mode and Load more

- **Manga gets its own search mode.** Manga joined the Entertainment
  search's source selector, between Anime and Characters. A Manga search
  runs the source's dedicated manga lookup for the query — the same manga
  fetch the Discover section's manga rail and the Everything mode already
  use — so manga results no longer have to be reached through another mode.
- **Load more pagination on the Anime, Manga, and Characters modes.** Each
  of these modes shows a **Load more** button while the source's own page
  information reports a further page for the current query. Clicking it
  fetches the next page and appends the new cards below the ones already
  on screen — results already shown are never re-rendered or re-ordered:
  - in **Anime**, appended pages respect the existing franchise spread (the
    spread state carries into appended pages, so one franchise still
    cannot flood in through page 2);
  - in **Manga** and **Characters**, repeats are skipped by source ID.
  When the last page is reached the button disappears and the count line
  notes "(end of results)" — an honest end-of-results note, never an
  endless spinner. If a page fetch fails, everything on screen stays
  untouched and the same page can be retried. A new search resets every
  mode to page 1. Books and Music keep their single-page results.

Everything from v49 and earlier carries over unchanged: the Anime search's
real controls (a Sort select — Source order, Top scored, Most favourited,
Newest first; a Format filter — All formats, TV, Movie, OVA, Special; and a
Hide adult toggle remembered only in the visitor's own browser, with the
result count line naming the active choices), the Entertainment search's
"Everything" mode (one query across Anime, Manga, Characters, Books, and
Music, grouped by kind with real per-kind totals and per-kind failure
isolation), the Entertainment error states on the Muse-hosted edition
pointing visitors to this mirror edition (one shared `mirrorHint` line,
gated on the edition probe so it never appears here), the For You — based
on your taste section (a taste profile of Favourites and Watched stored
only in the visitor's own browser, recommendations aggregated from the
source's own recommendation data across all Favourites, each card carrying
a "Because you like: X, Y" line, watched titles excluded), Anime search
results spreading across franchises (at most 2 entries per franchise,
backfilled from up to 3 pages, honest counts) with the "go deeper" strip
under the results, the completed Community tab (FAQ, Compatibility,
Installation, Known Issues, Community Credits, and Bug Reports & Tester
Applications with its working link to the project's GitHub issue tracker),
Hub v44's transitive family-set franchise spread in the Hidden Gems rail,
Builds & Packages serving the current re-cut owner packages (repaired hub
v10 and Termux v2 as real downloads, the Windows beta v2 cut as an
archive-only listing), Classics and Hidden Gems running on client-side
filtering over plain queries (Hub v41's fix for the source's HTTP 400
rejections), the Discover section's 17 browsable rails loading live in the
visitor's browser from the same keyless sources as search — AniList for
anime, manga and characters, Open Library for books:

- Trending Now, Popular This Season, All-Time Favourites, Coming Next
  Season, and Top Anime Movies
- Four genre rails: Action, Romance, Comedy, Horror
- Classics (10-page budget since v42) and Hidden Gems (franchise spread,
  transitive since v44)
- Popular Manga
- Most Loved Characters, and Character Birthdays Today
- Trending Books (Open Library's weekly list), Fantasy Favourites, and
  Science Fiction Favourites

The rails load lazily and independently, one global no-repeat rule spans
the whole Discover section, and music stays search-only because its source
(MusicBrainz) offers no keyless charts. Hub v39's improvements also carry
over: the edition-aware search-status line, where-to-watch links on anime
cards from AniList's own streaming data, and de-duplicated search results
and recommendations. **The download set is byte-for-byte identical to the
v52 mirror's** — all 22 files, including
`blackwing_hub_repaired_2026-12-20_v10.zip` and
`blackwing_hub_termux_2026-12-20_v2.zip`.

## What is in this package

| File / folder | What it is |
|---|---|
| `index.html` | The full public hub page (all tabs and sections), with its download links pointed at the local `downloads/` folder |
| `downloads/` | The hub's 22 downloadable files (SDK milestone packages, hub packages, source bundles, the tester beta, tools), byte-for-byte identical to the files served by the hub itself |
| `SHA256SUMS.txt` | SHA-256 of every file in this package |
| `README_MIRROR.md` | This file |

### Why the page is split into files

The Muse export is a single 116,131,969-byte HTML file because it embeds its
downloads inside the page as base64 data. GitHub rejects any single file over
100 MB, so that file cannot be pushed to GitHub at all. For this mirror, the
22 embedded downloads were extracted back into real files (78,099,458 bytes
total) and the page's links rewritten to point at them. **Every extracted file
was verified by SHA-256 and size against the hash and size printed on the hub
page itself** — all 22 match, and the set is identical to the v52 mirror's
download set (0 added, 0 removed, 0 changed). Apart from those 22 links, the
page is the untouched export. Four small source downloads in the Tools tab
stay embedded in the page, exactly as exported — they work from any host
as-is.

Result: `index.html` is 11,999,478 bytes, and every file in this package is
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
  Source Library, Builds & Packages, Tester Beta, Tools, and the completed
  Community tab (FAQ, Compatibility, Installation, Known Issues, Community
  Credits, and Bug Reports & Tester Applications, with its working link to
  the project's GitHub issue tracker).
- **The Entertainment tab's live search in all modes — Everything, Anime
  (with the sort, format and hide-adult controls, the franchise spread,
  main-entry ranking and Load more), Manga (with main-entry ranking and
  Load more), Characters (with Load more), Books and Music — Character
  Match, For You recommendations, and all 17 Discover rails.** Search, For
  You and the rails run in the visitor's browser against the same free,
  keyless sources the hub uses — AniList for anime, manga and characters
  (including "More like this", "Find alike", and where-to-watch links),
  Open Library for books, MusicBrainz for music. On the Muse-hosted edition
  these calls are blocked by the hosting itself: every source fails with
  "Failed to fetch" in the browser, even the sources that openly allow
  browser calls. GitHub Pages is plain static hosting and carries no such
  restriction, so search and the rails run here. (They still need an
  internet connection, and the sources' own rate limits apply — MusicBrainz
  lookups are spaced about a second apart, as that source asks.) The
  edition-status line at the top of the search surface reports this state
  honestly on whichever edition serves the page, and since Hub v47 the
  Entertainment error states on the hosted edition point visitors here. For
  You's taste profile never leaves the visitor's browser, on either edition.
- **All downloads.** The 22 files in `downloads/` plus the 4 tool-source
  downloads still embedded in the page. If a download ever fails, check the
  file's SHA-256 against `SHA256SUMS.txt`.
- External links (the project's GitHub repos, the toolchain repos, and the
  issue tracker) — these open the real sites, as they do on the hub.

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
  per-file limit — including the Windows beta v2 listing) were listings, not
  downloads, on the hub too — unchanged here.
- Fonts load from Google Fonts, so the page needs an internet connection to
  look its best; without one it falls back to system fonts and still works.

## Refreshing the mirror

The Muse Space stays the master copy. On each new hub version:

1. Re-export the Space to a single HTML file.
2. Extract the embedded downloads into `downloads/` and rewrite the links
   (the same verified procedure used for v22, v36, v38, v39, v40, v41, v42,
   v45, v46, v47, v48, v49, v50, v51 and v52 — check every extracted file against
   its printed SHA-256 and size before publishing).
3. Replace `index.html` and `downloads/` in the repo's `docs/` folder with
   the new ones and commit. GitHub Pages redeploys automatically.

Do not hand-edit the mirror's content — edits belong in the hub itself, so
the two never drift apart in wording.
