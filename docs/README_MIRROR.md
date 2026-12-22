# Blackwing Station Ultimate — Public Edition (GitHub Mirror)

A static, no-login mirror of the **Blackwing Hub — Public Edition, Hub v79**,
exported from the Muse Space on **2026-12-22**. This replaces the Hub v78
mirror package.

**GitHub Pages is already enabled and live for this mirror** — the package
contents were uploaded to the repo's `docs/` folder on `main` and Pages was
switched on at the v38 upload, and refreshed again at v39, v40, v41, v42,
v45, v46, v47, v48, v49, v50, v51, v52, v53 and v78. This package
simply refreshes the page content to Hub v79: replace the files in `docs/` with the
contents of this package and commit, and Pages redeploys automatically. The
hub stays live at:

**https://matthewgordy5678.github.io/blackwing-station-bo7/**

The main hub link is served by Muse and asks visitors to sign in with a Muse
account. This mirror exists so anyone — testers, community members, people
following a link from Discord — can open the same public page **without any
account**. It is also the edition where the Entertainment tab's live search,
discovery rails and For You recommendations actually run — see "What works"
below.

## What is new in this package

### Hub v79 — Sidebar layout fix

Hub v79 fixes one layout problem from the v78 redesign and changes nothing
else:

- On wide screens the icon rail no longer floats over the page. It now sits
  **inside the page layout in its own column** (a two-column grid: rail on
  the left, content on the right), so content can never slide underneath it
  at any window size.
- The rail appears only on truly wide screens (1280px and up). Medium and
  phone widths keep the full width for content, using the tab row and the
  glass bottom bar instead.
- Rail labels get a roomier icon-and-label row so nothing is clipped, and
  sections keep clear space below the sticky header when scrolled into
  view.

Every feature, tab, download and behaviour from Hub v78 is unchanged.

### Hub v78 — The whole hub, redesigned: a 2026 social-app look

Hub v78 is a full visual redesign of the whole page to a modern 2026
social-media-app look — **visual layer only**: every feature, tab, download,
data flow and behaviour works exactly as it did in Hub v77.

- **The shell:** the top band is now a sticky glass header; on wide screens
  the tab bar becomes a fixed left icon rail, and on phones the bottom bar
  is glass with the tab row as scrollable chips.
- **The feed look:** content reads as a feed of big rounded cards with soft
  layered shadows, a dark-first colour scheme, and one red-to-orange accent
  gradient reserved for active tabs, primary buttons, and small highlights.
- **Entertainment touches:** rails are now snap-scroll rows with larger
  poster corners and a gentle lift; character portraits in the rails, the
  birthdays strip, and the "Characters like this one" strip wear story-style
  circular rings. Anime cards gain heart and bookmark buttons that save into
  the existing browser-local For You lists — the same lists, the same caps,
  no new storage. Loading skeletons shimmer in the Discover rails, the Live
  Search results, the TV schedule strip, and the birthdays strip while real
  content loads.
- **Motion:** tab switches and cards animate briefly, and all motion is
  reduced for visitors who ask their system for that.

Nothing underneath changed: the search checklist S1–S7, the 17 Discover
rails, the For You taste profile, and every download are exactly as they
were.

### Hub v77 — Entertainment: a "Characters like this one" strip

Hub v77 adds one thing, all of it inside the Entertainment tab, built on the
existing Character Match data — no second similarity engine, and the scored
Character Match itself is untouched:

- Opening a character through the existing **"Find alike"** action now
  renders a **"Characters like this one"** strip at the top of the character
  panel, above the scored "Characters alike to …" results, capped at 12
  cards in two labelled tiers.
- **Tier one, "From the same show"**: the opened character's main
  appearance, that show's cast loaded with the same cast lookup, the opened
  character left out, up to 6 cards — portrait, name, the show's title, and
  a line reading "Also in *show title*".
- **Tier two, "From shows like this one"**: the source show's
  recommendations loaded with the same recommendation lookup, up to 4
  recommended shows, each one's main cast loaded the same way, filling the
  strip to its 12-card cap — each card reading "Lead in *show title* — a
  show recommended for fans of *source show title*". When the
  recommendation lookup returns nothing, the tier falls back to shows
  sharing the source show's highest-ranked non-spoiler tags, and the card
  names the shared tags instead. Spoiler-flagged tags never appear in a
  card's wording.
- Every card names its actual basis — no unexplained picks, no random
  popular characters, and no personality or trait claims anywhere in the
  new wording. The opened character never appears in the strip, a tier-one
  character never repeats in tier two, and the scored matches below never
  repeat the strip. If the strip's own lookups fail, the error stays inside
  the strip area with a retry that re-runs just the strip.

### Hub v76 — The big Entertainment upgrade

Hub v76 is the largest Entertainment tab upgrade since the search push. Five
additions, every control real and wired to the same free, keyless sources the
tab already uses:

- **TV & Shows** — a new section powered by TVMaze: show search with poster,
  network, status, rating, genres and summary; a "Today's schedule" strip
  showing the US schedule for the visitor's current date; and click-through
  detail views with season and episode counts where the source provides
  them. It is honestly labelled TV & Shows — television only; there is no
  movie database behind it and none is claimed.
- **Anime airing calendar** — this week's airing schedule from AniList,
  grouped by the visitor's own local day, each day loading independently so
  one day's failure does not block the rest, with a per-day Retry.
- **Detail panels** — anime and manga search cards now expand on click to a
  full detail view: complete description, score, favourites, format,
  episode/chapter counts, season and year, genres, and top characters, with
  at most one extra lookup per click.
- **Pick for me** — a button (with Re-roll) that draws a pick from the
  visitor's own browser-local For You recommendations pool, falling back to
  Discover rails data already on the page, and showing an honest empty state
  when nothing is loaded yet.
- **Character birthdays strip** — today's anime character birthdays from
  AniList, following the visitor's local date and the Discover section's
  no-repeat rule.

Everything already on the tab is unchanged: the Live Search in all modes
with the S1–S7 completeness set (Everything mode, Manga as its own mode,
the Anime controls, Load more, main-entry ranking, recent searches, and the
automatic rate-limit retry), the 17 Discover rails, Character Match, and
For You. The new live features use the same request paths as the search, so
on the Muse-hosted edition they show the same honest blocked wording as the
search does there, while on this mirror and the local hub they run fully.

### Hub v60–v75 — Status fold-ins and labelling sweeps (since the v59 mirror)

The versions between the v59 mirror and Hub v76 were content and accuracy
updates rather than new features, and they are all included here:

- **Tools update v2** (Hub v73): the Tools tab now records the Dec 22, 2026
  tools release — published on the project's GitHub as the latest release,
  with 175 of 195 tool files importing cleanly and 13 files still blocked
  on modules that exist only on the project PC, stated plainly on the page.
  A complete release superseding it follows when those modules land.
- **Work Tracker progress summary** (Hub v64): a cleaned summary of the
  project's shared work sheet inside the Roadmap tab — 106 items, about
  704 hours, with the December BO7 state. The sheet itself is not linked.
- **Nexus Gate 1 status** (Hub v65, v71): the Nexus panel records that the
  bridge was verified healthy by the Owner and that two access grants were
  issued for the hub and for Muse, expiring Dec 28, 2026 — while keeping
  the status honest: Muse is **not connected** until the bridge patch and
  a live two-way test land.
- **Map status labelling** (Hub v60–v62, v68–v75): Kino v1041 is labelled a
  known crasher / not ready everywhere it appears, with the pack_25 rebuild
  finished byte-identical; Nacht's loads-with-placement-defect state, the
  Giant split build's compiled-not-installed state, and the Mustafar
  candidate state are stated the same way on every surface, and a
  publish-status line on the page says plainly which version the public
  link currently serves versus which version is built.

**The download set is byte-for-byte identical to the v76 mirror's (and the
v59 mirror's before it)**: all 23 files, 0 added, 0 removed, 0 changed —
including the BO3 → BO7 Porter Beta that joined the set in Hub v58.

## What was new in Hub v59

### Hub v59 — Search completeness, audited on the page: 7 of 7

Hub v59 adds one thing to the Entertainment tab and changes nothing else:
an on-page **"Search completeness" audit list** beside the Live Search,
headed **Complete · 7 of 7 shipped**, naming each of the seven items of the
Owner's search-completeness push so anyone can check them against the
search itself:

- **S1 — Everything search:** one search across anime, manga, characters,
  books and music, with results grouped by kind.
- **S2 — Manga as its own search type,** alongside Anime, Characters,
  Books and Music in the selector.
- **S3 — Search result controls:** sort, format filter and a hide-adult
  toggle on the Anime search.
- **S4 — Load more pagination** on search results.
- **S5 — Main-entry ranking,** so main series and movies surface above
  specials and side entries.
- **S6 — Recent searches,** kept only in the visitor's browser as tappable
  chips with a clear control.
- **S7 — Rate-limit resilience** — one brief automatic retry before an
  honest error is shown.

With the list published, the search checklist stands complete on the page,
as it has in the code since Hub v55. **No search behaviour, data source, or
control changes in that version.**

## What was new in Hub v58

### Hub v58 — The BO3 → BO7 Porter Beta joins the Tools tab

Hub v58 adds one download and one explainer to the Tools tab:

- **The BO3 → BO7 Porter Beta** (`blackwing_bo3_to_bo7_porter_beta_20261221.zip`,
  813,950 bytes, 55 files) is a headed download entry of its own on the
  Tools tab, labelled **CONTROLLED BETA — invited testers**, matching the
  bundle's own README. It is the full port chain in one package: map import
  and the Map Maker, the BO3 room and whole-map builders, the own-map data
  codecs, the v1041 packer, and the Custom FF Maker set, plus the plan,
  script, and resource checks. It is Python source with double-click windows
  for the graphical tools — no compiled executable — and it requires
  Python 3.12 and the existing supported launcher and loader installs.
- **A short "Porting BO3 to BO7" explainer** sits with the entry: the five
  steps in order — import a BO3 map and split it into rooms, models, and
  materials; rebuild it with the own-map data codecs; pack it into zones
  with the packer; build the package with the FF Maker; load it through the
  supported loader route and test in game.
- **The known issues are stated plainly on the entry**: packs built by the
  current packer from the newest Kino build crash the game on load and the
  cause is not yet found (the older own-map pipeline's packs load fine);
  texture substitution is opt-in, with one known wrong substitute excluded;
  transparent materials flatten to opaque; a map's zone list caps how much
  loads in one session; and nothing in the bundle is live-verified except
  the old own-map Kino build.
- **The hosted copy omits one file from the original bundle** — the project
  owner's approval-gate module, which is never distributed. Every other
  file is byte-identical to the original bundle, and the checksums inside
  the zip were regenerated for the hosted file set.

## What was new in Hub v57

### Hub v57 — Project status fold-in: Kino crash isolated, Nacht loads, Cursed rows

Hub v57 folds the team's Dec 21 status report into the hub's map entries.
No feature changes — this is the project's status, stated as reported:

- **Kino v1041 is a known crasher on load.** The rebuild (53 packs,
  hash-verified; 13,564 models, 62,788 placements) crashes the game on
  load, and the team isolated it: a single v1041 pack on its own, with the
  placement script off and nothing else loaded, still crashes — and
  rebuilding that pack with two suspected data features stripped produced
  a byte-identical file, so those leads are closed. The cause is unknown;
  the next diagnostic step is a dump-based comparison. The **older
  own-map Kino build on the same machine works**, and Kino's status stays
  NOT READY.
- **The upgraded own-map Nacht set loads.** With the new texture zone and
  the floor-collision set in place, all **14 zones are served and
  accepted**, and the map loads. The open defect is **placement
  alignment**: placements overlap the host map, so players glide and
  host-map geometry shows through, and zombie movement is erratic for the
  same suspected reason. The placement origin/anchor is the suspect and
  is being read next. Nacht's status stays NOT READY.
- **The project's map rows now also appear under the Cursed categories**
  in the match menu (Zombies → Select Match → Cursed) — **Cursed** and
  **Cursed Survival** alongside the classic category. Not yet
  launch-tested.
- **Next map step:** the **Giant own-map test**, after the Nacht
  placement fix and the Kino crash-cause hunt. Mustafar's candidate pick
  is still the Owner's.

## What is in this package

| File / folder | What it is |
|---|---|
| `index.html` | The full public hub page (all tabs and sections), with its download links pointed at the local `downloads/` folder |
| `downloads/` | The hub's 23 downloadable files (SDK milestone packages, hub packages, source bundles, the tester betas, tools), byte-for-byte identical to the files served by the hub itself |
| `SHA256SUMS.txt` | SHA-256 of every file in this package |
| `README_MIRROR.md` | This file |

### Why the page is split into files

The Muse export is a single 117,406,654-byte HTML file because it embeds its
downloads inside the page as base64 data. GitHub rejects any single file over
100 MB, so that file cannot be pushed to GitHub at all. For this mirror, the
23 embedded downloads were extracted back into real files (78,913,408 bytes
total) and the page's links rewritten to point at them. **Every extracted file
was verified by SHA-256 and size against the hash and size printed on the hub
page itself** — all 23 match. Against the v76 mirror's download set there are
no changes at all — all 23 files are byte-for-byte identical (0 added,
0 removed, 0 changed), including the BO3 → BO7 Porter Beta (813,950 bytes)
that joined the set in Hub v58. Apart from those
23 links, the page is the untouched export. Four small source downloads in
the Tools tab stay embedded in the page, exactly as exported — they work
from any host as-is.

Result: `index.html` is 12,188,913 bytes, and every file in this package is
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
  the project's GitHub issue tracker) — all wearing the Hub v78 redesign.
- **The Entertainment tab's live features — the Live Search in all modes
  (Everything, Anime with the sort, format and hide-adult controls, the
  franchise spread, main-entry ranking, Load more, recent searches and the
  automatic rate-limit retry; Manga; Characters; Books; Music), the
  Hub v76 TV & Shows section and Today's schedule strip, the anime airing
  calendar, the detail panels, Pick for me, the character birthdays strip,
  the Hub v77 "Characters like this one" strip, Character Match, For You
  recommendations, and all 17 Discover rails.**
  These run in the visitor's browser against the same free, keyless
  sources the hub uses — AniList for anime, manga and characters
  (including "More like this", "Find alike", and where-to-watch links),
  TVMaze for TV & Shows and the schedule strip, Open Library
  for books, MusicBrainz for music. On the Muse-hosted edition these calls
  are blocked by the hosting itself: every source fails with "Failed to
  fetch" in the browser, even the sources that openly allow browser calls.
  GitHub Pages is plain static hosting and carries no such restriction, so
  the live features run here. (They still need an internet connection,
  and the sources' own rate limits apply — the page retries once
  automatically when a source answers with a rate-limit response, and
  MusicBrainz lookups are spaced about a second apart, as that source
  asks.) The edition-status line at the top of the search surface reports
  this state honestly on whichever edition serves the page, and since Hub
  v47 the Entertainment error states on the hosted edition point visitors
  here. For You's taste profile and the recent-searches list never leave
  the visitor's browser, on either edition.
- **All downloads.** The 23 files in `downloads/` — including the BO3 → BO7 Porter Beta, new in Hub v58 — plus the 4 tool-source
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
  export and every status on the page is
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
   v45, v46, v47, v48, v49, v50, v51, v52, v53, v54, v55, v56, v57, v58, v59, v76 and v78 — check every extracted
   file against its printed SHA-256 and size before publishing).
3. Replace `index.html` and `downloads/` in the repo's `docs/` folder with
   the new ones and commit. GitHub Pages redeploys automatically.

Do not hand-edit the mirror's content — edits belong in the hub itself, so
the two never drift apart in wording.
