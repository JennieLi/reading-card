# Architecture Overview

`reading-card` is a zero-build, single-page static web application contained entirely within `index.html`. All UI rendering, image preprocessing, optical character recognition (OCR), PNG generation, and data persistence execute client-side in the browser.

## Single-File `index.html` Structure

- **`<head>`**:
  - Mobile viewport configuration and iOS/Android standalone PWA meta tags (`apple-mobile-web-app-capable`, `apple-mobile-web-app-status-bar-style`).
  - Tailwind CSS via CDN plus an inline `<style>` block for mobile safe-area padding (`env(safe-area-inset-*)`), theme controls, cropper overlay, and Notes Library cards.
  - Dynamic PWA bootstrapper that renders the custom wood-grain & double-quote app icon onto an offscreen `<canvas>` and injects `apple-touch-icon` and `manifest` data URLs at runtime—eliminating external icon asset files.
- **`<body>` Views & Overlays**:
  - **Header Bar**: Displays app title, quick actions (Refresh, Clear Body, Clear All), and the **Notes Library** entry with a count badge.
  - **Card Editor View**:
    - Bi-directionally synced live preview card (`contenteditable` quote area paired with the form `<textarea>`).
    - Theme, font family (Serif / Sans-serif), and font size selectors.
    - **Smart Paste** and **Camera / Photo Library** triggers plus OCR language selector (**中文** / **English** / **Nederlands**).
    - Metadata inputs (Personal Reflection, Book Title, Author) with one-tap recent book chips.
    - **Save to Notes Library** button and **Generate PNG Card** output preview.
  - **Notes Library View**:
    - Keyword search bar (matches excerpt, personal note, book title, and author).
    - Book title filter and chronological vs. grouped-by-book display toggle.
    - Bulk export/import controls (**Export Markdown**, **Export JSON**, **Import JSON**).
    - Interactive note list supporting click-to-load into the Card Editor and two-step delete confirmation.
  - **Modals**:
    - Android image source bottom sheet separating direct camera capture (`capture="environment"`) from photo gallery selection.
    - Interactive crop modal for isolating target text blocks before OCR.
- **`<script>`**:
  - Organized into functional modules: state & `localStorage` persistence, WeChat Reading text parser, image cropper & adaptive thresholding pipeline, Tesseract.js worker manager, high-DPI PNG card renderer, and Notes Library CRUD/search/backup handlers.

## `localStorage` Keys & Purposes

Data is partitioned across separate keys so clearing the editor or resetting drafts never affects archived notes:

| Key / Storage Slot | Purpose |
| :--- | :--- |
| `readingNotes` | Stores the JSON array of saved Notes Library entries (`id`, `quote`, `note`, `title`, `author`, `createdAt`). Read/written exclusively by Notes Library actions (Save, Delete, JSON Import). |
| Editor Draft Storage | Persists the active workspace state (current excerpt, personal note, book title, author, theme, font family, and font size) across page reloads. |
| Recent Books Storage | Stores a deduplicated list of recently used book title and author pairs for quick one-tap filling. |
| OCR Language Preference | Persists the last selected OCR language (`chi_sim`, `eng`, or `nld`) across sessions. |

## Client-Side OCR Pipeline (Tesseract.js)

1. **Platform-Aware Image Input**: On iOS, a standard file input triggers the native OS sheet (Photo Library, Take Photo, Browse). On Android, tapping the button opens a custom action sheet offering explicit **Camera** (`capture="environment"`) and **Photo Library** options.
2. **Interactive Cropping**: Selected images are loaded via object URLs, allowing users to frame only the text paragraph and exclude illustrations or page edges.
3. **Image Preprocessing**: The cropped region is upscaled if needed and processed with local adaptive background thresholding to normalize uneven page lighting and suppress paper-fiber texture noise.
4. **Isolated Language Recognition & Filtering**: Tesseract.js loads single-language trained models (`chi_sim`, `eng`, or `nld`) rather than mixed-script bundles to prevent cross-language character hallucinations, followed by word-level confidence filtering to strip stray symbol artifacts.

## External CDN Dependencies

- **Tailwind CSS (`cdn.tailwindcss.com`)**: Utility CSS framework loaded from CDN.
- **Google Fonts (`fonts.googleapis.com` / `fonts.gstatic.com`, with system fallbacks)**: Loads `Noto Serif SC` and `Noto Sans SC` alongside local system serif/sans-serif font stacks.
- **Tesseract.js (`cdn.jsdelivr.net`)**: Core OCR library, worker script, and WebAssembly engine loaded from jsDelivr CDN, on demand.
- **Tesseract Language Data (`cdn.jsdelivr.net` / Tesseract `tessdata`)**: On-demand `.traineddata` files for Simplified Chinese (`chi_sim`), English (`eng`), and Dutch (`nld`), cached automatically in browser storage after first use.
- **Native Browser APIs**: High-resolution PNG card export, image cropping/thresholding, Clipboard Smart Paste, file downloads (`Blob`), and PWA manifest/icon generation use native HTML5/CSS3/Web APIs.
