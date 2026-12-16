# Reading Card (`reading-card`)

A lightweight, mobile-first single-file web application for creating minimalist reading excerpt cards and managing a local library of book notes. Built with zero build steps and designed to run as an installable Progressive Web App (PWA) on iOS and Android.

## Features

- **Card Maker & PNG Export**: Real-time editable card preview with three color themes (White, Light Wood, Walnut), typography controls (Serif / Sans-serif and Small / Medium / Large text sizes), optional personal reflection notes, book title/author attribution, and high-resolution PNG image export.
- **Multi-Language Photo OCR**: Client-side optical character recognition supporting **Chinese**, **English**, and **Dutch (Nederlands)**. Includes an interactive crop frame and local paper-shadow/texture cleanup before recognition.
- **WeChat Reading Smart Paste**: Parses copied excerpts and exported notes from WeChat Reading (微信读书), automatically separating quote text, personal reflections, book title, and author.
- **Notes Library**: Local storage (`readingNotes`) for archiving reading excerpts with reverse-chronological listing, keyword search, book title filtering and grouping, one-tap reload back into the card editor, two-step deletion confirmation, Markdown (`.md`) export, and JSON backup export/import.
- **Mobile PWA Support**: Installable directly to iOS and Android home screens as a standalone full-screen app with a custom wood-grain and double-quote icon.

## Usage

1. **Input Excerpt**:
   - Type or paste directly into the live preview card or the **Excerpt** input box.
   - Tap **Smart Paste** to automatically split copied WeChat Reading text into excerpt, note, book title, and author.
   - Tap **Camera / Photo Library** to capture or select a book page, drag the crop box over the target paragraph, choose the language (**中文** / **English** / **Nederlands**), and run local OCR.
2. **Customize & Export Card**:
   - Select the card theme, font style, and font size.
   - Tap **Generate PNG Card** to render and save the high-resolution image to your device.
3. **Save & Manage Notes**:
   - Tap **Save to Notes Library** to store the current excerpt, reflection, book title, author, and date locally.
   - Switch to the **Notes Library** view to search by keyword, filter or group entries by book title, tap an entry to load it back into the card editor, or export/import backups (`.md` or `.json`).
4. **Install on Mobile**:
   - Open the live URL in **Safari** (iOS) or **Chrome** (Android), tap **Share** (or the browser menu), and select **Add to Home Screen**.

## Deployment

This project consists of a single static `index.html` file at the repository root and requires no build pipeline. It supports automatic dual deployment from the same GitHub repository:

### GitHub Pages
1. Push `index.html` to the `main` branch of a public GitHub repository.
2. Open **Settings → Pages** in the repository.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select branch **`main`** and folder **`/ (root)`**, and click **Save**.

### Cloudflare Pages
1. Log in to the Cloudflare Dashboard and go to **Workers & Pages → Create → Pages → Connect to Git**.
2. Select the same GitHub repository and choose the `main` branch.
3. Leave **Build command** empty and set **Build output directory** to `/`.
4. Save and deploy. Every subsequent commit pushed to `main` automatically triggers deployments on both GitHub Pages and Cloudflare Pages.

## Data & Privacy

- **100% Local Storage**: All saved notes (`readingNotes`), active editor drafts, recent book tags, and OCR language preferences are stored strictly in your browser's `localStorage`.
- **No Server Uploads**: Photo OCR runs entirely on-device inside the browser via WebAssembly. Neither book photos nor reading notes are transmitted to external servers.
- **Backups**: Because browser storage can be cleared by OS cleanup or browser resets, periodically use **Export JSON** or **Export Markdown** in the Notes Library to back up your data.

## Roadmap

We are continuously planning new features to improve the Reading Card experience, including share-size presets, expanded themes, and onboarding improvements. These are planned features and are not yet available in the current version. For a detailed breakdown of our upcoming phases and tasks, please see the [full roadmap](docs/ROADMAP.md).
