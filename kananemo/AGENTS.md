# AGENTS.md — Hiragana Mnemonics Index

This document defines the project goals, architecture, content standards, and development workflow for **Hiragana Mnemonics Index**, an interactive educational website designed for beginning Japanese language students.

---

## 1. Project Overview

- **Project Name:** Hiragana Mnemonics Index (`kananemo`)
- **Target Audience:** First-time Japanese language learners, authored for classroom and self-study use by a Japanese language instructor.
- **Educational Goal:** Help beginners recognize, pronounce, write, and memorize all **46 basic hiragana** through visual mnemonics, original illustrations, accurate stroke-order animations, native pronunciation playback, and interactive practice.
- **Core Priorities:** Correctness, usability, maintainability, and educational value.

---

## 2. Technical Requirements & Constraints

Build a simple, maintainable, beginner-friendly web application using:

- **HTML5**, **CSS3**, and **Vanilla JavaScript** only.
- **No frontend frameworks or bundlers** (do not use React, Vue, Angular, Svelte, or npm build pipelines).
- **Single-file application:** The final website must live in a single `index.html` file containing all HTML, CSS, and JavaScript.
- **External assets:** Illustrations, audio recordings, and other media may be stored in separate folders under `assets/`.
- **Stroke-order animations:** Implemented with **SVG paths** (not static images or external animation libraries).
- **Audio playback:** Browser-based playback using natural Japanese audio recordings when available, with automatic fallback to the browser's Japanese Web Speech API (`speechSynthesis` with `ja-JP`).
- **Persistence:** Browser `localStorage` for tracking studied and mastered characters. No user accounts, backend server, or external database is required for the initial version.
- **Cross-device support:** Fully responsive across desktop computers, tablets, and mobile devices.

---

## 3. Project Structure & Workspace Inventory

### Target Project Files

```text
kananemo/
├── AGENTS.md          # Project goals, architecture, coding standards, and agent rules
├── USER_STORIES.md    # Small, numbered, independently testable user stories
├── index.html         # Single-file web application (HTML, CSS, Vanilla JS)
└── assets/            # Production assets (create as needed)
    ├── images/        # Original or properly licensed mnemonic illustrations
    └── audio/         # Natural Japanese pronunciation audio files (optional/preferred)
```

### Existing Reference Materials in Workspace

The following reference files are located in the `Illustration/` folder. Use them **strictly for design inspiration, pedagogical guidance, and stroke-order verification**:

- `Illustration/a.jpg` — Concept layout showing the 5 learning components for **あ** (kana, speaker button, numbered/directional stroke-order diagram, dentist mnemonic illustration, and explanation).
- `Illustration/wikipedia-hiragana-chart.png` — Verified hiragana stroke-order chart with stroke numbers, direction arrows, and romaji. *(Note: exclude obsolete characters `ゐ` and `ゑ`; use only the 46 modern basic hiragana.)*
- `Illustration/mamanoyume-hiragana-chart.jpg` — Color-coded hiragana stroke-order reference chart with stroke numbers and directional arrows.
- `Illustration/waterford-hiragana-mnemonics-chart.pdf` — *Japanese Hiragana Mnemonics Index* (Timothy Stout, illustrations by Alexis Cowan). **Copyrighted — inspiration only.**
- `Illustration/hiragana2.pdf`, `Illustration/HIRAGANA3.pdf`, `Illustration/HIRAGANA4.pdf` (*Tofugu's Ultimate Guide*) — Additional mnemonic references. **Copyrighted — inspiration only.**
- `Prompt Jam.docx`, `Prompt kananemo.docx`, `Prompt kananemo - Copy.docx` — Project prompt drafts in the project root.

### Missing Assets & Dependencies (To Create / Source)

- `USER_STORIES.md` — Not yet created.
- `index.html` — Not yet created.
- `assets/images/` — No original/licensed mnemonic illustrations exist yet (start with `あ`).
- `assets/audio/` — No native Japanese pronunciation recordings exist yet (Web Speech API `ja-JP` fallback will be used until recordings are added).

> **Rule:** Never assume reference files or assets exist in a given folder without inspecting the workspace first. Report any missing assets explicitly before relying on them.

---

## 4. Architecture & Data Model

### Views & Learning Modes

Organize the application around clear, seamlessly switchable views:

1. **Hiragana Index (Browse Mode)**
   - Displays all **46 basic hiragana** in the traditional Japanese **gojūon** arrangement:
     - `あ い う え お`
     - `か き く け こ`
     - `さ し す せ そ`
     - `た ち つ て と`
     - `な に ぬ ね の`
     - `は ひ ふ へ ほ`
     - `ま み む め も`
     - `や （empty） ゆ （empty） よ`
     - `ら り る れ ろ`
     - `わ （empty） （empty） （empty） を` / `ん`
   - Each character appears as a clickable card showing:
     - Large hiragana character
     - Romaji pronunciation
     - Optional small illustration thumbnail
     - Studied / mastered status indicator (once progress tracking is implemented)
   - Selecting any card opens its Individual Hiragana Learning Page.

2. **Individual Hiragana Learning Page (Study Mode)**
   - Displays **five required learning components** for the selected character (plus clear navigation back to the index and to previous/next characters):
     - **A. Hiragana Character:** Large, clear Japanese typography with romaji and stroke count (e.g., `あ`, `a · 3 strokes`).
     - **B. Pronunciation:** Prominent speaker button ("Tap to listen") that plays natural Japanese pronunciation, supports unlimited replay, prefers local Japanese audio recordings when present, falls back to Japanese `speechSynthesis` (`ja-JP`), avoids English-accented pronunciation, and **never** pronounces the English letter name (e.g., never says "ay" for `あ`).
     - **C. Stroke Order Animation:** Interactive SVG animation demonstrating authentic Japanese handwriting stroke order:
       - Animates each stroke sequentially in the verified stroke order
       - Displays stroke numbers
       - Indicates stroke direction with arrows
       - Provides **Play**, **Pause**, and **Replay** controls
       - Provides an **animation speed** control (e.g., Slow / Normal / Fast or speed selector)
     - **D. Mnemonic Illustration:** Visual illustration that directly incorporates the actual hiragana character shape into a recognizable object, animal, person, or scene. The shape-to-illustration relationship must be immediately obvious, and the art style must remain consistent across all 46 characters.
     - **E. Mnemonic Explanation:** Short, memorable, beginner-friendly English explanation explicitly connecting:
       1. The hiragana's shape
       2. Its Japanese pronunciation
       3. The mnemonic illustration

3. **Practice Mode**
   - Interactive multiple-choice quizzes in both directions:
     - See hiragana → choose the correct romaji
     - See romaji → choose the correct hiragana
   - Provides immediate visual and textual feedback for correct and incorrect answers.

4. **Progress Tracking**
   - Persists studied and mastered character status in browser `localStorage` under a dedicated namespace key (e.g., `hiraganaMnemonicsProgress`).

### Reference Milestone Example: `あ`

- **Character:** `あ`
- **Romaji:** `a`
- **Pronunciation:** Natural Japanese `/a/`
- **Stroke Order:** 3 strokes, animated sequentially with stroke numbers, directional arrows, playback controls, and speed adjustment.
- **Illustration:** An original illustration of a person/character at the dentist opening their mouth, with the shape of `あ` visibly integrated into the drawing.
- **Mnemonic Explanation:** *"Open your mouth and say 'Ahh,' says the dentist."*

### Structured JavaScript Data Design

Store all character metadata in a clean, declarative JavaScript array or object inside `index.html` so characters, pronunciation sources, stroke paths, illustrations, and explanations are easy for an instructor or future agent to edit:

```js
const HIRAGANA_DATA = [
  {
    id: "a",
    kana: "あ",
    romaji: "a",
    row: "a",       // Gojūon row (a, k, s, t, n, h, m, y, r, w, n-single)
    col: 0,         // Column index 0..4 (a, i, u, e, o)
    strokeCount: 3,
    audioSrc: "assets/audio/a.mp3", // Optional; falls back to ja-JP SpeechSynthesis
    speechText: "あ",
    illustrationSrc: "assets/images/a.svg", // Or .png/.webp; original or licensed
    illustrationAlt: "Person at the dentist opening their mouth in the shape of あ",
    mnemonic: "Open your mouth and say 'Ahh,' says the dentist.",
    strokes: [
      // Verified SVG path data, start point, stroke number coordinates, and arrow vector
    ]
  }
];
```

---

## 5. Visual Design & Accessibility Standards

The website should feel like a **polished language-learning application**, not a plain textbook page:

- **Visual style:** Clean, colorful, friendly, Japanese-inspired aesthetic with soft background colors, rounded cards, subtle transitions/animations, and consistent styling across all views.
- **Typography:** Large, highly legible Japanese fonts with a clean Japanese font stack (e.g., `"Noto Sans JP"`, `"Hiragino Kaku Gothic ProN"`, `"Yu Gothic"`, `"Meiryo"`, `sans-serif`) that works offline via system fallbacks.
- **Navigation:** Clear view switching (Browse / Study / Practice), obvious "Back to Index" action, and previous/next character controls.
- **Accessibility:** Semantic HTML5 landmarks and buttons, keyboard navigability, visible focus states, descriptive `alt` text and `aria-label`s for speaker/playback controls, and accessible color contrast.
- **Responsiveness:** Clean grid scaling on desktop, tablet, and mobile viewports with touch-friendly button targets.

---

## 6. Content, Accuracy & Copyright Rules

1. **No unauthorized copyrighted images:** Do **not** extract, copy, or directly reuse illustrations from `waterford-hiragana-mnemonics-chart.pdf` (Timothy Stout / Alexis Cowan), `HIRAGANA4.pdf` (Tofugu), `hiragana2.pdf`, or `HIRAGANA3.pdf` in the live website. Create original illustrations (e.g., consistent custom SVGs or generated artwork) or use verified appropriately licensed assets.
2. **Never invent stroke order:** Always verify stroke count, stroke order, and stroke direction against verified Japanese handwriting references (`wikipedia-hiragana-chart.png`, `mamanoyume-hiragana-chart.jpg`).
3. **Accurate Japanese pronunciation:** Use authentic Japanese mora audio or `ja-JP` speech synthesis speaking the kana character (`あ`, `い`, etc.)—never pass romaji letters to an English voice.
4. **Meaningful visual mnemonics:** Never place a generic, unrelated image next to a hiragana character. The character's strokes/silhouette must be clearly woven into the illustration and tied directly to the explanation.

---

## 7. Coding Standards

- **Single-file organization (`index.html`):** Keep CSS, HTML, and JS neatly sectioned with clear comments:
  1. CSS design tokens (`:root` custom properties) and reset/base styles
  2. Component and responsive layout styles
  3. Semantic HTML shell and view containers
  4. `HIRAGANA_DATA` structured dataset
  5. Modular vanilla JS helpers (state/storage, audio controller, SVG stroke animator, view renderers, quiz engine)
- **Graceful fallbacks:**
  - If an audio file in `assets/audio/` is missing or fails to load, seamlessly fall back to `window.speechSynthesis` (`lang = "ja-JP"`). If Japanese speech synthesis is unavailable in the user's browser, show a helpful, unobtrusive notice.
  - If an illustration has not yet been generated for a character during incremental rollout, render a clean, styled placeholder without broken image icons.
- **Maintainability:** Avoid clever abstractions or over-engineering. Favor clear function names, concise comments, and easy data editing.

---

## 8. Development Workflow & AI Agent Instructions

### Core Rule: Do Not Implement Everything at Once

Build and verify the project **incrementally**, one small user story at a time.

### Initial Startup Sequence

1. Inspect the project folder and available reference materials.
2. Create `AGENTS.md` *(complete)*.
3. Create `USER_STORIES.md` breaking the work into small, independently testable stories.
4. Propose the project architecture and confirm any open decisions.
5. Identify missing assets or technical dependencies (illustrations, audio recordings).
6. Implement **only the first user story**, then test and verify it before moving on.

### Template-First Milestone (`あ` Before the Other 45)

The **first major milestone** is a complete, thoroughly verified learning page for **`あ`**, including:
- Large hiragana & romaji header
- Working Japanese pronunciation playback
- Accurate 3-stroke SVG animation with stroke numbers, directional arrows, Play/Pause/Replay, and speed control
- Original dentist mnemonic illustration incorporating the shape of `あ`
- Clear mnemonic explanation

Only after **`あ`** works cleanly across desktop and mobile should its structure and data schema be reused to implement the remaining 45 hiragana characters.

### Recommended User Story Sequence

1. Create the basic website layout and navigation shell.
2. Build the 46-character hiragana index chart in traditional gojūon order.
3. Implement character selection and view switching.
4. Create the individual character learning page layout.
5. Add Japanese pronunciation playback (audio file + `ja-JP` SpeechSynthesis fallback).
6. Implement accurate SVG stroke-order animation for `あ` (numbers, arrows, Play/Pause/Replay, speed).
7. Add the original mnemonic illustration and explanation for `あ`.
8. Verify that all five learning components work together seamlessly for `あ`.
9. Extend the verified structure, stroke animations, illustrations, and mnemonics to the remaining 45 hiragana.
10. Add Practice Mode quizzes with immediate feedback.
11. Add `localStorage` progress tracking (studied and mastered states).
12. Perform accessibility, mobile responsiveness, and visual polish pass.

### Required Format for `USER_STORIES.md`

Every story in `USER_STORIES.md` must be small enough to implement and verify independently and must contain:
- **User story** (As a…, I want…, so that…)
- **Implementation tasks**
- **Acceptance criteria**
- **Testing instructions**

### Verification Gate

After completing each user story:
- Test the result in a browser (checking desktop and mobile layouts, console errors, interactions, audio, and animations as applicable).
- Confirm all acceptance criteria pass before starting the next user story.
