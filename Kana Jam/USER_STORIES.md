# USER_STORIES.md — Hiragana Jam Backlog

Work through these stories in order. Each story is intentionally small and self-contained so an AI agent can implement and verify it cleanly in a single focused pass. See `AGENTS.md` for architecture constraints and coding standards.

---

## Progress Overview

- [x] **US-01**: Single-File Shell & Game Layout
- [x] **US-02**: Hiragana Dataset & Row Definitions
- [x] **US-03**: Perspective Slide-Guitar Fretboard Canvas
- [x] **US-04**: Scrolling Hiragana Note Waves
- [x] **US-05**: Keyboard, Mouse & Touch Lane Controls
- [x] **US-06**: Hit Detection, Timing Windows & Miss Reveal
- [x] **US-07**: Scoring, Combo Multiplier & Hit Effects
- [x] **US-08**: Spaced Repetition Engine & LocalStorage Persistence
- [x] **US-09**: Mastery-Based Adaptive Scroll Speed
- [x] **US-10**: Web Audio Slide-Guitar Synthesizer & Mute Control
- [x] **US-11**: Title Screen, Pause Menu & Session Summary
- [x] **US-12**: Kana Deck Selector & Mastery Progress Grid
- [x] **US-13**: Generated Image Assets & Preloader with Fallbacks
- [x] **US-14**: Accessibility, Reduced Motion & Mobile Polish

---

## US-01: Single-File Shell & Game Layout
- **Status**: `[x] Done`
- **Depends on**: None
- **Story**: As a player, I want a clean, responsive game stage when I open `index.html`, so that the romaji prompt, guitar fretboard area, score HUD, and lane controls are immediately visible without scrolling.
- **Scope**:
  - Create `index.html` with the internal section structure defined in `AGENTS.md`.
  - Add dark neon/stage CSS theme tokens, 4 distinct lane accent colors, and Japanese-friendly font stack.
  - Build the main layout: top HUD bar (Score, Combo, Accuracy, Audio/Menu buttons), prominent Romaji prompt banner, centered `<canvas>` container for the fretboard, and 4 bottom fret control buttons (`A`, `S`, `D`, `F`).
- **Acceptance Criteria**:
  - [x] Opening `index.html` renders a full-viewport layout with no unintended page scrollbars on desktop (`1280x720`) and mobile (`390x844`).
  - [x] HUD placeholders, prominent Romaji display area, `<canvas>`, and 4 lane buttons are clearly visible and properly aligned.
  - [x] Zero external CSS/JS/font requests and zero browser console errors.

---

## US-02: Hiragana Dataset & Row Definitions
- **Status**: `[x] Done`
- **Depends on**: US-01
- **Story**: As a learner, I want all 46 basic Gojūon hiragana organized into standard rows with accurate romaji and visually similar distractors, so the game teaches authentic hiragana in a logical order.
- **Scope**:
  - Add the 46 basic hiragana entries (`あ` through `ん`) grouped into 10 ordered rows (`a`, `ka`, `sa`, `ta`, `na`, `ha`, `ma`, `ya`, `ra`, `wa`).
  - Include Hepburn romaji (`shi`, `chi`, `tsu`, `fu`, `wo`, `n`) and optional `confusables` arrays (e.g., `あ`/`お`, `ぬ`/`め`, `わ`/`れ`/`ね`, `さ`/`き`) to enable smart distractors.
  - Add a lightweight helper API (`getAllKana()`, `getKanaByRow()`, `pickDistractors(targetKana, pool, count)`).
- **Acceptance Criteria**:
  - [x] Dataset contains all 46 unique basic hiragana with accurate romaji and row labels.
  - [x] `pickDistractors` always returns 3 unique hiragana distinct from the target, prioritizing confusables present in the active pool when available.
  - [x] Self-check validation runs cleanly on load with no errors.

---

## US-03: Perspective Slide-Guitar Fretboard Canvas
- **Status**: `[x] Done`
- **Depends on**: US-01
- **Story**: As a player, I want to see a smooth, animated slide-guitar fretboard highway with 4 strings and a glowing hit zone, so the game immediately looks and feels like a rhythm guitar game.
- **Scope**:
  - Implement DPI-aware `<canvas>` sizing and resize handling (`window.devicePixelRatio`).
  - Draw a perspective trapezoid guitar neck (narrower at the top nut, wider at the bottom bridge) with wooden/metallic fretboard rails, 4 color-coded guitar strings, scrolling horizontal fret bars, and a distinct glowing **Hit Zone (Strum Bar)** near the bottom (`~80–88%` height).
  - Drive the scrolling fret animation using `requestAnimationFrame` with clamped `deltaTime`.
- **Acceptance Criteria**:
  - [x] Fretboard renders sharply on standard and HiDPI displays and adapts smoothly when the browser window is resized.
  - [x] Horizontal fret bars scroll continuously down the neck at a smooth, frame-rate-independent pace.
  - [x] All 4 strings and the bottom Hit Zone are visually clear and aligned with the 4 lane control buttons beneath the canvas.

---

## US-04: Scrolling Hiragana Note Waves
- **Status**: `[x] Done`
- **Depends on**: US-02, US-03
- **Story**: As a player, I want waves of 4 hiragana tiles (1 correct answer and 3 distractors) to slide down the 4 strings while the matching romaji prompt is shown, so I can read and track the target character as it approaches.
- **Scope**:
  - Create a wave spawner that picks a target hiragana, updates the HUD Romaji prompt, randomly assigns the target to one of the 4 lanes, and fills the other 3 lanes with unique distractors.
  - Render each tile as a bold, legible guitar-note gem/slide puck that scales up in perspective as its normalized progress `y` travels from `0.0` (top nut) to `1.0` (bottom miss line).
  - For this story, spawn a new wave automatically once the previous wave finishes crossing the bottom (placeholder speed constant until US-09).
- **Acceptance Criteria**:
  - [x] The displayed romaji always matches exactly 1 of the 4 hiragana tiles on the active wave.
  - [x] No duplicate hiragana appear in the same wave.
  - [x] Hiragana characters remain crisp, centered, and easy to read throughout their descent down the fretboard.

---

## US-05: Keyboard, Mouse & Touch Lane Controls
- **Status**: `[x] Done`
- **Depends on**: US-03
- **Story**: As a player, I want to press keys or tap/click lanes to strum any of the 4 strings with instant visual feedback, so the controls feel snappy on desktop and touch devices.
- **Scope**:
  - Bind keyboard inputs: `A`/`1` → Lane 0, `S`/`2` → Lane 1, `D`/`3` → Lane 2, `F`/`4` → Lane 3 (ignore key-repeat events).
  - Bind pointer/touch events (`pointerdown`) on both the 4 bottom fret buttons and the corresponding lane regions on the `<canvas>`.
  - Trigger a brief visual press state on the fret button and a vibrating/glowing string flash on the canvas whenever a lane is triggered.
- **Acceptance Criteria**:
  - [x] Pressing `A/S/D/F`, `1/2/3/4`, clicking a fret button, or tapping a canvas lane all fire the unified lane-input handler for the correct lane (`0–3`).
  - [x] Holding a key down does not spam repeated lane triggers.
  - [x] Triggered lanes show immediate visual feedback on both the fret button and the guitar string.

---

## US-06: Hit Detection, Timing Windows & Miss Reveal
- **Status**: `[x] Done`
- **Depends on**: US-04, US-05
- **Story**: As a learner, I want immediate feedback on whether I picked the right hiragana—and to see the correct character when I miss—so I learn from mistakes right away.
- **Scope**:
  - Evaluate lane selection against the active wave:
    - Correct lane inside the Hit Zone (`y` within the strum zone window) → `PERFECT`.
    - Correct lane before the Hit Zone → `GOOD`.
    - Wrong lane, or wave crosses `y >= 1.0` without a hit → `MISS`.
  - On `MISS`, briefly pause/highlight the correct hiragana tile (and display e.g. `ka = か` in a clear feedback banner for ~700ms) before spawning the next wave.
  - On `PERFECT` or `GOOD`, clear the wave and smoothly advance to the next wave.
- **Acceptance Criteria**:
  - [x] Hitting the correct lane inside the Hit Zone triggers `PERFECT`; hitting it early triggers `GOOD`.
  - [x] Hitting a wrong lane or letting a wave pass the bottom triggers `MISS` and visibly reveals the correct hiragana and lane.
  - [x] Double-inputs during the brief miss-reveal/transition window cannot accidentally fail the next wave.

---

## US-07: Scoring, Combo Multiplier & Hit Effects
- **Status**: `[x] Done`
- **Depends on**: US-06
- **Story**: As a player, I want points, a streak multiplier, accuracy tracking, and celebratory visual effects when I nail notes, so the game feels rewarding and energetic.
- **Scope**:
  - Award base points (`PERFECT`: 150, `GOOD`: 100) multiplied by combo tier (`1x`, `2x` at 5+, `3x` at 10+, `4x` at 20+).
  - Track and display live Score, Combo, Multiplier badge, and Session Accuracy (`%`) in the HUD.
  - Render floating judgment text (`PERFECT!`, `GOOD!`, `MISS`) and simple canvas spark particles radiating from the struck note position.
- **Acceptance Criteria**:
  - [x] Score, combo, multiplier, and accuracy update accurately on every hit and miss.
  - [x] Missing resets the combo to `0` and multiplier to `1x` without resetting total score.
  - [x] Particle bursts and floating judgment labels animate smoothly and clean themselves up without leaking objects or slowing FPS.

---

## US-08: Spaced Repetition Engine & LocalStorage Persistence
- **Status**: `[x] Done`
- **Depends on**: US-02, US-06
- **Story**: As a student, I want the game to remember which hiragana I know and bring back ones I struggle with more often, so my practice time is spent efficiently across sessions.
- **Scope**:
  - Implement the SRS state store (`hiraganaJam.progress.v1` in `localStorage`) tracking per-kana `mastery` (`0–5`), `streak`, `correct`, `misses`, and `dueTurn` (or timestamp).
  - Update SRS rules on every outcome:
    - Correct hit: increment `streak` and `correct`; advance `mastery` (up to `5`) and schedule `dueTurn` farther out using expanding intervals (e.g., `2, 4, 8, 15, 28` turns).
    - Miss: increment `misses`, reset `streak` to `0`, decrease `mastery` by 1 (minimum `0`), and schedule `dueTurn` soon (`1–2` turns) so it resurfaces quickly.
  - Implement progressive unlocking: start with Row 1 (Vowels `a i u e o`) and automatically unlock the next row once all kana in currently unlocked rows reach at least `mastery >= 2`.
  - Implement a smart selector that picks the next target kana from due items first, then low-mastery/new items, avoiding the exact same kana twice in a row when pool size > 1.
- **Acceptance Criteria**:
  - [x] Missed hiragana reappear noticeably sooner than mastered hiragana.
  - [x] Reloading the browser restores all per-kana mastery, counts, and unlocked rows from `localStorage`.
  - [x] Corrupt or missing `localStorage` data falls back safely to a fresh profile without crashing.
  - [x] Completing early rows unlocks the next hiragana row automatically with a brief non-intrusive toast notification.

---

## US-09: Mastery-Based Adaptive Scroll Speed
- **Status**: `[x] Done`
- **Depends on**: US-04, US-08
- **Story**: As a student, I want hiragana I know well to slide down the guitar faster while new or missed characters move slower, so the difficulty adapts automatically to each character.
- **Scope**:
  - Map each kana's `mastery` level (`0` through `5`) to a distinct wave scroll speed (in normalized fretboard units per second), ranging from comfortable beginner reading speed (`mastery 0`, e.g., ~6.5s descent) up to brisk arcade speed (`mastery 5`, e.g., ~2.2s descent).
  - Add subtle micro-variation or streak momentum without making level-0 characters unfairly fast.
  - Show a compact mastery/tempo indicator next to the Romaji prompt (e.g., 5-bar mastery meter + speed label like `NEW`, `GROOVE`, `JAM`, `SHRED`) so the player understands why a note is moving slower or faster.
- **Acceptance Criteria**:
  - [x] A `mastery 0` character moves visibly slower than a `mastery 3` or `mastery 5` character.
  - [x] Missing a fast character lowers its mastery and makes its next appearance visibly slower.
  - [x] The HUD displays the current target character's mastery/tempo tier clearly during play.

---

## US-10: Web Audio Slide-Guitar Synthesizer & Mute Control
- **Status**: `[x] Done`
- **Depends on**: US-05, US-07
- **Story**: As a player, I want satisfying guitar pluck sounds when I hit notes and a muted buzz when I miss, with an easy mute button, so the game feels musical.
- **Scope**:
  - Build a lightweight Web Audio API synthesizer initialized safely on the first user gesture.
  - Assign each of the 4 lanes a harmonic musical pitch (e.g., pentatonic/open-tuning notes) with a plucked string envelope and subtle slide pitch bend on `PERFECT` hits.
  - Add a subtle power-chord shimmer on combo milestones (`5`, `10`, `20`) and a muted fret thud/buzz on `MISS`.
  - Wire up the HUD Mute/Unmute toggle and persist the mute preference in `localStorage`.
- **Acceptance Criteria**:
  - [x] Audio initializes cleanly on the first click/keypress with no browser autoplay errors.
  - [x] Each lane produces a distinct, pleasant guitar-like note; `PERFECT` sounds brighter than `GOOD`; `MISS` sounds clearly distinct.
  - [x] Toggling Mute silences all sounds immediately and remembers the setting after page reload.

---

## US-11: Title Screen, Pause Menu & Session Summary
- **Status**: `[x] Done`
- **Depends on**: US-07, US-08, US-10
- **Story**: As a player, I want a welcoming start screen, the ability to pause mid-jam, and a summary screen when I finish a round, so the game feels complete and easy to control.
- **Scope**:
  - Add a clean game state machine: `TITLE`, `PLAYING`, `PAUSED`, `SUMMARY`.
  - **Title screen**: Game title, short 1-sentence how-to-play, control key hints (`A S D F` / tap), `Start Jam` button, and session length option (`Endless` or `20-Note Set`).
  - **Pause overlay**: Triggered via `Esc`, `P`, or HUD Pause button; freezes wave movement and audio; offers `Resume`, `Finish & Summary`, and `Title Screen`.
  - **Session Summary**: Shows score, accuracy, best combo, characters leveled up this session, and top characters to review, plus `Jam Again` button.
- **Acceptance Criteria**:
  - [x] Game boots cleanly on the Title screen (no waves silently failing in the background before clicking Start).
  - [x] Pausing freezes the fretboard and timers accurately; resuming continues smoothly without a `deltaTime` jump.
  - [x] Finishing a 20-Note Set (or choosing Finish from Pause) displays an accurate Session Summary and allows starting a fresh round.

---

## US-12: Kana Deck Selector & Mastery Progress Grid
- **Status**: `[x] Done`
- **Depends on**: US-08, US-11
- **Story**: As a student, I want to inspect my mastery across all 46 hiragana and optionally focus on specific rows, so I can track my progress and drill tricky sets.
- **Scope**:
  - Add a `Kana Deck` / `Progress` modal accessible from the Title screen and Pause menu.
  - Display all 10 hiragana rows in a clean grid where each kana tile shows its character, romaji, and color-coded mastery level (`0–5`) plus accuracy tooltip/detail.
  - Support two practice modes:
    - **Adaptive Mode** (default): uses automatic progressive row unlocking.
    - **Custom Practice**: lets the player toggle individual rows on/off (requiring at least 1 row selected).
  - Include a two-step confirmed **Reset Progress** button to clear saved SRS data safely.
- **Acceptance Criteria**:
  - [x] All 46 hiragana appear grouped by row with accurate live mastery levels from the SRS store.
  - [x] Switching to Custom Practice and selecting e.g. only the `K-row` spawns waves exclusively from that row (with distractors drawn cleanly).
  - [x] Reset Progress requires confirmation and cleanly restores all kana to `mastery 0`.

---

## US-13: Generated Image Assets & Preloader with Fallbacks
- **Status**: `[x] Done`
- **Depends on**: US-03, US-11
- **Story**: As a player, I want rich custom artwork for the stage backdrop, guitar fretboard texture, and title emblem, so Hiragana Jam has a polished visual identity.
- **Scope**:
  - Generate cohesive, optimized image assets in `assets/`:
    - `assets/stage-bg.png` — moody concert/jam-room neon backdrop
    - `assets/fretboard-tex.png` — warm dark woodgrain texture for the guitar neck
    - `assets/logo-emblem.png` — Hiragana Jam stylized guitar-pick/logo emblem for the Title screen
  - Add a lightweight image preloader in `index.html` that renders these assets into the Title screen, background, and `<canvas>` fretboard once loaded, while keeping existing procedural visuals as instant fallbacks.
- **Acceptance Criteria**:
  - [x] Generated images exist under `assets/` and render cleanly in the game without obscuring romaji/hiragana legibility.
  - [x] Temporarily renaming or missing an image file does not cause uncaught errors or broken UI (procedural fallback renders cleanly).
  - [x] Canvas animation remains smooth (60fps target) with textures enabled.

---

## US-14: Accessibility, Reduced Motion & Mobile Polish
- **Status**: `[x] Done`
- **Depends on**: US-11, US-12, US-13
- **Story**: As any learner on desktop or mobile, I want accessible controls, readable contrast, and optional reduced motion, so I can practice comfortably on any device.
- **Scope**:
  - Add distinct geometric lane markers/icons alongside lane colors (e.g., circle, diamond, triangle, square) on both the fret buttons and note tiles for colorblind accessibility.
  - Honor `prefers-reduced-motion` and provide an in-game Reduced Motion toggle (disables screen shake, particle bursts, and intense glow flashes while keeping smooth readable note movement).
  - Ensure full keyboard accessibility for menus (Tab order, Enter/Space activation, `Esc` to close modals) and large, thumb-friendly fret buttons on narrow touchscreens.
- **Acceptance Criteria**:
  - [x] Each of the 4 lanes is distinguishable without relying on color alone.
  - [x] Enabling Reduced Motion suppresses particles/flashes cleanly without breaking gameplay feedback.
  - [x] On mobile viewports (`390x844`), fret buttons are easy to tap with zero accidental text selection or double-tap zoom.
