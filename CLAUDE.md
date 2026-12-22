# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

A browser extension (WXT, Manifest V3, no UI framework) that switches tabs with a vertical list while a shortcut is held.

## Commands

```bash
npm run dev                                                          # Chrome with the extension loaded; dev:firefox for Firefox
npm run build                                                        # .output/chrome-mv3
npm run compile                                                      # type check
npm test                                                             # logic tests
npx tsx --test --test-name-pattern "wraps forward" tests/logic.test.ts   # one test
npm run test:e2e                                                     # list and switching, in headless Chromium
node tests/e2e-release-hides.mjs                                     # list closes on key release; not part of test:e2e
```

The browser tests load `.output/chrome-mv3`, so run `npm run build` first or they test the old build. They need internet access (example.com) and save
screenshots in `test-results/`. There is no linter.

## Architecture

**The switch happens on every key press, not on release.** `cycle` in `entrypoints/background.ts` activates the next tab at once, then tells that tab
to draw the list. Releasing the key, Enter and Esc all just close the list: Esc does not go back to the first tab.

**Shortcuts arrive two ways.** The browser's `commands` (declared in `wxt.config.ts`) and a `keydown` listener in the content script, which matches the shortcuts from the
settings page. `cycle` ignores a second call within 100 ms, so one press is never counted twice. Chrome doesn't let an extension change its `commands`,
so a shortcut set on the settings page only works where the content script runs, not on `chrome://` pages.

**Key release can happen in another tab.** The content script runs in every frame, but only the top frame draws the list. After a switch, the new
tab gets the session through `render-session` and handles the release. `pendingCommit` covers a release that comes before the background has answered.

The session lives in a variable in the background script. Messages are typed in `utils/types.ts`. Logic without browser calls (`session.ts`, `shortcuts.ts`,
`reserved.ts` in `utils/`) is what `npm test` covers. The default shortcuts are written in three places: `wxt.config.ts`, `utils/shortcuts.ts` and the content script.
