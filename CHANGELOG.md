# Changelog

All notable changes to SubSensei are documented here.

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
