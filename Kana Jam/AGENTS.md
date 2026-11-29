# AGENTS.md — Hiragana Jam

## Project Overview

**Hiragana Jam** is a spaced-repetition rhythm/recognition game inspired by *Guitar Hero* and slide guitar. Students are shown a **romaji** prompt (e.g., `ka`, `shi`, `tsu`) and must select the matching **hiragana** tile sliding down a 4-string guitar fretboard highway. As the student masters a specific hiragana character, that character slides down the fretboard faster and appears at longer spaced-repetition intervals; characters the student misses slow down and resurface sooner for reinforcement.

---

## Architecture & Repository Layout

Keep the repository minimal, zero-build, and self-contained:

```text
.
├── AGENTS.md          # Agent instructions, architecture rules, and conventions
├── USER_STORIES.md    # Ordered backlog of small, focused user stories
├── index.html         # Complete game (all HTML, CSS, and JavaScript in one file)
└── assets/            # Generated image assets (backgrounds, fretboard textures, icons)
```

### Hard Constraints
1. **Single HTML file**: All markup, CSS (`<style>`), and JavaScript (`<script>`) MUST live in `index.html`. Do not split code into separate `.js` or `.css` files.
2. **Zero build tools & zero external CDN dependencies**: `index.html` must run directly in any modern browser (opened locally or served statically) without `npm`, bundlers, or external font/library requests.
3. **Generated image assets only in `assets/`**: Reference images with relative paths (e.g., `assets/stage-bg.png`). Every image must have a graceful CSS or Canvas fallback so the game still works cleanly if an asset is missing or fails to load.
4. **Synthesized audio**: Use the browser's built-in **Web Audio API** for guitar plucks, chord chimes, and miss feedback rather than external audio files.

---

## Internal Code Organization (`index.html`)

Keep `index.html` organized into clearly marked sections so agents can edit one concern without creating spaghetti code:

- `<style>`
  - CSS custom properties (theme tokens, lane colors, typography)
  - Layout, HUD, fretboard stage, and responsive rules
  - Overlays/modals (Title, Pause, Summary, Deck/Mastery drawer)
- `<body>`
  - Semantic app shell, HUD bar, `<canvas>` stage, lane touch/click buttons, and modal containers
- `<script>` (wrapped in an IIFE or module-like namespace with clear section banners):
  1. `// === CONSTANTS & CONFIG ===`
  2. `// === HIRAGANA DATA ===` (46 basic Gojūon characters in 10 rows)
  3. `// === SRS ENGINE & STORAGE ===` (mastery levels, scheduling, `localStorage` persistence)
  4. `// === AUDIO ENGINE ===` (Web Audio guitar synth + mute state)
  5. `// === ASSET LOADER ===` (preloads `assets/*` with fallback flags)
  6. `// === GAME STATE & LOGIC ===` (wave spawning, adaptive speed, hit detection, scoring)
  7. `// === CANVAS RENDERER ===` (perspective fretboard, strings, scrolling notes, hit zone, particles)
  8. `// === INPUT & UI CONTROLLERS ===` (keyboard, pointer/touch, HUD updates, modals)
  9. `// === MAIN LOOP & BOOTSTRAP ===` (`requestAnimationFrame` with clamped `deltaTime`)

---

## Core Game Design Rules

### 1. Gameplay Loop
- A **target romaji** prompt is prominently displayed for the active (lead) wave on the fretboard.
- Each wave consists of **4 hiragana tiles**—one per guitar string/lane—sliding simultaneously down the perspective fretboard toward the **Hit Zone (Strum Bar)** near the bottom:
  - 1 tile is the **correct hiragana** matching the romaji prompt.
  - 3 tiles are **distinct distractors** chosen from active/confusable kana.
- Players select a lane using:
  - Keyboard: `A`, `S`, `D`, `F` or `1`, `2`, `3`, `4`
  - Pointer/Touch: clicking/tapping the fret button at the bottom of a lane or tapping the lane directly
- **Scoring & Learning Balance**:
  - Selecting the correct lane while the wave is inside the glowing Hit Zone awards a **`PERFECT`** hit (bonus points + strong guitar strum + particle burst).
  - Selecting the correct lane earlier (above the Hit Zone) still counts as a **`GOOD`** hit so beginners are never punished for recognizing a character quickly.
  - Selecting the wrong lane—or letting the wave pass the bottom miss line—counts as a **`MISS`**, resets the combo, and briefly highlights the correct hiragana so the student immediately learns it.

### 2. Spaced Repetition (SRS) & Adaptive Speed
- Track per-hiragana mastery in `localStorage` under a versioned key: `hiraganaJam.progress.v1`.
- Each character maintains:
  - `mastery`: integer `0` (New) to `5` (Mastered)
  - `streak`: consecutive correct hits for this character
  - `correct`: total correct count
  - `misses`: total miss count
  - `dueAt`: turn counter or timestamp indicating when the character is next due for review
- **Adaptive Speed Rule**:
  - Each wave's scroll speed is driven by the target hiragana's current `mastery` level (`0` = slow, approachable speed; `5` = fast, high-energy Guitar Hero speed).
  - Correct hits advance `mastery` (up to `5`) and lengthen the review interval.
  - Misses drop `mastery` (at least 1 level, floor `0` or `1`), reset the character's `streak`, slow its next appearance down, and schedule it to reappear quickly.
- **Curriculum**:
  - All 46 basic Gojūon hiragana organized into 10 rows (`a`, `ka`, `sa`, `ta`, `na`, `ha`, `ma`, `ya`, `ra`, `wa/wo/n`).
  - Progressive mode starts with Vowels (`a i u e o`) and gradually unlocks new rows as earlier characters gain mastery; students can also toggle custom rows in the Deck Selector.

---

## Coding Standards

- **Frame-rate independence**: Always compute movement using `deltaTime` in seconds, clamped (`Math.min(dt, 0.05)`) to prevent jumps after tab-switching.
- **Crisp Canvas rendering**: Scale the `<canvas>` backing store by `window.devicePixelRatio` on init and resize.
- **Japanese typography**: Use a cross-platform system font stack that renders hiragana clearly without external downloads:
  `'Hiragino Kaku Gothic ProN', 'Yu Gothic', 'Meiryo', 'Noto Sans JP', system-ui, sans-serif`
- **Safe persistence**: Wrap all `localStorage` reads/writes in `try/catch` and validate loaded JSON before applying it.
- **Accessibility**: Pair lane colors with distinct fret key labels (`A/S/D/F`) and note shapes/markers so gameplay never relies on color alone. Respect reduced-motion preferences where applicable.

---

## Agent Workflow Instructions

Follow this workflow whenever working on Hiragana Jam:

1. **Work one story at a time**: Open `USER_STORIES.md` and pick the **first unchecked story** whose dependencies are complete (unless the user explicitly asks for a specific story ID).
2. **Stay strictly within scope**: Implement only what the selected story and its acceptance criteria ask for. Do not implement future stories early or refactor unrelated sections.
3. **Preserve existing behavior**: Never break previously completed stories or remove existing keyboard/touch bindings, HUD readouts, or saved-data compatibility.
4. **Verify before marking done**:
   - Load `index.html` and test every acceptance criterion for the story.
   - Check the browser console for zero runtime errors or uncaught warnings.
   - Test both keyboard and mouse/touch paths when working on interaction stories.
   - Verify layout at both desktop and narrower/mobile widths.
5. **Update `USER_STORIES.md`**: Once all acceptance criteria pass, mark the story's checkboxes as `[x]` (including the story header status) and summarize what changed and how it was verified.
