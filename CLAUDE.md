# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Single-page Wordle-style game built with React 18 + Vite 5. Deployed to GitHub Pages at https://r09521516.github.io/wordle/.

## Commands

- `npm run dev`: Vite dev server
- `npm run build`: production build to `dist/`
- `npm run lint`: ESLint with `--max-warnings 0`. As of 2026-12 it fails on an unused `React` import in `src/main.jsx`, which predates this file.
- `npm run deploy`: builds (`predeploy`), then publishes `dist/` to the `gh-pages` branch. This is outward-facing, so run it only when asked.

There is no test framework and there are no tests.

## Architecture

All game logic is in `src/App.jsx`, which is one component. Things to know before you edit it:

- **Word list**: the `WORDSLIST` constant in `App.jsx`. Every entry must be 5 uppercase A–Z letters. Guesses are **not** checked against this list; it is only the pool of possible answers.
- **Answer state is outside React**: `ANSWER` is a module-level `var`. Reset reassigns it, and the re-render comes from the `setWords`/`setCheck` calls.
- **Input cursor is a closure variable**: `count` lives inside the mount-only `useEffect`, not in state. The keydown handler and `reset()` both mutate it. A new handler that needs the cursor has to go inside that same effect.
- **Imperative DOM**: the code uses `document.getElementById` for `#btnreset` (its click listener is attached by hand, not through `onClick`), `#show` (a checkbox that toggles answer visibility through CSS), and `#keyin` (a text input used only to bring up the mobile keyboard).
- **Tile `val` encoding**: -1 = empty, 0 = typed, 1 = absent (gray), 2 = present (orange), 3 = correct (green). These map to the CSS classes `box`, `exclude`, `include`, `correct`, and the win state adds `.yeah` on the root.
- Scoring uses `indexOf` and does not handle repeated letters the way Wordle does.
- `--doc-height` is set from `window.innerHeight` at module load for the mobile viewport height.

## Deployment gotcha

`vite.config.js` sets `base: '/wordle'`, and `package.json` `homepage` points at the same Pages path. If you change one, change the other.
