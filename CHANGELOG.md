# Changelog

All notable changes to SubSensei are documented here.

## [1.2.8] — 2026-11-27

### Fixed

- **123AV subtitle still missing after "fetch subtitle" (the most common path).**
  v1.2.7 added cross-origin delivery, but only wired it into two of the three
  load paths. The main one — `tryFetchFromPocketBase()`, which runs when the
  user presses **fetch subtitle** — was missed, so the page reported success
  while the player iframe never received anything.
  All four paths now deliver:

  | path | function |
  |---|---|
  | local file picker | `handleLocalSubtitleFile` |
  | **PocketBase fetch (main path)** | `tryFetchFromPocketBase` |
  | Xunlei fallback | `loadRemoteSubtitle` |
  | iframe asking for a resend | `setupEmbedSubtitleResponder` |

- **Added a request/response handshake** so a frame that loads *after* the
  subtitle was chosen still gets it: the frame asks the page for the current
  subtitle (`request`) up to 20 times, and the page replies with whatever it
  holds. This also covers the case where the user changes episode and the
  player iframe reloads.

### Verified

In a real Tampermonkey + SubSensei install (ego lite), with the frame injected
before the page to exercise the handshake:

```
[log] SubSensei: 123AV embed frame 模式（只顯示字幕，不建面板）
[log] SubSensei: 已從主頁面接收字幕 2 條
RENDERED: {"t":2.5,"text":"SNOS-461 handshake test","display":"block"}
```

## [1.2.7] — 2026-11-27

### Fixed

- **123AV showed "local subtitle loaded" but nothing appeared on the video.**
  Javrate was fine because its player iframe is same-origin; 123AV is not.
  The page (`123av.com`) and the player (`sadie-shop.site`) are **different
  origins**, so `localStorage` is not shared and each frame runs its own
  instance of the script:

  | location | responsible for |
  |---|---|
  | 123av.com page | panel, badges, user actions (load SRT / fetch) |
  | sadie-shop.site iframe | the real `<video>`, subtitle rendering |

  The SRT loaded on the page therefore never reached the frame, and since
  v1.2.5 removed the page-side subtitle element (it used to be mounted on top
  of the iframe where it could not be seen), neither side had a subtitle to
  draw.

  Subtitle text is now carried across the origin boundary with `postMessage`:

  - the page pushes the raw SRT into the player frame after a successful load,
    on both paths (local file and online fetch) — `pushSubtitleToEmbed()`
  - the frame registers a receiver (`setupEmbedSubtitleReceiver()`) that parses
    the SRT itself and redraws immediately
  - the message tag `__subsensei123av_subtitle` keeps it separate from the
    shortcut-toast channel

### Verified

Tested by injecting into the real cross-origin frame (CDP attach to the
`sadie-shop` OOPIF), seeking to t=2.5s:

```
embed subtitle el: 1
embed buttons: 0
RENDERED: {"t":2.5,"text":"123AV subtitle line one","display":"block",
           "parent":"plyr__video-wrapper","fontSize":"26px"}
```

Eight-page regression — every page has `mainButtons: 1` and `frameBubbles: 0`:

| page | page buttons | iframe buttons | badges |
|---|---|---|---|
| missav | 1 | 0 | 12 |
| jable | 1 | 0 | 24 |
| av01 | 1 | 0 | 41 |
| fs1 | 1 | 0 | 24 |
| 123av list | 1 | 0 | 12 |
| 123av watch | 1 | 0 | 24 (12 sidebar) |
| javrate /movie/new | 1 | 0 | 60 |
| javrate category | 1 | 0 | 20 |

## [1.2.6] — 2026-11-27

### Fixed

- **Several floating "字幕" buttons on Javrate.** A Javrate movie page loads
  nine iframes, and the player (`/player/v2`) shares the `javrate.com` domain,
  so `@match *://*.javrate.com/*` makes the userscript run inside it as well.
  Every frame built its own panel and floating button.
  Two guards are needed, and the second one is the real root cause:
  1. `initializeScript()` returns early for non-top windows
     (`window.top !== window.self`) on Javrate, creating no UI at all.
  2. **`spaSelfHeal()` needs the same guard.** It re-creates the button every
     1.5 s whenever it cannot find one, so even after `initializeScript()` was
     skipped the button came back. It now also returns early inside
     `IS_JAVRATE_PLAYER` and any non-top frame.

### Verified

Tested with faithful per-frame injection (only frames a userscript manager
would actually match) on nine pages — every page has `mainButtons: 1` and
`frameBubbles: 0`:

| page | main button | iframe buttons | badges |
|---|---|---|---|
| missav | 1 | 0 | 12 |
| jable | 1 | 0 | 24 |
| av01 | 1 | 0 | 41 |
| fs1 | 1 | 0 | 24 |
| 123av list | 1 | 0 | 12 |
| 123av watch | 1 | 0 | 24 (12 grid + 12 sidebar) |
| javrate /movie/new | 1 | 0 | 60 |
| javrate category | 1 | 0 | 20 |
| javrate detail | 1 | 0 | 26 |

## [1.2.5] — 2026-11-27

### Fixed (123AV)

- **No badges in the right-hand "相關影片" sidebar.** Those cards are a
  completely different structure with no `.card`:
  `<aside class="watch-side"> > ul.watch-side__list > li > a.vside`. Worse, when
  the matched element *is* the `<a>` itself, `card.querySelector('a[href*="/v/"]')`
  cannot find itself, so `link` was `null` and the card was skipped. The card
  selector now includes `aside.watch-side .vside`, the link resolution falls back
  to the element itself, and the badge is mounted on `.vside__thumb`.
- **"SRT loaded" but no subtitle on the video.** The 123av page has no player of
  its own — the real `<video>` lives in a cross-origin iframe — but 123av cards
  contain hover preview `<video>` elements. The page-side script picked a preview
  video and mounted the subtitle on `.video-thumb-wrapper` / `.player`, i.e. on
  top of the iframe where it cannot be seen. Now:
  - `findVideoElement()` ignores preview videos (class contains `preview`,
    `data-src`/`src` pointing at `preview.mp4`, or inside
    `.video-thumb-wrapper` / `.vside` / `.card__poster`)
  - the 123av main page no longer creates a subtitle element at all; subtitles
    are always owned by the player frame
- **All shortcuts dead on 123AV** (`z`/`x`/`c` and `w e r t y u`). The main page
  has no `<video>`, so `setupShortcuts()` returned immediately; and when the
  iframe has focus, key events go to the frame and never reach the page. Now an
  embed-frame `setupEmbedShortcuts()` handles `z`/`x`/`c` plus the picture
  adjustments, applies the CSS filter to the frame's own `<video>`, and reports
  back to the page with `postMessage` so the toast still appears.

## [1.2.3] — 2026-11-27

### Fixed (Javrate)

- **Classification pages had no badges at all.** Javrate uses two different card
  class sets: `.mg-item.mg-card` (on `/movie/new`) and **`.mgn-item`** on
  category pages such as `/{code}/menu/censored`. Only the first was recognised.
  Both are supported now, with the badge mounted on `.mg-picture` or
  `.mgn-picture`.
- **Some cards produced no code.** The code is now read from the attribute the
  site already provides — `data-movie-code` — instead of scraping text, with
  `img[alt]`, `a[title]`, `strong` and finally the card text as fallbacks, and a
  stricter shape check so that bare years such as `2026` are never treated as
  codes. Uncensored-label codes such as `10MU-112726-01` now resolve correctly.

Coverage after the fix (previously 58/60 on `/movie/new` and 1/20 on
`/menu/uncensored`):

| page | cards | badges |
|---|---|---|
| `/{code}/menu/censored` | 20 | 20 |
| `/movie/new` | 60 | 60 |
| `/menu/uncensored` | 20 | 20 |
| `/movie/subtitle` | 60 | 60 |

## [1.2.2] — 2026-11-27

### Added

- **Javrate (javrate.com) support.**
  - jvrate detail pages use a UUID (`/movie/detail/{uuid}.html`), so the code is
    read from the page: the `番號` row first, then the `<h1>` prefix, then the
    document title.
  - List-page badges on `.mg-item.mg-card` cards, mounted on `.mg-picture`.
  - The player is a **same-origin** iframe (`/player/v2`), so the main page can
    reach the real `<video>` and the subtitle overlay directly. No extra
    `@match` is needed:
    - `findVideoElement()` / `findVideoContainer()` now also look inside
      same-origin iframes on Javrate
    - the subtitle element is created in the document that actually owns the
      `<video>`, with inline styling (the main stylesheet does not apply
      inside a frame)

### Fixed

- **Two floating buttons on 123AV.** Because v1.2.0 removed `@noframes` and
  added the embed `@match`, the script ran in both the 123av page and the
  player iframe, and each created its own panel and floating button. The
  embed frame now only creates the subtitle element and binds the video; it no
  longer builds any panel, button, badge or auth UI.
- **Subtitles could stop updating when `timeupdate` does not fire** — for
  example seeking a video that is still unbuffered (`readyState === 0`) or
  changing `currentTime` programmatically while paused. A 250 ms poll now
  redraws only when the playback time actually changed.

### Changed

- `@version` bumped to `1.2.2`.

## [1.2.1] — 2026-11-27

### Fixed

- **123AV list pages lost badges and the floating button after paginating.**
  123av is a SPA: clicking a pagination link calls `pushState` and then replaces
  the whole `<body>`. Everything SubSensei attaches to `document.body` — the
  floating button, the control panel, the injected `<style>` and every subtitle
  badge — silently disappeared, and nothing re-initialised because
  initialisation had already run. A self-healing watcher now runs every
  1.5 s and rebuilds the UI, re-injects the stylesheet, and rescans the list
  when `<body>` changes, the URL changes, or newly rendered cards appear
  (infinite scroll). Everything is guarded so the embed frame is unaffected.
- **Uncensored/amateur labels produced no badge.** The slug parser truncated
  multi-segment label codes, so cards such as `1pondo-111426_001`,
  `caribbeancom-111426-001`, `pacopacomama-111426_100`, `10musume-111426_01`,
  `muramura-…`, `mesubuta-…`, `heydouga-…`, `tokyo-hot-n1234`, `heyzo-…`,
  `gachinco-…` and `xxx-av-…` returned an empty ID and were skipped. The parser
  now strips version suffixes first, matches a table of known label formats
  against the *complete* slug, and only then falls back to the generic rules.
  A trailing version segment (`caribbeancom-111426-001-1`) is stripped without
  eating valid digits (`gachinco-1234` stays `gachinco-1234`).

### Changed

- The main stylesheet text is kept in `MAIN_STYLE_SOURCE` and injected with
  `id="subsensei-main-style"` so it can be detected and restored.
- `@version` bumped to `1.2.1`.

## [1.2.0] — 2026-11-27

### Added

- **123AV (123av.com) support.**
  - URL parsing for `/en/v/{slug}` incl. version suffixes
    (`-uncensored-leaked`, `-lada`, …) and FC2 (`fc2-ppv-…`) codes.
  - List-page subtitle badges on `.grid > .card` cards, mounted on
    `.card__poster`.
  - The site's player is a **cross-origin iframe** (currently
    `sadie-shop.site`). Because the Same-Origin Policy forbids the main page
    from touching that frame, the script now also runs *inside* the player
    frame, where the real `<video>` lives:
    - removed `@noframes`
    - added `@match *://sadie-shop.site/*` and `*://*.sadie-shop.site/*`
  - Inside the player frame the script deliberately skips list-page badges,
    video-ID lookup, subtitle auto-fetch and Founder claiming, since those
    belong to the main 123av page.

### Fixed

- **Script could die before it started.** `addStyle()` called
  `(document.head || document.documentElement).appendChild(...)` unconditionally.
  When the userscript manager ran the script before `<html>` existed, both were
  `null` and the whole IIFE threw, so no panel, subtitle or badge ever appeared.
  Styles are now attached on `DOMContentLoaded` when necessary.
- **`MutationObserver.observe()` could throw.** `observer.observe(document.documentElement || document.body, …)`
  threw `parameter 1 is not of type 'Node'` in the same early-execution case,
  which also killed the 4-second fallback timer. The observer is now attached
  lazily and the initialization decision is shared with the fallback timer.
- **123AV no longer shows a spurious "cannot connect to player" toast.** The
  123av main page has no `<video>` of its own, so the 15-second `initPlayer`
  timeout warning is suppressed there.

### Changed

- `@version` bumped to `1.2.0` (and the `APP_VERSION` fallback strings).

## [1.1.1] — 2026-11-18

Previous release. See git history for details.

## [1.2.9] — 2026-11-28

### Fixed (Javrate)

- **Right-hand "推薦影片" sidebar had no badges.** A third card structure was
  not covered at all:

  ```html
  <section class="right-side-movies">
    <a class="right-movie-card best-movie-link"
       data-movie-code="CAWB-073"
       style="--bg-image: url(...)">   <!-- cover is a CSS background, no <img> -->
  ```

  The card *is* the `<a>`, so `card.querySelector('a[href*="/movie/detail/"]')`
  could not find itself, `link` stayed null and the card was skipped.
  The selector now includes `.right-side-movies .right-movie-card`, the link
  resolution falls back to the element itself, and the badge sits on the `<a>`.

- **Hotkeys did nothing while the player had focus.** Key events went to the
  player iframe's document and never reached the page.
  Shortcut handling is now shared (`handleShortcutKey`, `applyPictureFilterToVideo`);
  the page tries its own `<video>` first and then each same-origin frame, and
  `setupSameOriginFrameShortcuts()` also binds keydown/keyup directly inside
  same-origin frames.

## [1.2.10] — 2026-11-28

### Fixed (Javrate)

- **Right-hand "推薦影片" cards were marked processed but never got a badge.**
  v1.2.9 added `.right-side-movies .right-movie-card` to the card selector, yet
  no badge appeared. `parseVideoIDFromCard()` resolved the code like this:

  ```js
  var jrCard = link.closest('.mg-card')
            || link.closest('.mgn-item')
            || link.closest('.mg-item');
  return javrateCodeFromCard(jrCard);
  ```

  The sidebar card's class is `.right-movie-card`, so all three `closest()` calls
  returned `null`, `javrateCodeFromCard(null)` returned `''`, and the card was
  skipped. `.right-movie-card` is now part of the chain, with a fallback to the
  link element itself.

  Verified in the real Tampermonkey install: `sideCards: 16 / sideBadges: 16`
  (was 0), `allBadges: 42` (was 26).

## [1.2.11] — 2026-11-29

### Fixed

- **123AV: the first "fetch subtitle" produced mismatched subtitles; a second
  fetch was correct.** A timing race: the page pushes the SRT into the
  cross-origin player frame (`sadie-shop.site`), but on the first attempt the
  frame may not have finished registering its receiver or mounting the
  subtitle container, so the message was lost or overwritten.
  The frame now replies with `{ type: 'ack' }` immediately, and the page
  re-sends every 1.2 s (up to 5 times) until acknowledged.

- **Javrate badges stuck on "偵測" (checking).**
  PocketBase answers an invalid token with HTTP **200 and an empty list**, not
  401. The batch query therefore "succeeded" with no hits, every code fell back
  to Xunlei, and Xunlei retries each code up to 3 × 800 ms — 60 cards stayed on
  "checking" for a very long time.
  Two changes:
  1. **Token health probe** — when a batch returns zero hits, query
     `/records?perPage=1&fields=id` first. If that is also empty the token is
     dead: clear it, mark the batch as "無" and prompt a re-login instead of
     hammering Xunlei.
  2. **Bounded concurrency when logged out** — the unauthenticated Xunlei path
     used to run strictly one at a time (worst case 144 s for 60 cards); it now
     runs at most 6 in parallel.

## [1.2.12] — 2026-11-29

### Fixed

- **Xunlei fallback loaded subtitles from an unrelated movie.**
  Reported with 123av / SNOS-367 at 03:22 showing a line that had nothing to do
  with the video. The title has **no subtitle in PocketBase at all**, so the
  script fell back to Xunlei, and the fallback result was wrong.

  Two faults:

  1. `isExactSubtitleMatch()` compared with `includes()`, so
     `SNOS-3672` matched `SNOS-367`, `IPX-1000` matched `IPX-100`, and so on.
     Matching now requires the code to be a complete token that equals the
     target after normalisation.
  2. `tryFetchFromXunlei()` auto-loaded the first result unconditionally.
     It now needs a **high-confidence** match (new `isStrongCodeMatch()`, which
     strips extensions, subtitle-language tags and bracketed tags first):
     exactly one strong match auto-loads, several are offered as a list, and
     weak-only matches are listed for the user to confirm instead of being
     loaded silently.

  Verified: 8 look-alike codes are rejected, 5 real filenames still match.

## [1.2.13] — 2026-11-29

### Fixed

- **First fetch showed the previously watched movie's subtitle.**
  123av and missav are SPAs: navigating from movie A to movie B does not reload
  the page. `spaSelfHeal()` updated `lastUrlForSpa` and rescanned badges, but it
  never cleared `subtitles` / `originalSubtitleText` and never told the player
  frame to clear. So after loading A's subtitle and switching to B, the frame
  kept rendering A's cues; the newly fetched subtitle only replaced them on the
  *second* fetch — exactly the reported "first fetch wrong, second correct".

  On a real URL change (ignoring `#hash` only changes) the script now clears the
  subtitle state and text, and on 123AV posts `{ type: 'clear' }` into the player
  frame. The frame resets its `received` flag and restarts its request loop so
  the new movie's subtitle can still be delivered.

## [1.2.14] — 2026-11-29

### Fixed

- **123AV toasts appeared in the video's bottom-right corner instead of the
  page's.** The page and the cross-origin player frame (`sadie-shop.site`) each
  run their own copy of the script and each builds its own toast container, so
  a message raised inside the frame rendered against the iframe.
  `showToast()` inside the frame now forwards the message to the page, which
  renders it in the window corner. The page registers the relay *before*
  initialisation so early messages are not missed, and a
  `__subsenseiEmbedToastBound` guard prevents double registration.

## [1.2.15] — 2026-11-29

### Fixed

- **123AV never auto-fetched subtitles.** `autoTryFetch()` was only called from
  `bindVideoElement()`, but the 123av page has no `<video>` of its own — the
  player lives in the cross-origin `sadie-shop.site` frame — so that function
  never ran on the page and auto-fetch was never triggered. Entering a movie
  page therefore required pressing "fetch subtitle" manually.

  Auto-fetch is now triggered from two page-side places:
  1. at the end of `initializeScript()` on 123AV (1.2 s delay);
  2. in `spaSelfHeal()` after an SPA navigation clears the old subtitle
     (1.5 s delay), so switching movies also auto-loads.

  `autoTryFetch()` already guards every case: not logged in (silent), quota
  exhausted (notice), and page changed before the timer fires (cancelled).

## [1.3.0] — 2026-11-29

### Added

- **Site adapter skeleton.** v1.2.0–v1.2.15 fixed over 20 bugs, almost all of
  the same shape: per-site differences (selectors, code parsing, badge mount
  points) were spread across **54 separate `if (IS_XXX)` checks** in the file, so
  fixing one site's structure repeatedly missed another's.

  `SITE_ADAPTERS` now describes each site in one object:

  ```js
  { name, match(host), isEmbedHost(host), cardSelector,
    badgeHost(card), codeFromCard(card),
    parseIdFromPath(path), parseIdFromPage(), features }
  ```

  Feature flags (`hasLocalVideo`, `crossFrameSubtitle`, `sameOriginFrames`,
  `autoFetchOnInit`, `uiOnTopFrameOnly`, `shortcutsInFrame`) are meant to replace
  the scattered checks once the migration is complete.

  This release **adds the skeleton only and changes no behaviour**, so it can be
  reverted safely. Adapters are migrated one site at a time, each followed by the
  eight-page regression run.

## [1.3.11] — 2026-12-03

Site adapter refactor plus parser, badge-cache and fallback fixes.

### Added

- **`SITE_ADAPTERS`**: every per-site difference (card selector, badge mount
  point, code parsing, capability flags) now lives in one object instead of
  being spread across 54 `if (IS_XXX)` checks in the file. Capability flags
  (`hasLocalVideo`, `crossFrameSubtitle`, `sameOriginFrames`, `autoFetchOnInit`,
  `uiOnTopFrameOnly`, `shortcutsInFrame`) derive `IS_PLAYER_FRAME`,
  `SHOULD_BUILD_UI`, `SHOULD_SCAN_BADGES`, `SHOULD_AUTO_FETCH`,
  `NEEDS_CROSS_FRAME_SUBTITLE` and `SHOULD_BIND_SHORTCUTS`.

### Fixed

- **Code parsing (all six sites).** av01 and jable use zero-padded slugs with a
  version suffix that never matched the PocketBase key:

  | slug | was | should be |
  |---|---|---|
  | `mngs00089-ltx` | `MNGS00089-LTX` | `MNGS-089` |
  | `adn00812-lada` | `ADN00812-LADA` | `ADN-812` |
  | `dsod00112-lada` | `DSOD00112-LADA` | `DSOD-112` |

  New `normalizeVideoCode()` strips suffixes and aligns zero-padding to
  PocketBase's 3-digit form. The standard pattern also widened: letters
  `{2,10}` → `{1,10}` (single-letter labels such as `C-2530`), added plain
  `digits-short` codes (`190-2`), and keeps a trailing letter (`SAN-513Z`,
  previously truncated to `SAN-513`).

- **Badge cache poisoning.** `processListCard` reused any cached status, so
  after a parser fix the old `xunlei_hit` / `none` entries (1 h TTL) kept the
  badge stuck. Only positive results (`pb_hit`, `pb_partial`) are trusted now.

- **Xunlei fallback no longer opens a subtitle picker.** Multiple
  high-confidence matches auto-load the one with the shortest filename; weak
  matches only show "not found". The picker remains for the explicit
  "search online" action.

- **Uncaught request errors.** `gmRequest` rejected even when the caller
  supplied `onerror`/`ontimeout`, producing
  `Uncaught (in promise) Error: 請求超時（8 秒）` in the console.

## [1.3.12] — 2026-12-20

### Fixed

- **missav hotkeys did nothing.** `w e r t y u` showed the toast but the video did
  not change, and `z x c` had no effect at all.

  The 1.3.4 refactor moved the logic into a shared `handleShortcutKey()` that
  used `targetDoc.querySelector('video')`. A missav list page holds **14
  `<video>` elements** (card hover previews), so the first one is a preview:
  the filter / playback rate was applied to the preview, not the player.

  `handleShortcutKey()` now uses `findVideoElement()` for the page document,
  which skips preview videos and picks the highest-scoring real player.
  Same-origin iframes (the Javrate player) still use `querySelector('video')`,
  since they only contain one video.
