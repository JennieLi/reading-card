# Reading Card Roadmap

This document outlines the planned feature development for the Reading Card app, organized by priority phases.

## Phase 1 — Shareable cards (P0)

Focus: Enhancing export capabilities and visual customization for sharing.

### RC-101: Share-size presets

- **Priority/Phase:** Phase 1 (P0)
- **Purpose:** Provide specific aspect ratios (Classic, Xiaohongshu 3:4, Square 1:1, Story 9:16) for different sharing platforms.
- **Acceptance Criteria:**
  - Preview aspect ratio and exported PNG dimensions follow the chosen preset.
  - Long text does not overflow the card boundaries.
  - The user's choice persists in the editor draft.
  - Each preset exports a PNG with the correct aspect ratio.
  - Existing themes, fonts, and the notes library remain unaffected.

### RC-102: Theme pack

- **Priority/Phase:** Phase 1 (P0)
- **Purpose:** Expand the visual themes from 3 to ~8 curated options (e.g., Night, Paper, Sage, Blush, Ink) and allow photo backgrounds.
- **Acceptance Criteria:**
  - Includes ~8 curated themes with checked text contrast.
  - Supports optional user photo backgrounds with blur and overlay effects.
  - Quote, reflection, and attribution remain readable in both preview and exported PNG in every theme.

### RC-103: Optional credit footer

- **Priority/Phase:** Phase 1 (P0)
- **Purpose:** Add a toggleable "Made with Reading Card" line to exported cards.
- **Acceptance Criteria:**
  - The footer is toggleable and defaults to off.
  - Appears only when enabled, in both preview and PNG.
  - Never overlaps the main card content.

## Phase 2 — First-run experience

Focus: Onboarding new users and providing immediate value.

### RC-201: Sample-card onboarding

- **Priority/Phase:** Phase 2
- **Purpose:** Show a ready-made sample card on the first visit to demonstrate the app's capabilities.
- **Acceptance Criteria:**
  - First visit displays a sample card with a one-tap option to try themes/sizes.
  - Provides a clear path to replace sample text with the user's own text.
  - Includes a 3-step hint (paste/photo -> style -> save/share).
  - The sample never overwrites a real draft or saved notes.

### RC-202: Reflection prompts

- **Priority/Phase:** Phase 2
- **Purpose:** Provide optional prompt chips (e.g., "Why did this line move you?") to help users start writing reflections.
- **Acceptance Criteria:**
  - Tapping a chip inserts the starter text into the reflection field.
  - The user can freely edit or remove the inserted text.
  - Operates without AI or network calls.

### RC-203: Landing value line

- **Priority/Phase:** Phase 2
- **Purpose:** Communicate the app's privacy and ease of use with a clear one-liner.
- **Acceptance Criteria:**
  - The one-liner ("No sign-up, photos and notes stay on device, OCR runs locally") is visible on first run and in the README.
  - The text does not overstate current features.

## Phase 3 — Return & revisit

Focus: Encouraging users to revisit their saved notes and create collections.

### RC-301: Daily revisit

- **Priority/Phase:** Phase 3
- **Purpose:** Gently surface one saved note upon opening the app to encourage reflection.
- **Acceptance Criteria:**
  - Surfaces a random note or a "same-date-last-year" note.
  - The prompt is dismissible and does not include streaks.
  - Requires at least 1 saved note to function.
  - Never blocks the editing workflow.

### RC-302: Monthly/yearly reading poster

- **Priority/Phase:** Phase 3
- **Purpose:** Aggregate saved notes into a shareable summary poster.
- **Acceptance Criteria:**
  - Aggregates data such as books count, excerpts count, top books, and favourite lines.
  - Generates a poster from existing saved notes.
  - Exports as a readable PNG.

### RC-303: Mood tags & collections

- **Priority/Phase:** Phase 3
- **Purpose:** Allow users to organize notes with optional tags and export collections.
- **Acceptance Criteria:**
  - Users can add optional tags to notes and filter the library by tag.
  - Users can export a book/tag collection as a long image or Markdown file.
  - Backward-compatible with existing `readingNotes` data and JSON backups; old notes/backups still load correctly.

## Phase 4 — Input & library polish

Focus: Improving data entry and library management.

### RC-401: Book-cover lookup

- **Priority/Phase:** Phase 4
- **Purpose:** Fetch book covers via a free public API (Open Library / Google Books) for a bookshelf view.
- **Acceptance Criteria:**
  - Covers load when available via the API.
  - The feature is optional; the app works fully offline or without the lookup.
  - No user data is sent beyond the typed search query.

### RC-402: OCR sentence picker + cleanup

- **Priority/Phase:** Phase 4
- **Purpose:** Improve OCR results by allowing sentence selection and removing clutter.
- **Acceptance Criteria:**
  - Splits OCR results into individual sentences for tap-to-select functionality.
  - Automatically strips obvious page headers, footers, and page numbers.

### RC-403: More smart-paste sources + share-in

- **Priority/Phase:** Phase 4
- **Purpose:** Support pasting from Kindle/Apple Books and sharing directly into the app.
- **Acceptance Criteria:**
  - Pasted Kindle/Apple Books excerpts correctly parse the quote, book, and author where present.
  - Android Web Share Target works for share-in functionality.
  - An iOS Shortcut guide is documented.

## Out of scope for now

The following features are not planned for the current roadmap:

- Accounts / User registration
- Community / Social feed
- AI chat / AI summaries
- Complex folders
