# Changelog

All notable changes to the `reading-card` web application are documented in this file.

## 2026-12-16 (`commit ba799a5`)

### Added
- **Notes Library (`readingNotes`)**:
  - Added a **Save to Notes Library** button to persist the current excerpt, personal note, book title, author, and timestamp into `localStorage` under `readingNotes`, isolated from editor draft and recent-book storage.
  - Added a dedicated **Notes Library** view displaying all saved entries in reverse-chronological order with excerpt, reflection, book title, author, and creation date.
  - Added click-to-load support to populate any saved note back into the card editor for further editing or PNG export.
  - Added two-step confirmation before deleting individual notes.
  - Added real-time keyword search across excerpts, personal reflections, book titles, and authors.
  - Added book title filtering and a grouped-by-book view mode.
  - Added one-click export of all saved notes as a formatted Markdown (`.md`) file, plus full JSON backup export and import.

## 2026-12-14

### Added
- **Custom PWA Icon**: Designed and embedded a dynamically rendered warm wood-grain and golden double-quote app icon for iOS and Android home screens.
- **WeChat Reading Smart Paste**: Added automatic parsing for copied excerpts and exported notes from WeChat Reading (微信读书), splitting quote body, personal notes, book title, and author into their respective fields.
- **Recent Books & Quick Clear**: Added recent book title/author quick-select tags and a **Clear Body** (`清正文`) button that clears only the excerpt and reflection while keeping current book metadata intact.
- **Interactive OCR Cropper**: Added a pre-OCR `<canvas>` crop modal so users can isolate text paragraphs and exclude book illustrations or borders.

### Changed
- **Editable Live Preview**: Made the top card preview directly editable and bi-directionally synced with the excerpt `<textarea>`.
- **OCR Accuracy & Language Isolation**: Replaced mixed-script recognition with selectable single-language modes (**中文** `chi_sim`, **English** `eng`, **Nederlands** `nld`), added local adaptive paper-texture thresholding to eliminate background grain noise, and introduced word-level confidence filtering.
- **Unified Mobile Picker UX**: Consolidated image input into a single button that triggers the native multi-option menu on iOS and a dedicated Camera / Photo Library action sheet on Android.
- **Clean Initial State**: Removed pre-filled placeholder text from form inputs on startup so OCR results populate cleanly without leftover sample text.

## 2026-12-13

### Added
- **Initial Release**:
  - Built the single-file `index.html` reading excerpt card maker optimized for mobile browsers.
  - Implemented live card preview with three color themes (White, Light Wood, Walnut), Serif/Sans-serif font toggles, and Small/Medium/Large font sizes.
  - Implemented high-resolution PNG card rendering and download via HTML5 `<canvas>`.
  - Integrated initial client-side Tesseract.js photo OCR and deployed via GitHub Pages.
