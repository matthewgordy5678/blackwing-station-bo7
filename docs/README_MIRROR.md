# Blackwing Station Ultimate — Public Edition (GitHub Mirror)

A static, no-login mirror of the **Blackwing Hub — Public Edition, Hub v46**,
exported from the Muse Space on **2026-12-20**. This replaces the Hub v45
mirror package.

**GitHub Pages is already enabled and live for this mirror** — the package
contents were uploaded to the repo's `docs/` folder on `main` and Pages was
switched on at the v38 upload, and refreshed again at v39, v40, v41, v42
and v45. This package simply refreshes the page content to Hub v46: replace
the files in `docs/` with the contents of this package and commit, and
Pages redeploys automatically. The hub stays live at:

**https://matthewgordy5678.github.io/blackwing-station-bo7/**

The main hub link is served by Muse and asks visitors to sign in with a Muse
account. This mirror exists so anyone — testers, community members, people
following a link from Discord — can open the same public page **without any
account**. It is also the edition where the Entertainment tab's live search,
discovery rails and For You recommendations actually run — see "What works"
below.

## What is new in Hub v46

- **For You — based on your taste.** The Entertainment tab gains a
  recommendation section built from the visitor's own taste. A visitor
  builds a small taste profile — shows they love (**Favourites**) and shows
  they have already seen (**Watched**) — using the section's own search,
  with small "+ Favourite" and "+ Watched" buttons on each result. The
  profile is stored **only in the visitor's own browser** (local storage on
  their device): nothing is uploaded, shared, or visible to anyone else,
  and a "Clear everything" button wipes it in one tap. Recommendations are
  aggregated from the source's own recommendation data across **all** of
  the visitor's Favourites — a candidate ranks by how many Favourites point
  to it — and anything in Favourites, anything in Watched, and anything
  already on screen is excluded. Each of the top 12 renders as a standard
  anime card (cover, format, season/year, favourites count, the source's
  adult-flag label, and the where-to-watch row from the source's own
  links) plus a Why line in the form **"Because you like: X, Y"**, naming
  the Favourite or Favourites that led to it. Caps are honest (at most 10
  Favourites and 30 Watched, stated in place), and if the browser will not
  store anything (private mode, storage disabled) the section still works
  for the session and says the picks will not be remembered on that
  device. The Owner's full version — seeded from the private library,
  ratings and history across all media kinds — stays in the Owner's local
  hub only; this public version holds no one's data but the visitor's own,
  on their own device.
- **Anime search results now spread across franchises.** Searching a
  character or series name in the Anime search used to return mostly that
  franchise's own entries — specials and films of the same series. Results
  now spread: using the source's own relation links (prequel, sequel,
  parent, and side story), **at most 2 entries per franchise** are shown,
  backfilled from deeper result pages (up to 3 pages), and the count
  states what actually rendered — nothing is invented.
- **A "go deeper" strip under the Anime results.** Two real routes built
  from the actual search: **"Characters named '…'"**, which runs the
  character search with the same words, and a shows-like route built from
  the top result, which opens that result's "More like this"
  recommendations.

Everything from v45 and earlier carries over unchanged: the completed
Community tab (FAQ, Compatibility, Installation, Known Issues, Community
Credits, and Bug Reports & Tester Applications with its working link to
the project's GitHub issue tracker), Hub v44's transitive family-set
franchise spread in the Hidden Gems rail, Builds & Packages serving the
current re-cut owner packages (repaired hub v10 and Termux v2 as real
downloads, the Windows beta v2 cut as an archive-only listing), Classics
and Hidden Gems running on client-side filtering over plain queries (Hub
v41's fix for the source's HTTP 400 rejections), the Discover section's 17
browsable rails loading live in the visitor's browser from the same
keyless sources as search — AniList for anime, manga and characters, Open
Library for books:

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
v45 mirror's** — all 22 files, including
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

The Muse export is a single 116,077,369-byte HTML file because it embeds its
downloads inside the page as base64 data. GitHub rejects any single file over
100 MB, so that file cannot be pushed to GitHub at all. For this mirror, the
22 embedded downloads were extracted back into real files (78,099,458 bytes
total) and the page's links rewritten to point at them. **Every extracted file
was verified by SHA-256 and size against the hash and size printed on the hub
page itself** — all 22 match, and the set is identical to the v45 mirror's
download set (0 added, 0 removed, 0 changed). Apart from those 22 links, the
page is the untouched export. Four small source downloads in the Tools tab
(572,879 bytes total) stay embedded in the page, exactly as exported — they
work from any host as-is.

Result: `index.html` is 11,944,878 bytes, and every file in this package is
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
- **The Entertainment tab's live search, Character Match, For You
  recommendations, and all 17 Discover rails.** Search, For You and the
  rails run in the visitor's browser against the same free, keyless sources
  the hub uses — AniList for anime, manga and characters (including "More
  like this", "Find alike", and where-to-watch links), Open Library for
  books, MusicBrainz for music. On the Muse-hosted edition these calls are
  blocked by the hosting itself: every source fails with "Failed to fetch"
  in the browser, even the sources that openly allow browser calls. GitHub
  Pages is plain static hosting and carries no such restriction, so search
  and the rails run here. (They still need an internet connection, and the
  sources' own rate limits apply — MusicBrainz lookups are spaced about a
  second apart, as that source asks.) The edition-status line at the top of
  the search surface reports this state honestly on whichever edition serves
  the page. For You's taste profile never leaves the visitor's browser, on
  either edition.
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
   (the same verified procedure used for v22, v36, v38, v39, v40, v41, v42
   and v45 — check every extracted file against its printed SHA-256 and size
   before publishing).
3. Replace `index.html` and `downloads/` in the repo's `docs/` folder with
   the new ones and commit. GitHub Pages redeploys automatically.

Do not hand-edit the mirror's content — edits belong in the hub itself, so
the two never drift apart in wording.
