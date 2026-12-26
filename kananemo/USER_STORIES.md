# USER_STORIES.md — Hiragana Mnemonics Index

This backlog breaks the **Hiragana Mnemonics Index** (`kananemo`) project into 12 small, independently testable user stories. Follow the incremental workflow in [AGENTS.md](AGENTS.md): complete, test, and verify each story before starting the next.

> **Milestone Gate:** Stories 1–8 build a complete, verified learning experience for **`あ`**. Do not implement the remaining 45 characters (Story 9) until **`あ`** passes all acceptance criteria across desktop and mobile.

---

## Story 1: Basic Website Layout and Navigation Shell

**User Story**  
As a beginning Japanese student, I want a clean, welcoming website layout with clear navigation between Browse, Study, and Practice views, so that I can easily find my way around the learning app on any device.

**Implementation Tasks**
- Create the single-file `index.html` with organized sections for CSS tokens, base/component styles, semantic HTML5 landmarks (`header`, `nav`, `main`, `footer`), data placeholder, and modular Vanilla JavaScript.
- Define a Japanese-inspired visual design system (soft washi-paper background, crisp rounded cards, warm ink typography, sakura/vermilion/indigo accents, Japanese font stack with system fallbacks).
- Build a sticky, responsive header featuring the **Hiragana Mnemonics Index** title and primary view switcher (`Browse`, `Study`, `Practice`).
- Create switchable view containers (`#view-browse`, `#view-study`, `#view-practice`) with clean placeholder shells and Vanilla JS view-switching state.

**Acceptance Criteria**
- `index.html` opens directly in a browser with no build step, no external JS frameworks, and zero console errors.
- Header displays the site title and three clearly labeled navigation controls (`Browse`, `Study`, `Practice`).
- Clicking each navigation tab displays its corresponding view container, hides the others, and updates `aria-current="page"` and active visual styling.
- Layout adapts cleanly across desktop (≥ 1024px), tablet (~768px), and mobile (~375px) widths with no horizontal overflow.
- Navigation controls are keyboard-accessible with visible focus indicators.

**Testing Instructions**
1. Open `index.html` in a browser and open DevTools Console (confirm 0 errors).
2. Click `Browse`, `Study`, and `Practice` tabs; confirm the visible section and active tab indicator update each time.
3. Navigate tabs using `Tab` and `Enter`/`Space` keys; confirm focus rings are visible and activation works.
4. Resize viewport to desktop (1280×800), tablet (768×1024), and mobile (375×812); confirm clean spacing and zero horizontal scrollbars.

---

## Story 2: 46-Character Hiragana Index Chart (Gojūon Grid)

**User Story**  
As a beginning Japanese student, I want to browse all 46 basic hiragana arranged in the traditional Japanese gojūon order, so that I can see the full syllabary structure and pick characters to study.

**Implementation Tasks**
- Populate the structured `HIRAGANA_DATA` array in `index.html` with all 46 modern basic hiragana (excluding obsolete `ゐ` and `ゑ`), including `id`, `kana`, `romaji`, `row`, `col`, `strokeCount`, and placeholder fields for audio, illustration, mnemonic, and strokes.
- Render the 5-column gojūon chart inside `#view-browse` with accurate empty grid cells for the `y` row (`や _ ゆ _ よ`) and `w` row (`わ _ _ _ を`), plus `ん`.
- Display each character as a clickable card showing a large, legible hiragana character, its romaji pronunciation, and an optional thumbnail slot.
- Add a clean row/column helper header (e.g., `a i u e o` columns) and character count summary ("46 Basic Hiragana").

**Acceptance Criteria**
- Exactly 46 basic hiragana characters are displayed in traditional gojūon order (`あ` through `ん`), with `ゐ` and `ゑ` excluded.
- `や ゆ よ` align under columns `a`, `u`, `o`; `わ を` align under columns `a`, `o`; `ん` is cleanly placed at the end.
- Every character card shows the large hiragana glyph and accurate Hepburn romaji (`shi`, `chi`, `tsu`, `fu`, `wo`, `n`, etc.).
- Cards have hover/focus elevation states, touch-friendly hit targets, and remain readable on mobile viewports.

**Testing Instructions**
1. Open Browse Mode and count the rendered character cards (verify total is 46).
2. Check alignment of the `y` (`や _ ゆ _ よ`) and `w` (`わ _ _ _ を`) rows and placement of `ん`.
3. Verify romaji labels on tricky kana: `し` (`shi`), `ち` (`chi`), `つ` (`tsu`), `ふ` (`fu`), `を` (`wo`), `ん` (`n`).
4. Inspect desktop and mobile (375px) layouts to confirm all 5 columns fit cleanly without overflowing or clipping text.

---

## Story 3: Character Selection and View Switching

**User Story**  
As a student, I want clicking any hiragana card in the index to open that character in Study Mode—and to move easily back to the index or to previous/next characters—so that studying flows smoothly.

**Implementation Tasks**
- Wire click and keyboard activation on every hiragana card in `#view-browse` to select that character and switch to `#view-study`.
- Maintain `selectedCharId` in application state (defaulting to `"a"` if the user navigates directly to Study Mode).
- Sync the URL hash (e.g., `#study/a`, `#browse`, `#practice`) so browser Back/Forward buttons and direct links work cleanly.
- Add a "Back to Index" button and "Previous" / "Next" character buttons in Study Mode.

**Acceptance Criteria**
- Clicking any of the 46 cards switches to Study Mode showing the chosen character.
- "Back to Index" returns to Browse Mode.
- "Previous" and "Next" buttons step sequentially through all 46 characters in gojūon order (gracefully handling wrap-around or disabled boundaries at `あ` and `ん`).
- Browser Back/Forward navigation and page refresh preserve the active view and selected character via URL hash.

**Testing Instructions**
1. Click `あ`, then click `Next` → verify `い` loads; click `Previous` → verify `あ` returns.
2. Click `Back to Index` → verify Browse Mode appears.
3. Click `ん` and test boundary behavior on `Next` and `Previous`.
4. Reload the page on `#study/ka` and confirm Study Mode loads `か` directly.

---

## Story 4: Individual Character Learning Page Layout

**User Story**  
As a student, I want a structured, scannable Individual Hiragana Learning Page displaying all five learning areas clearly, so that I can focus on one character at a time without feeling overwhelmed.

**Implementation Tasks**
- Design the `#view-study` layout with five clearly labeled learning sections:
  1. **Character Header:** Large hiragana glyph, romaji pronunciation, and stroke count (e.g., `Learn あ`, `a · 3 strokes`).
  2. **Pronunciation Panel:** Dedicated speaker button container ("Tap to listen").
  3. **Stroke Order Panel:** Square writing grid canvas (`SVG` container) with playback controls bar.
  4. **Mnemonic Illustration Panel:** Visual card area with graceful placeholder when an artwork asset is not yet added.
  5. **Mnemonic Explanation Panel:** Highlighted callout box displaying the English mnemonic sentence.
- Make the layout two-column on desktop/tablet and cleanly stacked on mobile.

**Acceptance Criteria**
- Selecting any character renders all five labeled learning sections with accurate character, romaji, and stroke count metadata.
- Characters without illustrations yet display a clean, intentional styled placeholder (never a broken image icon).
- Typography renders the main hiragana glyph prominently and legibly.
- All five sections stack gracefully on mobile (375px) with comfortable spacing and no clipped elements.

**Testing Instructions**
1. Open Study Mode for `あ` and verify all five sections are clearly visible and labeled.
2. Switch to another character (e.g., `か`) and verify header metadata and graceful placeholder rendering.
3. Verify responsive layout at 1280px, 768px, and 375px widths.

---

## Story 5: Japanese Pronunciation Playback

**User Story**  
As a student, I want to click a prominent speaker button to hear authentic Japanese pronunciation of any hiragana character as many times as I need, so that I learn the true Japanese sound instead of an English letter name.

**Implementation Tasks**
- Build an audio controller module in `index.html` that:
  1. Attempts to play a local Japanese recording from `assets/audio/<id>.mp3` (if present and playable).
  2. Automatically falls back to `window.speechSynthesis` using `lang = "ja-JP"`, selecting a Japanese voice when available, and speaking the kana character (`speechText`, e.g., `"あ"`)—never the romaji letter.
  3. Cancels any in-progress utterance before replaying so rapid clicks work cleanly.
  4. Displays a polite, unobtrusive fallback message if no audio file and no Japanese speech voice are available in the browser.
- Add visual playing feedback (button pulse/active state) and accessible `aria-label` (e.g., `Listen to Japanese pronunciation of あ`).

**Acceptance Criteria**
- Clicking the speaker button plays Japanese pronunciation without console errors, even when `assets/audio/` files are absent.
- `speechSynthesis` receives the Japanese kana (`あ`), never romaji (`a`), and explicitly sets `utterance.lang = "ja-JP"`.
- Unlimited consecutive replays work reliably without overlapping audio or stuck UI states.
- Keyboard activation (`Enter`/`Space`) triggers playback identically to clicking.

**Testing Instructions**
1. Open Study Mode for `あ` and click the speaker button; confirm Japanese `/a/` plays (or verify the `ja-JP` SpeechSynthesis call and clean fallback notice if testing in an environment without Japanese system voices).
2. Click the speaker button 5 times quickly; confirm playback restarts cleanly with no overlapping voices or console errors.
3. Test on `い`, `う`, `え`, `お` to confirm each speaks its Japanese kana sound.

---

## Story 6: Accurate SVG Stroke-Order Animation for `あ`

**User Story**  
As a student learning to write `あ`, I want an interactive SVG animation showing all three strokes in authentic Japanese handwriting order with stroke numbers, direction arrows, playback controls, and speed adjustment, so that I can practice writing it accurately.

**Implementation Tasks**
- Verify the 3-stroke order and directions of `あ` against `wikipedia-hiragana-chart.png` and `mamanoyume-hiragana-chart.jpg`:
  1. Stroke 1: Slightly curved horizontal stroke left-to-right near the top.
  2. Stroke 2: Slightly curved vertical stroke top-to-bottom through the center.
  3. Stroke 3: Diagonal entry downward-left, sweeping up-right, and looping around clockwise/down-left into a rounded belly and open tail.
- Author clean, smooth SVG `<path>` data for `あ` inside `HIRAGANA_DATA` along with verified start points, stroke number badge coordinates, and directional arrow markers.
- Implement a reusable Vanilla JS `StrokeAnimator` module that draws strokes sequentially using SVG `stroke-dasharray` / `stroke-dashoffset` animation over subtle faint guide strokes and a traditional 4-quadrant handwriting guide box.
- Wire **Play**, **Pause**, **Replay**, and **Speed** controls (`Slow 0.5x`, `Normal 1x`, `Fast 1.5x`).

**Acceptance Criteria**
- `あ` animates exactly 3 strokes in authentic Japanese order and direction matching the verified reference charts.
- Each stroke displays its stroke number (`1`, `2`, `3`) and a clear directional arrow.
- **Play** starts or resumes from the paused position; **Pause** freezes mid-stroke cleanly; **Replay** resets and animates from Stroke 1.
- Changing speed (`Slow`, `Normal`, `Fast`) noticeably changes animation duration and works both before and during playback.
- Switching away from Study Mode or selecting another character cleanly stops active animation timers/frames.

**Testing Instructions**
1. Open Study Mode for `あ` and watch the full 3-stroke animation; compare stroke order and directions side-by-side against `wikipedia-hiragana-chart.png`.
2. Click **Pause** halfway through Stroke 2, verify it freezes cleanly, then click **Play** to confirm it resumes smoothly.
3. Click **Replay** and verify it restarts cleanly from Stroke 1.
4. Switch speed to **Slow** and **Fast** and confirm visible speed change.
5. Check console for zero errors and verify controls fit cleanly on mobile (375px).

---

## Story 7: Original Mnemonic Illustration and Explanation for `あ`

**User Story**  
As a student, I want an original, friendly dentist mnemonic illustration that visibly integrates the shape of `あ` alongside a short memorable explanation, so that I immediately connect the shape of `あ` with the `/a/` sound.

**Implementation Tasks**
- Create an original, friendly SVG illustration (`assets/images/a.svg`) depicting a character at the dentist opening their mouth wide to say "Ahh", with the strokes of `あ` clearly highlighted and integrated into the illustration (do not copy copyrighted artwork from reference PDFs).
- Wire `illustrationSrc`, `illustrationAlt`, and `mnemonic` (`"Open your mouth and say 'Ahh,' says the dentist."`) for `あ` in `HIRAGANA_DATA`.
- Display the illustration and formatted mnemonic explanation in Study Mode (and optional thumbnail on the `あ` card in Browse Mode).

**Acceptance Criteria**
- `assets/images/a.svg` is 100% original artwork (not extracted or traced from copyrighted reference PDFs).
- The shape of `あ` is immediately recognizable within the dentist illustration.
- The explanation text (`"Open your mouth and say 'Ahh,' says the dentist."`) clearly links the character shape, illustration, and `/a/` sound.
- Image has descriptive `alt` text and scales crisply on desktop, tablet, and mobile without distortion.

**Testing Instructions**
1. Open Study Mode for `あ` and inspect the illustration and explanation together.
2. Verify the `あ` glyph shape is unmistakably integrated into the dentist scene.
3. Verify the Browse Mode card for `あ` displays cleanly (with thumbnail if enabled).
4. Inspect on desktop and mobile viewports to confirm crisp rendering and zero broken asset links.

---

## Story 8: End-to-End Verification Milestone for `あ`

**User Story**  
As a Japanese instructor, I want all five learning components for `あ` verified together as a polished reference template, so that we can confidently replicate the exact same quality across the remaining 45 hiragana.

**Implementation Tasks**
- Review all five components on the `あ` learning page together (Hiragana & Romaji header, Pronunciation playback, 3-stroke SVG animation with controls/speed, Original dentist illustration, Mnemonic explanation).
- Fix any layout, visual hierarchy, contrast, keyboard focus, or animation polish issues discovered during full-page verification.
- Confirm `HIRAGANA_DATA` schema and helper functions require zero character-specific hardcoding for `あ` so scaling to the other 45 characters is purely data- and asset-driven.

**Acceptance Criteria**
- All five components for `あ` work seamlessly together with zero console warnings or errors.
- No `あ`-specific hardcoded logic exists in the renderer, audio player, or stroke animator (everything reads from `HIRAGANA_DATA`).
- Desktop (1280×800), tablet (768×1024), and mobile (375×812) views all look cohesive and polished.
- Instructor/user approves the `あ` template before scaling to Story 9.

**Testing Instructions**
1. Start in Browse Mode → click `あ` → trigger pronunciation → play/pause/replay/adjust speed on stroke animation → review illustration and explanation → return to Browse Mode.
2. Repeat the full flow using keyboard navigation only.
3. Verify desktop, tablet, and mobile layouts and confirm zero console errors.

---

## Story 9: Extend Content, Stroke Animations, Illustrations, and Mnemonics to Remaining 45 Hiragana

**User Story**  
As a student, I want every one of the 46 basic hiragana to have verified stroke-order animations, consistent original mnemonic illustrations, clear explanations, and working pronunciation, so that I can learn the entire basic syllabary.

**Implementation Tasks**
- Extend `HIRAGANA_DATA` row by row (recommended in reviewable batches: `あ–お`, `か–こ`, `さ–そ`, `た–と`, `な–の`, `は–ほ`, `ま–も`, `や–よ`, `ら–ろ`, `わ・を・ん`):
  - Verify every character's stroke count, stroke order, and directional arrows against `wikipedia-hiragana-chart.png` and `mamanoyume-hiragana-chart.jpg`.
  - Author smooth SVG stroke path data, stroke number positions, and arrow coordinates for all remaining 45 characters.
  - Create original, stylistically consistent mnemonic illustrations in `assets/images/<id>.svg` where each hiragana's shape is clearly woven into the scene.
  - Write concise, memorable beginner-friendly English mnemonic explanations connecting shape, sound, and illustration.

**Acceptance Criteria**
- All 46 basic hiragana have verified stroke-order SVG animations matching `wikipedia-hiragana-chart.png` and `mamanoyume-hiragana-chart.jpg`.
- All 46 characters have original, consistent-style illustrations in `assets/images/` with no copyrighted reference images reused.
- All 46 characters have accurate pronunciation playback, romaji, stroke counts, and mnemonic explanations.
- Every character loads cleanly in Study Mode with zero broken images or console errors.

**Testing Instructions**
1. Spot-check and systematically step through all 46 characters using the `Next` button in Study Mode.
2. Verify stroke count, stroke order, and arrows on complex/commonly confused characters (`き`, `さ`, `ち`, `ぬ`, `ね`, `め`, `ほ`, `ま`, `む`, `ふ`, `を`).
3. Confirm every illustration loads properly and visibly integrates the character shape.

---

## Story 10: Practice Mode Quizzes

**User Story**  
As a student, I want an interactive Practice Mode where I can quiz myself both ways (hiragana → romaji and romaji → hiragana) with immediate feedback, so that I can actively test and reinforce my recall.

**Implementation Tasks**
- Build the Practice Mode UI in `#view-practice` with quiz mode selector:
  - **Hiragana → Romaji** (show kana, choose 1 of 4 romaji answers)
  - **Romaji → Hiragana** (show romaji, choose 1 of 4 hiragana answers)
  - **Mixed Mode** (alternates both directions)
- Optionally allow filtering by row(s) or practicing all 46 characters, plus a pronunciation audio replay button on answers.
- Display immediate visual and textual feedback on selection (highlight correct/incorrect choice, show the character's mnemonic hint on mistakes, and display session score/streak).
- Provide a "Next Question" button and end-of-round summary with "Practice Again".

**Acceptance Criteria**
- Both quiz directions (`kana → romaji` and `romaji → kana`) generate valid questions with 1 correct answer and 3 distinct distractors.
- Selecting an answer gives immediate visual + textual feedback and prevents double-scoring the same question.
- Incorrect answers reveal the correct answer and short mnemonic tip to reinforce learning.
- Score/progress counter updates accurately throughout a session and resets cleanly on restart.

**Testing Instructions**
1. Switch to Practice Mode and complete a 5-question round in `Hiragana → Romaji` mode.
2. Deliberately choose at least one wrong answer; verify the correct option is highlighted, the wrong choice is marked, and feedback text appears.
3. Switch to `Romaji → Hiragana` mode and complete another round.
4. Confirm keyboard accessibility and clean mobile layout (375px).

---

## Story 11: Progress Tracking with `localStorage`

**User Story**  
As a student, I want the website to remember which hiragana I have studied and mastered across browser sessions without needing an account, so that I can track my progress over time.

**Implementation Tasks**
- Implement a `ProgressStore` module using `window.localStorage` under key `hiraganaMnemonicsProgress` (with safe `try/catch` handling for private browsing or corrupted data).
- Track per-character status (`unstudied`, `studied`, `mastered`):
  - Automatically mark a character `studied` when opened/interacted with in Study Mode (or let students toggle status explicitly).
  - Provide a "Mark as Mastered" toggle button in Study Mode (and optionally promote/track quiz mastery).
- Display subtle studied/mastered badges on cards in Browse Mode and a summary progress bar (e.g., `12 / 46 Studied · 5 / 46 Mastered`).
- Provide a confirmed "Reset Progress" option so students or shared classroom devices can start fresh.

**Acceptance Criteria**
- Studied and mastered states persist after reloading the browser tab.
- Browse Mode cards and the progress summary bar immediately reflect status changes made in Study Mode.
- Corrupted or unavailable `localStorage` never crashes the application.
- "Reset Progress" asks for confirmation and cleanly clears saved progress when confirmed.

**Testing Instructions**
1. Open `あ` in Study Mode and click "Mark as Mastered".
2. Return to Browse Mode and verify the `あ` card shows the mastered indicator and summary count increments.
3. Reload the browser page and verify the mastered status and count persist.
4. Test "Reset Progress" (both Cancel and Confirm) and verify state updates cleanly.

---

## Story 12: Accessibility, Mobile Responsiveness, and Visual Polish Pass

**User Story**  
As any student or instructor using desktop, tablet, mobile, keyboard, or assistive technology, I want a refined, accessible, and responsive experience across every view, so that nothing gets in the way of learning hiragana.

**Implementation Tasks**
- Audit semantic HTML landmarks, heading hierarchy (`h1` → `h2` → `h3`), button semantics, `aria-label`s, `aria-live` feedback regions (quiz results, audio notices), and `prefers-reduced-motion` support.
- Verify WCAG AA color contrast for all text, badges, quiz feedback states, and interactive controls.
- Refine responsive breakpoints, spacing, touch targets (≥ 44×44px), and subtle micro-animations across Browse, Study, and Practice views.
- Confirm clean print/offline behavior and ensure zero console errors or warnings across all workflows.

**Acceptance Criteria**
- Complete keyboard-only navigation works across Browse, Study, Stroke Controls, Audio, Progress toggles, and Practice Mode with clear visible focus rings.
- All text and controls meet accessible contrast standards.
- No horizontal overflow, overlapping controls, or cramped tap targets exist at 375px, 768px, or 1280px+ widths.
- Users with `prefers-reduced-motion: reduce` experience reduced decorative transitions while stroke-order demonstrations remain functional and clear.

**Testing Instructions**
1. Navigate the entire app using only `Tab`, `Shift+Tab`, `Enter`, `Space`, and arrow/escape controls where applicable.
2. Inspect all three views (Browse, Study, Practice) at 375×812, 768×1024, and 1440×900 viewports.
3. Enable `prefers-reduced-motion` in DevTools and verify transitions respect the preference.
4. Check DevTools Console and Network panels for zero errors and zero broken asset requests.
