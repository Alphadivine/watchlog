# Changelog

## 2026-12 — Section persistence, dub-day picker, calendar dubs, softened far countdowns
- **Expanded sections survive re-renders.** `captureViewState`/`restoreViewState` now snapshot and
  restore the exact open/closed state of every section `<details>` (Finished / Dropped / Ended /
  Recommended / New-seasons), not just `series-grp` cards. Each section got a stable `data-sec` key.
  Fixes collapsible sections snapping shut (and the scroll jumping to top) when a render fires —
  e.g. rating a card inside the Finished section, or a background Firestore/AniList refresh. Also
  respects a section you deliberately closed.
- **One-tap dub-day picker** in the "🎙️ Dub still releasing" section: a Su–Sa strip under each card
  (`dubDayPickerRow` + `setDubDay`, action `setdubday`) sets `dub_day` in one tap (tap the lit day to
  clear), pinning the show to that weekday in the calendar. Section note reworded accordingly. This
  closes the gap where a Watching show with no learned dub day sat in the section with no obvious fix.
- **Dub days in calendar export.** `addToCalendar` now prefers an anime's next predicted **dub** drop
  (`dubSchedule().next`, all-day event via new `icsDate`) over the sub airing, and the 📅 button shows
  whenever a dub is still releasing (not only when a sub is upcoming). PRODID/UID rebranded to WatchLog.
- **Softened far-future TV.** New `tvFarOff(a)` (next episode > 30 days out): such shows read
  "📅 <ep> · announced <Mon YYYY>" instead of a ticking countdown, drop out of this week's day grid
  into "Between seasons" (`weekSlotTv`), and suppress the redundant weekday tag. Applied to
  `showCardTv`, `weekCardTv`, `posterCardTv`.
- **Clamped the "Dub watched" denominator** so it never shows watched-greater-than-out (`X / max(out,seen)`).
- App version → `2026.12.23c`, sw cache → `v21`.

## 2026-12 — "New since you finished" ignores announced-but-unaired seasons
- `newSinceFinished(s)` no longer flags a Finished show as having a new season just because TMDB
  lists an announced future season (e.g. The Mighty Nein's 2027 "Season 2", Vox Machina's "Season 5"
  stub). The legacy no-snapshot branch previously returned true whenever `tmdbInfo().cd === "upcoming"`,
  which is set for any scheduled next episode — including one a year away. Now, with no finish
  snapshot, it only returns true when the latest **aired** episode (`last_episode_to_air`) is in a
  later season than the one you watched through (`s.season`). It also stops the legacy branch from
  running when a partial finish snapshot exists. Snapshot-based detection is unchanged (and, since
  `total`/`seasons` are now aired-only from the v2026.12.23a fix, fires when a season actually airs).
- App version → `2026.12.23b`, sw cache → `v20`.

## 2026-12 — Aired-only TV season counts + provider-accurate Watch links
- **TV season/episode counts no longer include unaired future seasons.** TMDB stubs announced
  seasons into a show (e.g. The Mighty Nein's 2027 "Season 2", Vox Machina's "Season 5" with one
  placeholder episode). `tmdbInfo` was setting `airedEps` / `total` = `number_of_episodes` and
  `seasons` = `number_of_seasons`, counting those stubs as aired. New `tvAiredCounts(l)` computes
  aired episodes/seasons from the next-episode boundary + per-season episode counts (no air dates
  needed): episodes in seasons before the next-to-air season, plus eps already out in the airing
  season. Results: Mighty Nein → 1 season / 8 eps (was 2 / 16); Vox Machina → 4 seasons / 48 eps
  (was 5 / 49). `last_episode_to_air` ("Latest S…E…") and the upcoming-episode countdown are
  unchanged. `total` for TV is now the aired count, which also makes the "new season available"
  detection (`newSinceFinished`) fire when a season actually airs rather than when it's merely
  announced.
- **Shows/Movies "Watch" buttons now open the real streaming service.** They linked to TMDB's own
  watch page (`themoviedb.org/.../watch`) via `provLink`, which looked like it would open the
  provider but didn't. New `providerUrl(name, title)` maps the common services (Prime Video,
  Netflix, Disney+, Hulu, Max, Apple TV, Paramount+, Peacock, Crunchyroll, HIDIVE, Tubi, YouTube)
  to a search URL on that service for the title; anything unmapped falls back to a web search.
  Applied to the card pills (`streamPillsTv`, now takes the title) and the detail/preview modal.
  (The anime board already used real AniList links and is unchanged.)
- App version → `2026.12.23a`, sw cache → `v19`.

## 2026-10 — Separate "Dub watched" counter (dubs watched vs. "On ep")
- New per-user, per-show field `dub_seen` + `dubSeen(s)` helper: how many **dubbed** episodes you've
  actually watched, kept separate from `progress` ("On ep"), which people push ahead to mark their
  overall/sub position. `dubSeen()` falls back to `progress` when `dub_seen` is unset/blank, so every
  existing show and every lockstep dub-watcher behaves exactly as before — it only decouples once you
  use the new counter.
- `autoDubCaughtUp()` and `newDubInfo()` now compare **dubs watched** (`dubSeen`) to the latest dub
  out, instead of raw `progress`. So "On ep 3" with only 2 dubs watched is now **Watching** with a
  **🆕 New dub · Ep 3 to watch** badge, not a false **Caught up**.
- UI: a **🎙️ Dub watched** stepper on the anime card (shown when a dub exists; own list only; green
  label to mark it as personal vs. the shared "Latest dub" row), `setDubSeen(id,delta)` + the
  `dubseeninc`/`dubseendec` actions (capped at the latest dub that's actually out), and a matching
  **"Dub episodes you've watched"** field in the Edit panel (blank = track your "On ep").
- App version → `2026.10.30a`, sw cache → `v18`.

## 2026-10 — Changing the episode un-marks a mistaken "Finished"/"Dropped"
- `bump()` (the ＋/− episode stepper) now clears a "done" status: if a show is **Finished** or
  **Dropped** and you change your episode count, it's moved back to **Watching** (and
  `fin_seasons`/`fin_eps` cleared), then `autoDubCaughtUp()` settles it to **Caught up** if you're
  up to the latest dub. Any change (up or down) triggers it — you wouldn't touch the counter on
  something you'd genuinely finished — so a mis-tapped Finished is fixed by just editing the episode,
  no trip into Edit needed. A toast confirms the move. Confetti is suppressed on the un-mark.
- Scope: the card stepper only (List view, anime + TV episode counter). The Edit panel still has an
  explicit status dropdown, so changing the episode there leaves your chosen status alone.
- App version → `2026.10.28b`, sw cache → `v17`.

## 2026-10 — "New dub to watch" badge + dub-based "behind"
- New `newDubInfo(s)` / `newDubBadgeHTML(s)`: when the latest **dubbed** episode (`dubLatest().ep`)
  is ahead of a person's `progress` on a show they're **following** (Watching / Caught up), the card
  now surfaces a bright green **🆕 New dub · Ep N to watch** badge (or **🆕 K new dubs · Ep A–B** when
  several behind). It clears the instant `progress` reaches the dub. This pairs with the existing
  `autoDubCaughtUp()`, which already flips **Caught up → Watching** when a newer dub drops — so a card
  that read "Caught up" now both flips its status pill *and* shows the new-dub badge, then both revert
  once you bump your episode. Added to **weekCard** (compact `🆕 Ep N` chip + green card glow),
  **showCard** (meta-row badge) and **posterCard** (corner `🆕 Dub N` chip, taking priority over the
  plain dub chip). Gated to anime, non-movie, Watching/Caught up only.
- **Dub-based "behind" for dubbed anime:** `showCard`'s amber "▸ X behind" badge (which counted *sub*
  episodes) is now suppressed for any title that has an English dub signal (`dubLatest` / `asDubInfo` /
  `dubNotStarted`) — the new-dub badge is the catch-up cue there instead. Sub-only anime keep the
  original sub-based "behind" count.
- CSS: `.tag.newdub` (green gradient + pulse glow, `prefers-reduced-motion` aware), `.wk-new`, `.pnew`,
  `.wcard.has-newdub` (green border glow).
- App version → `2026.10.28a`, sw cache → `v16`.

## 2026-10 — "Up next" prefers the dub, not the sub that airs ahead
- Follow-up to the dub-aware `nextUp()`: for an anime that HAS an English dub, "Up next" now counts
  only its next **dub** drop, not its sub airing (you watch the dub, so a sub episode airing ahead
  of the dub shouldn't headline the banner). A dub that's complete or hasn't started counts as
  "nothing to watch yet"; a sub airing is used only for an anime with no English dub at all, and for
  non-anime shows. Fixes the banner showing BLEACH (sub ep 10, Mon) over ONE PIECE (dub ep 1157, Tue)
  and the other dubs due before BLEACH's Saturday dub. Verified live: pick moved from BLEACH to ONE PIECE.
- App version → `2026.10.25a`, sw cache → `v15`.

## 2026-10 — Dub-aware "Up next" banner
- `nextUp()` rewritten: it now only considers shows you're **following** (Watching / Caught up) and
  picks the soonest upcoming **event** — the next sub airing OR the next predicted dub drop
  (`dubSchedule().next`, for anime with a dub still releasing). Previously it took the soonest sub
  airing across *all* tracked shows, so a Plan-to-watch sub-only title (e.g. The Vermilion Mask)
  could headline the banner. `heroHTML()` branches on the event kind — a dub event shows
  "🎙️ Next dub up · Dub Ep N • <day>" and counts down to the dub date. The Today screen's "⏳ Up next"
  now reuses `nextUp()` too. Verified on live data: pick changed from "The Vermilion Mask" (Plan to
  watch) to "BLEACH … Dub Ep 9 • Saturday" (Caught up).
- App version → `2026.10.24a`, sw cache → `v14`.

## 2026-10 — "No English dub" routes to "Waiting for the dub"
- Refined the `dub_off` ("No English dub") behavior: it no longer excludes a show from
  `dubNotStarted()`. So a title whose auto dub data is wrong (non-English, or an announced dub
  that hasn't really dropped) now shows under **⏳ Waiting for the dub to start** ("Dub not
  announced yet") while its subs are airing, instead of being hidden as a plain sub card. The
  dub_off gate on `dubLatest`/`asDubInfo`/`dubSchedule` still suppresses the wrong episode count
  and dub day. Edit checkbox relabelled to "No English dub out yet". Verified on Tougen Anki:
  Nikko Kegon Falls Arc (dub_off) → now `dubNotStarted=true`.
- App version → `2026.10.23c`, sw cache → `v13`.

## 2026-10 — "Episode you're on" shown on every card
- **New `onEpStr(s)`** → "Ep X / Y" (progress out of episodes aired so far, or the season total when
  finished; just "Ep X" if watched ahead of what's aired; "🎬 Movie" for films). Shown as `▶ Ep X / Y`
  on **Weekly** (leads the episode line, replacing the old next-airing number — the countdown already
  conveys timing), **List** (a new `progtag` in the card meta), and **Posters** (the meta line). Works
  for your own list and anyone else's, so viewing a crew member's list shows where *they* are.
- Verified on Demon's list: Weekly cards show "▶ Ep 1155 / 1180" (One Piece), "▶ Ep 6 / 17", "▶ Ep 1 / 9", etc.
- App version → `2026.10.23b`, sw cache → `v12`.

## 2026-10 — "Waiting for the dub" state + "No English dub" override
- **"Waiting for the dub to start"** — new `dubNotStarted(s)`: anime with subs out (aired eps > 0 /
  airing / finished sub run) but no English dub started — `dubLatest` null/0 and no past AnimeSchedule
  premiere. New `weekSlot` kind `dubwait` → its own weekly section "⏳ Waiting for the dub to start"
  (separate from "Dub still releasing"), plus an amber badge on the card via `dubStartHint(aniId)`
  that shows a known future premiere ("Dub starts Nov 5"), a hand-set dub weekday, or "Dub not
  announced yet". Verified: flags exactly the right 3 titles (incl. Dragon Ball Super: Beerus) and
  excludes shows whose dub already premiered (Iceblade II, Returner's Magic S2).
- **"No English dub" override** — group-wide `dub_off` flag (checkbox in Edit) for titles an upstream
  source wrongly marks dubbed because the only dub is another language (e.g. Tougen Anki, which
  AnimeSchedule reports as dubbed with inconsistent dates). `dubOff(aniId)` gates `dubLatest`,
  `asDubInfo`, `dubSchedule`, `dubStatus` and `dubNotStarted`. Verified: Tougen Anki `ep 24 → null`.
- **Non-English auto-detect filter** — `dubStatus` (AniList streamingEpisodes) now excludes listings
  tagged with a non-English language (Spanish/Portuguese/German/… via `NON_EN_DUB`) unless also
  marked English.
- App version → `2026.10.23a`, sw cache → `v11`.

## 2026-10 — Auto "Caught up", Discover preview, duplicate-card fix
- **Auto "Caught up" from dub progress** — new `autoDubCaughtUp()`: for your own anime that are
  Watching/Caught up, if `progress >= dubLatest(aniId).ep` it sets **Caught up**; if a newer dub
  lands ahead of you (`progress < latest dub`) it reverts to **Watching**. Only runs when a real
  dubbed-episode count is known, only on your own rows, never touches Plan to watch/Finished/Dropped,
  and is idempotent (writes only on a crossing). Wired into `bump`, `setDub`, `refreshLive`,
  `refreshDubSchedules` and `reload`. Dry-run on the live data flipped 5 shows correctly, 0 wrong.
- **Discover: read before adding** — tapping a trending poster now opens the existing preview modal
  (synopsis, genres, rating, streaming links) with the ＋ Add button, instead of adding on first tap.
  `discadd` handler calls `openPreview(m)`; poster badge changed from "＋ add" to "ⓘ details".
- **Duplicate-card fix** — root cause: `buildFranchise()` only ran on a live refresh, so a just-added
  season showed as a separate card from its franchise until the next refresh (and stayed split during
  the AniList outage). Fix: `render()` now rebuilds the franchise map every time, so grouping is always
  current. Also added a dup guard to `addShow()` (won't add a title already on your list). Verified:
  one add = one row = one card; season grouping (Mushoku ×4, Skeleton Knight ×2) collapses correctly.
- App version → `2026.10.22b`, sw cache → `v10`.

## 2026-10 — Fix blank cover art for titles with no "large" image
- **Bug:** every anime cover is stored at AniList's `/cover/small/` size, and `hiRes()` upgrades it
  to `/cover/large/` for crispness. A handful of titles have no `large` variant on AniList's CDN
  (only small + medium), so those cards rendered blank — e.g. "The Laid-Off Cheat-Granting Mage
  Enjoys a Second Lease on Life" (anilistId 207329): `/cover/large/` → 404, `/cover/medium/` → OK.
- **Fix — self-healing covers:** new `healCovers()` runs after every render (debounced via
  `healCoversSoon()`), probes each `/cover/large/` URL once, and on failure swaps the element's
  background to `/cover/medium/` (always present). Results cached in `_coverProbe`, so a known-bad
  cover is swapped instantly on later renders (renders regenerate the large URL, which would
  otherwise revert the fix). `<img>`-based covers (preview, avatar picker) get the same fallback via
  a capture-phase `error` listener. No quality loss for the ~120 titles whose `large` exists.
- App version → `2026.10.22a`, sw cache → `v9`. (No What's-new entry — it's a fix.)

## 2026-10 — Phase 0: capture each show's MyAnimeList id (fallback prep)
- **Invisible prep** for a future secondary anime data source (Jikan/MAL) so the Anime board can
  survive an AniList outage by querying a different provider, not just a different network path.
  No user-facing behavior change.
- `REFRESH_Q` now also requests `idMal`. `refreshLive()` calls a new `backfillMalIds()` that, for
  every anime **you own** that doesn't yet have a stored MAL id, persists `mal_id` onto the row
  (chunked 15 at a time; one-time per show since idMal never changes). `normalize()` exposes it as
  `malId`. Over the first refresh or two after AniList is reachable again, all tracked anime get
  their MAL id recorded, which is the bridge Jikan needs.
- Only own rows are touched (Firestore rules reject writes to others' rows anyway), and it runs
  only inside the successful-refresh path, so it does nothing while AniList is down.
- Rules unchanged: `/shows` updates aren't field-restricted, so `mal_id` is allowed.
- App version → `2026.10.21c`, sw cache → `v8`. (No What's-new entry — nothing user-visible.)

## 2026-10 — "AniList is down" notice banner
- **User-facing outage banner** — when AniList can't be reached by any path, a red banner now
  appears at the top of the app explaining it's an AniList-side outage, that only the Anime board
  is affected (Shows/Movies via TMDB are fine), and that WatchLog keeps retrying. It auto-clears
  the moment AniList responds again, and has a **Retry now** button plus a dismiss ✕.
- **How it's driven** — `aniQuery()` now wraps the direct+proxy logic (renamed `aniQueryInner`):
  any successful response calls `markAniList(true)`; a failure that exhausted every path (no
  `.reached` flag) calls `markAniList(false)`. A genuine GraphQL query error (AniList answered)
  does *not* trip the banner. Dismiss hides it until AniList recovers, then a later outage re-shows
  it. `#anilistBanner` reuses the config-banner style with an `.alert` (red) variant.
- **Context:** this follows the 2026-10-21 AniList lockdown where the Worker relay itself was
  IP-banned by AniList ("manually blocked"). A proper second data source (Jikan/Kitsu) is scoped
  in `claude/watchlog-secondary-anime-source-plan.md` but not yet built — this banner is the
  interim "tell users what's going on" step.
- App version → `2026.10.21b`, sw cache → `v7`.

## 2026-10 — AniList outage fallback via the Worker
- **Problem:** AniList's GraphQL API periodically returns `403 Forbidden` (nginx edge) to
  cross-origin browser requests, with no CORS headers on the response — so the browser's
  preflight for the app's `POST` (Content-Type: application/json) fails and every AniList
  call throws `TypeError: Failed to fetch`. This takes out the entire Anime board even though
  AniList itself is up for server-side callers. Confirmed live from the deployed app: direct
  `fetch` → `Failed to fetch`; `GET` → 403 nginx page; preflight `OPTIONS` → 204 with no
  `Access-Control-Allow-Origin`. TMDB (Shows/Movies) unaffected. Widespread AniList-side issue,
  not a WatchLog bug.
- **Worker `POST /anilist` relay** — the existing `watchlog-dubs` Cloudflare Worker gains an
  `/anilist` endpoint that forwards the GraphQL `{query,variables}` body to
  `https://graphql.anilist.co` server-side with a real `User-Agent`, and returns AniList's JSON
  with the CORS headers it omits. Nothing stored; locked to `ALLOWED_ORIGINS` like `/dubs`.
  Allow-methods now `GET, POST, OPTIONS`; body capped at 20 KB.
- **App auto-fallback** — `aniQuery()` tries AniList directly first; on a *reach* failure
  (network/CORS error or an edge 4xx/5xx) it retries the same query through the Worker proxy and
  enters a 10-min cooldown so later calls skip straight to the proxy during an outage, then
  re-probe direct. A genuine GraphQL error (AniList actually answered) is surfaced as-is, no
  wasteful fallback. Proxy URL is derived from `CONFIG.ANIMESCHEDULE.worker` + `/anilist`, or set
  explicitly via the new `CONFIG.ANILIST.proxy`. Leave both blank to disable the fallback.
- Verified: 8-scenario unit test of `aniQuery` (direct-OK, net-err→proxy, 403→proxy, both-fail,
  cooldown-first, cooldown→direct-retry, explicit-URL, gql-error-no-fallback) and an 8-case Worker
  harness (preflight, forward+UA, 405/400/403 guards, health, `/dubs` intact, 404) all pass.
  The Cloudflare→AniList leg itself must be confirmed after redeploy (sandbox can't reach AniList).
- App version → `2026.10.21a`, sw cache → `v6`.

## 2026-10 — Browse Shows by day + tidier dub schedule
- **Browse Shows by release day** — the Sun–Sat chips in the Add flow now work on the 🍿 Shows
  board, not just anime. `browseByDayTv(dow)` queries TMDB `/discover/tv` with
  `air_date.gte=air_date.lte=<next weekday, local date>`, `with_original_language=en` and
  `without_genres=16,10763,10764,10766,10767` (drops animation/news/reality/soap/talk) so it
  surfaces scripted series (Slow Horses, Chicago P.D., Abbott Elementary…). The `#dayChips`
  handler routes to `browseByDayTv` on the show board, `browseByDay` on anime. `applyBoardUI`
  shows the `.day-row` for anime + shows, hides it only for Movies (no weekly release day).
- **Dub schedule no longer clutters the weekly grid** — in `renderWeek`, a `slot.kind==="dub"`
  title is only pinned to a day column when it's `Watching`/`Caught up` or has a manually-set dub
  day (`slot.ds.source==="manual"`). Catch-up dubs for `Plan to watch` titles now go to the
  "🎙️ Dub still releasing" section instead (fixes the Aristocrat S1/S2 "suddenly on Sunday" report
  — the dub premiered Oct 11 via AnimeSchedule). Verified: Aristocrat S1/S2 move out, BLEACH
  (Watching + manual day) stays pinned. App version → `2026.10.13a`, sw cache → `v5`.

## 2026-10 — 🧭 Discover & 👥 Crew (redesign increment 2)
- **Discover tab** — `renderDiscover()` on `#discoverRoot`. Shows **🔥 Trending anime**
  (live AniList `TRENDING_Q`, deduped against your list with ✓/＋ badges), **🆕 new seasons**
  of anime you track (reuses `newSeasonsList`/`seqCardHTML`), and **"Because your crew likes
  these"** — titles a crew member tracks that you don't, ranked by how many of the crew track
  them (`discCrewLikes()` via `showIdent`). Plus Search & add and 🎲 Pick-for-us shortcuts.
- **Crew tab** — `renderCrew()` on `#crewRoot`. One card per other member with a **real
  taste-match %** = Jaccard overlap of tracked `showIdent` sets (`tasteMatch()`/`jac()`), plus
  per-board alignment bars (Anime/Shows/Movies, `identSet(uid,board)`), and a **"what the crew
  is on right now"** rail of their Watching titles (`weekCard`). Tapping a card sets
  `viewingUid` and jumps to My List (read-only), same path as the profile chips.
- **4-way nav** — `#homeNav` is now ⚡ Today · 📺 My List · 🧭 Discover · 👥 Crew. `render()`
  branches on `window.homeMode`; CSS `body.mode-discover`/`mode-crew` hide the board chrome and
  show the matching root. App version → `2026.10.10b`, sw cache → `v4`.
- Verified live against real shared data (Demon 20% / Matt 4% taste match, trending badges,
  crew-likes, tap-through to a member's list).

## 2026-10 — ⚡ Today home screen (redesign increment 1)
- **New landing view** — WatchLog now opens on a **⚡ Today** screen that spans all
  three boards at once, instead of dropping you straight onto a single board. A
  **⚡ Today / 📺 My List** toggle at the top of `<main>` switches between it and the
  existing per-board views; My List is unchanged (Weekly / List / Posters, filters,
  sorting, Finished/Dropped, etc.).
- **Sections:** **📅 Dropping today** (only titles whose actual sub/dub air moment
  lands on today's calendar date — not merely "airs on this weekday", which previously
  mis-listed shows already aired earlier in the week); falls back to **⏳ Up next**
  (soonest airing) when nothing is due. Then **▶ Continue watching** (status =
  Watching, up to 16) and **🎙️ Dub watch** (anime with a dub still releasing).
  Recommendations and new-season callouts surface here too.
- **Implementation:** reuses `weekCard()` so cards look and behave identically (tap →
  details) to the weekly view. `render()` branches to `renderToday()` when
  `window.homeMode === "today"`; the profiles bar stays visible so you can view a crew
  member's Today. Verified live against real data (toggle both ways, card → detail,
  the Dropping-today date filter).

## 2026-10 — Auto dub dates from AnimeSchedule
- **Dub release info fills in automatically** — WatchLog can pull English-dub data
  (the weekly dub day, an estimated latest dub episode, and dub breaks) from
  **AnimeSchedule.net**, matched to your list by AniList ID, so dubs no longer have to
  be tracked entirely by hand. Marked **· AnimeSchedule** / *est.* so it's clearly an
  estimate, and the manual **🎙️** counter always overrides it.
- **Order of trust:** your group's 🎙️ bump (a human confirmed it) → AnimeSchedule
  (dub premiere + weekly cadence, capped at the season's episode count; long-runners
  with no episode total get the dub day but no guessed episode) → AniList auto-detect.
- **Setup:** adds a small, dedicated **Cloudflare Worker** (free, no API token) that
  relays AnimeSchedule with CORS — kept separate from the Party Up Worker. See
  `Docs/Setup guide (AnimeSchedule dubs).md`, then paste the Worker URL into
  `CONFIG.ANIMESCHEDULE.worker`. Blank = feature off, nothing changes.

## 2026-10 — Guide explains the statuses
- **Status meanings in the Help guide** — the ❓ Help guide now spells out what each
  status does: **Watching** (keeping up), **Caught up** (seen everything out so far,
  waiting on more), **Plan to watch** (saved for later), **Finished** (done — tucks
  into the collapsed ✔ Finished section and stops counting down), **Dropped** (gave
  up). Also clarifies that for anime each season is its own entry, so finishing one
  doesn't affect the others and a new season surfaces in the 🆕 New seasons callout.

## 2026-10 — Built-in "How to use" guide
- **❓ Help button** — a new **❓ Help** button in the top bar opens a short, friendly
  tour of the essentials: the three boards, adding titles, statuses & Coming soon,
  tracking season/episode and dub progress, recommendations, new-season alerts, and
  profiles/viewing friends' lists.
- **Auto-opens once for new users** — brand-new users see the guide automatically
  right after they set up their profile (gated per-device so it never nags). Existing
  users aren't interrupted; they'll see it noted in What's new and can open it from
  the ❓ button any time.

## 2026-10 — Dialogs don't close when you select text
- **Fixed a pop-up close bug** — while editing your profile (or in any dialog), if
  you dragged to highlight text in a field and released the mouse *outside* the box,
  the dialog would close and discard your edits. Pop-ups now close only on a true
  backdrop click (press **and** release on the dark area); a text selection that
  drifts onto the backdrop no longer dismisses them. Applies to the profile, add,
  edit, recommend, sign-in and what's-new dialogs.
- **Profile avatars already sync live** — note for the "friend sees my old avatar
  (panda) instead of Naruto" report: profiles update live across viewers, so this
  was a stale cached page on the other device. A hard refresh (and running this
  build) shows everyone's current avatar.

## 2026-10 — Hide boards you don't use
- **Choose your boards** — in your profile, under **Boards to show**, you can hide
  🎌 Anime, 🍿 Shows and/or 🎬 Movies tabs you don't care about. It's a per-person
  (per-device) preference, so a movies-only friend can hide anime entirely. You're
  always left with at least one board; if only one remains, the toggle hides itself,
  and if you were on a board you just hid, it switches to a visible one.

## 2026-10 — Recommend titles to each other
- **Recommendations** — tap the **💌** on any card (or in a title's details, incl.
  search results) to recommend it to **a specific friend or to everyone**, with an
  optional note. Recipients see it in a **📬 Recommended to you** section at the top
  of the matching board, with one-tap **Add to my list** or **Dismiss**. Works for
  anime, TV shows and movies; a recommendation disappears once you add it or dismiss
  it, and never shows something already on your list.
- **Setup:** adds a new Firestore **recs** collection — re-publish
  `Firebase/firestore.rules` in the Firebase console (see the Firebase setup guide)
  or recommendations can't be saved. (Local/solo mode doesn't show the feature.)

## 2026-10 — Smaller "What's new" + smarter add defaults
- **Shorter "What's new" popup** — the auto-popup now shows only what's changed
  **since you last looked** (usually a single entry), and the ✨ history view shows
  the latest few with older updates tucked behind a "Show older updates" toggle,
  instead of the whole list every time.
- **Upcoming shows default to "Plan to watch"** — adding an anime that **hasn't
  aired yet** (it would land in Coming soon) now comes in as *Plan to watch*
  instead of *Watching*, since you can't be watching it yet. Already-airing shows
  still default to Watching. (Movies/TV on the other boards already did this.)

## 2026-10 — New-season discovery for anime
- **"New seasons for your anime"** — WatchLog scans the sequel links of the anime
  you track and surfaces any **new season/sequel that's announced or airing but not
  on your list yet**, with a one-tap **＋ Add to my list**. So a new season dropping
  no longer slips by just because it's a separate AniList entry. It sits in a
  **collapsed bar** at the top of the Anime board (showing the count) so it doesn't
  crowd the screen — expand it when you want to browse. (Verified live: 12 upcoming
  sequels across a 70-title list — Frieren S3, Dandadan S3, Shield Hero S5, etc.)
- Added a sequel-details query (`SEQ_Q`); results are cached and refreshed with the
  rest of the live data.

## 2026-10 — Anime movies: grouped, labelled & filterable
- **Movie / OVA labels on anime** — anime that are movies (or OVAs, ONAs, specials)
  now carry a type label (🎬 Movie etc.) so you can tell them from TV seasons at a
  glance, on the card and in the Weekly/Poster views. (Needed adding `format` to
  the AniList refresh query.)
- **Anime movies group with the series** — a film clusters into the same series
  card as the show's seasons via AniList relations (verified: *Heroes Rising*
  lands in the My Hero franchise), and the group header shows the mix
  (e.g. "7 seasons · 2 🎬 movies").
- **Type filter** on the Anime board: All / 📺 Series / 🎬 Movies.
- **Anime movies drop the episode UI** — no "episode you're on" field, dub-episode
  counter, or "N eps" in details, since a film has no episodes.

## 2026-10 — New-season alerts for finished shows
- On the **Shows** board, a series you marked **Finished** that later gets a **new
  season** now gets a **🆕 New season** badge and floats into a **"New since you
  finished"** callout at the top of the board (both Weekly and List). It stays
  marked Finished until you tap **▶ Pick back up** to move it back to Watching.
- Detection snapshots the season/episode count when you mark a show Finished and
  compares it to TMDB later, so it catches both newly-airing and fully-dropped
  seasons. (Anime is unaffected — there each season is its own list entry.)

## 2026-10 — Ended vs between-seasons split (Shows)
- On the **Shows** board, series that have **finished airing** (TMDB "Ended"/
  "Canceled") now get their own **✅ Ended** section, split out from shows that are
  merely **💤 Between seasons** (returning, waiting on a new season). Applies to
  both the Weekly and List views, so a wrapped-up show no longer sits next to one
  that's just on hiatus.

## 2026-10 — Show password & movie/TV character avatars
- **Show-password toggle** — a 👁 tap-to-reveal on the login password field (and the
  change-password field) so you can confirm what you typed before submitting.
- **Movie & TV character avatars** — the profile avatar picker now has a
  **movie / TV** option alongside the anime one: search any film or series (or tap
  one of your tracked titles) and pick a character from its cast (actor portraits
  via TMDB). Handy for friends who don't watch anime.

## 2026-10 — Movie card fixes
- **Release dates on movie cards** — every movie now shows its release date, both
  already-released (*📅 Mar 31, 1999*) and upcoming (*📅 Releases Dec 18, 2026*),
  on the List and (as a year) Poster views.
- **Fixed the watch-sync line on movies** — it was showing a meaningless *S1 E0*
  (season/episode) for films. Movies now compare by **status** instead, so it
  reads e.g. "You · Plan · Demon · Plan · in sync ✓".

## 2026-10 — New: Shows & Movies boards
- **Three boards.** A new **🎌 Anime · 🍿 Shows · 🎬 Movies** toggle at the top
  switches the whole board between your anime (AniList), live-action/Western **TV
  series**, and **movies** — the last two from every service (Netflix, Prime,
  Disney+, etc.), powered by **[TMDB](https://www.themoviedb.org)**. TV and movies
  are separate boards (search is scoped to each), so films don't clutter your
  series list. Your anime list is untouched — all three share the same account,
  profiles and views. The **Movies** board shows **List & Poster** views only
  (no Weekly — films have no weekly release cadence).
- **Season + episode tracking:** multi-season series track **both** the season and
  the episode you're on — the card reads *On S2 · E3 / 13* with separate season and
  episode steppers (and both in Edit), and watch-sync shows each person's season &
  episode. Movies stay a single watched/plan item.
- **At-a-glance on every card:** your spot (📍 S2 · E3) now shows in the List, Weekly
  and Poster views, alongside the **latest episode out** (📺 Latest S2·E8) and a
  **▸ behind** flag when new episodes are ahead of you — mirroring how the anime
  cards show aired-episode info.
- **Full tracking on the Shows side:** search any movie or series, read a preview
  (synopsis + where it streams) before adding, then track status, progress and
  ratings. Currently-airing series get a **next-episode countdown**; every card
  shows a **where-to-stream** badge for your region (default US). Finished/Dropped
  sections, watch-sync, "Pick for us", and the Weekly/List/Poster views all work
  on the Shows and Movies boards too.
- The dub tools, character avatars and AniList genre/trending/day browse stay on
  the Anime board, where they apply. Config lives in `CONFIG.TMDB` at the top of
  `index.html`; see `Docs/Setup guide (TMDB).md` to add your own free key.
- **Renamed** the browser tab / PWA title from "WatchLog · Anime Tracker" to just
  **WatchLog**, since it now tracks TV too.

## 2026-10 — Fixes: schedules for large lists & keep your place on sync
- **Schedules now load for every show, not just the first 50.** The live AniList
  refresh requested every tracked show's data in a single page, but AniList caps
  a page at 50 results — so on the shared board (82 shows) ~25 shows past the
  first 50 got **no** schedule data. They showed as "On break / loading" with no
  air day or countdown, and never-aired ones (e.g. *The Vermilion Mask*) never
  reached the new **Coming soon** bucket. The refresh now fetches ids in chunks
  of 50, so all shows get their air day, countdown, dub status and series links.
- **Background re-syncs no longer lose your place.** When Firestore pushed an
  update or a countdown elapsed, the board re-rendered and the page jumped back
  to the top and collapsed any expanded series card — as if it had reloaded
  mid-action. The re-render now restores your scroll position and keeps expanded
  series open, and it's deferred entirely while any dialog is open.

## 2026-10 — Unique counts & smarter season grouping
- **Count = unique anime:** the number next to each name now counts unique shows
  (all seasons of one anime count once), not every season separately.
- **Groups differently-named seasons/arcs:** series grouping now also uses
  AniList's prequel/sequel/side-story links, so arcs with distinct names (e.g.
  all of Demon Slayer's — Entertainment District, Swordsmith Village, Hashira
  Training, Infinity Castle…) collapse into one card. Title-matching and
  AniList links are combined, so nothing that grouped before stops grouping.
- **Manual "Series group" field** in Edit: type the same name on each part to
  force-group anything the auto-detection misses.

## 2026-10 — Fix: Add popup disrupted while adding
- Fixed the Add-anime popup getting disrupted ("kicked out") while adding
  several shows: each add triggered a full live-sync reload + AniList refresh +
  board re-render, and that churn behind the open popup caused jank, focus loss,
  and stray taps. Now the board re-render is **deferred while the Add/Edit dialog
  is open** (and applied the moment it closes), rapid refreshes are **coalesced**
  into one, and click-outside-to-close only fires when the press actually starts
  on the backdrop (so a reflow can't close it).

## 2026-10 — "Coming soon" section
- Split the weekly view's catch-all "No upcoming episodes" into two: **💤 On
  break** (between seasons / caught up) and **🔜 Coming soon** (shows that
  haven't aired yet, flagged NOT_YET_RELEASED by AniList). So a brand-new show
  like *The Vermilion Mask* no longer sits next to shows on hiatus.

## 2026-10 — Anime character avatars
- **Anime character avatars:** in your profile, under the avatar options, search
  an anime (or tap one of your tracked shows) to load its cast, then tap a
  character to use their portrait as your avatar — Crunchyroll-style, with images
  pulled from AniList. Still works alongside the emoji presets and custom image
  URL.

## 2026-10 — New logo
- New app logo: a speech bubble with a play button (a nod to English dubs),
  replacing the plain play triangle. Updated the header badge, favicon, and the
  home-screen/PWA icons. Service worker cache bumped to v2 so the new icons
  refresh.

## 2026-10 — Browse by release day
- **Browse by release day:** the ＋ Add anime panel now has Sun–Sat chips. Tap a
  day to see every anime that airs that weekday in your timezone (via AniList's
  airing schedule) — handy for filling an empty day with something new. Each
  result still has the ⓘ preview and one-tap add.

## 2026-10 — Removed the "New this week" badge
- Removed the 🆕 "New ep/New dub" badge. It couldn't reliably tell when a new
  *dub* actually released — the sub version flagged sub airings (irrelevant for
  dub watchers), and the dub version only knew when the shared counter was last
  edited (so setup/migration edits looked like fresh releases). Clearer to drop
  it than to show a misleading signal.

## 2026-10 — Watch-sync & "Pick for us"
- **Watch-sync indicator:** on a show more than one person tracks, each card now
  shows where everyone is (e.g. "You · Ep 5 · Demon · Ep 4"), with an
  "in sync ✓" when your episodes match. Replaces the old "N also watching" line.
- **"Pick for us" button:** a 🎲 button in the toolbar picks a random title from
  your Plan to watch when you can't decide, and opens its details.

## 2026-10 — Installable app, season grouping, Dropped section, previews & more
- **Installable app (PWA):** added a web manifest, icons, and an offline service
  worker, so WatchLog installs on phones/desktop with its own icon, opens
  fullscreen, and loads instantly even offline.
- **Season grouping:** same-show seasons (detected by title) collapse into one
  expandable "series" card to cut clutter. Grouping happens within a section
  (active / Finished / Dropped), and each season stays its own editable entry.
- **"What's new" popup:** a ✨ button in the header (and an auto-popup once per
  version) shows what's been added/changed.
- **Dropped section:** shows marked Dropped now collapse into their own
  `✖ Dropped` section (like Finished) in both Weekly and List views, instead of
  cluttering the active lineup.
- **Read descriptions before adding:** each search result has an ⓘ button that
  opens a preview with the synopsis, genres, studio and streaming links —
  without adding the show. An **＋ Add to my list** button is right there if you
  decide to.
- **"New this week" cues:** a 🆕 badge marks shows whose sub or dub dropped in
  the last few days, so you can see at a glance what's new.
- **Backup / export:** a button in your profile downloads your list as a JSON
  file — a safety net and a portable copy.
- **Change password in-app:** a "Change password" field in your profile (cloud
  mode), complementing the Forgot-password link.
- **Sharper cover art:** cards now display AniList's larger cover image
  (~460px) instead of the stored low-res "small" (100px) — crisp on every
  screen, with no refetch or data change.
- **Cleaner Next-up banner:** when a show has no wide AniList banner image, the
  hero now shows its cover as a soft blurred backdrop (instead of stretching the
  small cover and looking blurry). Shows that have a real banner stay crisp.
- **Fix:** adding an anime no longer briefly shows two cards (a race between the
  optimistic add and the live-sync refresh).

## 2026-10 — Forgot-password link
- Added a **Forgot password?** link on the login screen. It emails a reset link
  (via Firebase Auth) so anyone can set their own password — handy when an
  account was created for them by someone else. Shown only in log-in mode.

## 2026-10 — Moved backend from Supabase to Firebase
- **Backend migrated to Firebase** (Firestore + Firebase Auth), so WatchLog now
  lives on the same platform as the other apps. The data layer (`CloudStore`),
  auth, and live sync (`onSnapshot`) were swapped over; the rest of the app is
  unchanged.
- Row-level security is now **`Firebase/firestore.rules`** (public read,
  owner-only write, plus a claim rule so migrated rows reattach on first login).
- Config is now the Firebase web config in `CONFIG.FIREBASE` at the top of
  `index.html` (apiKey/authDomain/projectId/…), instead of the Supabase URL/key.
- **`migrate.html`** added: a one-time, in-browser tool that copies existing
  lists (progress, ratings, dub days and all) from the old Supabase database into
  Firestore, assigned to each person's new account. Delete it after migrating.
- No feature or UI changes — same WatchLog, different backend.

## 2026-10 — Predicted dub release days
- **Dub release-day tracking.** Dubs almost always drop on a fixed weekday
  each week, but no API publishes that day ahead of time — so WatchLog now
  figures it out two ways:
  - **Auto-learn:** when anyone bumps a show's 🎙️ dub counter after a new
    episode, the date is recorded automatically, the weekday is worked out,
    and the next dub is predicted as +7 days (marked *est.*).
  - **Set by hand:** a new **Dub release day** dropdown in a show's Edit
    panel lets you pick the weekday (e.g. "Saturdays"); it's shared with the
    whole group and takes effect immediately.
- Shows with a known/declared dub day now appear **on that day in the weekly
  calendar** with a countdown, instead of sitting in a loose list. A purple
  legend distinguishes estimated dub days from exact sub airings.
- New database columns: `dub_day` (0–6 weekday override) and `dub_date`
  (date the latest dub was recorded). **Run the migration in
  `Supabase/schema.sql` (or the two `alter table` lines) before using this
  version**, or saves to the new fields will fail.

## 2026-10 — Dub-day placement fix
- Fixed a hand-set **Dub release day** being ignored in the weekly view: the
  grid checked the *sub* air day first, so a show set to e.g. Saturday still
  showed under its sub's day (e.g. Monday). A manually set dub day now takes
  priority over the sub schedule (WatchLog is dub-first) and applies even
  before any dub episode has been counted. The now-redundant sub day/time tag
  is hidden on cards placed on their dub day.

## 2026-09 — Finished section & dub-still-releasing bucket
- Shows marked **Finished** collapse into their own tucked-away section in
  both the Weekly and List views instead of cluttering the active lineup.
- Shows whose **sub has finished but whose dub is still coming** (e.g. 22 of
  24 dub episodes out) get a dedicated **🎙️ Dub still releasing** section
  instead of being wrongly lumped into "no upcoming episodes."

## 2026-08 — WatchLog launch
- Shared anime release tracker built on **AniList** (schedules) and
  **Supabase** (accounts, sync, realtime).
- Auto air day / time / next-episode countdown in each viewer's local
  timezone; Weekly, List, and Poster views.
- Accounts & profiles, personal lists in a shared space, **＋ Add to mine**,
  community dub tracking, delay-aware countdowns, ratings with group average,
  streaming links, calendar (.ics) export, bulk import, genre browse,
  trending, light/dark themes, and a mobile-friendly layout.
