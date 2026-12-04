<p align="center">
  <img src="docs/images/00-logo.png" alt="Tiyuk logo" width="360">
</p>

# Tiyuk · תיוק

**A private document scanner for Android that turns paper into searchable files and keeps every page on the phone: no account, no ads, no server.**

[עברית](README.he.md) · Showcase only: the source code is private.

| Layer | Stack |
|---|---|
| App | Kotlin, Jetpack Compose (Material 3), Android 8.0+ |
| Scanning | Google ML Kit Document Scanner, CameraX (voice assist) |
| Text recognition | Tesseract 4 on the device (Hebrew + English bundled; Arabic, Spanish, Russian as optional downloads) |
| Orientation | Upright / upside-down / sideways detection from OCR confidence and word shape |
| PDF | PdfBox-Android: searchable PDF with a hidden text layer, merge, split, password protection |
| Language | ML Kit on-device translation, Android text-to-speech |
| Storage | SQLite + app-private files; encrypted backup (AES-256-GCM) |
| Backup | Optional Google Drive backup, `drive.appdata` scope only |
| UI languages | Hebrew, English, Arabic, Spanish, Russian (right-to-left for Hebrew and Arabic) |
| Quality | Unit tests, instrumented tests and screenshot runs on an emulator in GitHub Actions |

## Features
- **Scan** many pages in a row with edge detection, crop and clean-up; pages that were photographed upside down or sideways are turned the right way automatically, with a manual rotate button as a fallback.
- **Search every word in every document** at once, with match counts, highlighted snippets and a jump to the right page. Hebrew prefixes are found too.
- **Share into the app**: a PDF or photo from mail, WhatsApp or Files is saved into a chosen folder. A PDF keeps its original file; its text layer is used when it can be trusted, otherwise the pages are read with OCR.
- **Send to the accountant**: pick a month, document types or hand-pick, and send one merged PDF or a ZIP with a contents list from the user's own mail. An estimated receipts total is shown for overview.
- **Reminders**: an expiry date on a warranty or licence, a week's notice, and a monthly "did you scan all the receipts?" reminder.
- **Translate** a document on the device and hear the translation read aloud.
- **Merge, split by page range, sign, fill forms, redact**, export to PDF, Word and Excel.
- **Vault and locked folders** behind fingerprint, face or screen lock, with a one-time recovery code.
- **Studio**: a photo editor for scans and images (filters, curves, masks, background removal, text and logo).
- **Voice assist** (optional): spoken aiming guidance and voice commands.

## Walkthrough
| | |
|---|---|
| <img src="docs/images/07-home.png" width="260" alt="Home screen"> | **Home.** One search box for every document, quick actions for merging and for the accountant, and the scan button. The UI follows the phone's language (Hebrew shown). |
| <img src="docs/images/01-search-all-documents.png" width="260" alt="Search across documents"> | **Search across all documents.** Each result shows how many times the word appears, a highlighted snippet and the page it's on. |
| <img src="docs/images/04-jump-to-page.png" width="260" alt="Jump to page"> | **Jump to the match.** Opening a result goes straight to the page, with the word highlighted. |
| <img src="docs/images/02-document.png" width="260" alt="Scanned document"> | **A scanned page.** Rotate, sign, fill or redact; translate from the top bar; send or print. (Sample data.) |
| <img src="docs/images/03-recognised-text.png" width="260" alt="Recognised text"> | **Recognised text.** Read aloud, copy, fix the text, or translate it on the device. |
| <img src="docs/images/05-folders.png" width="260" alt="Folders"> | **Folders.** Automatic folders by document type plus the user's own tags; any of them can be locked. |
| <img src="docs/images/06-studio.png" width="260" alt="Studio editor"> | **Studio.** A photo editor for scans and images, with light, colour, filters, masks and export. |


## Architecture
```mermaid
flowchart LR
    Scan[Scanner / Share / Camera] --> Pages[Page images]
    Pages --> Orient[Orientation check]
    Orient --> OCR[Tesseract OCR on device]
    OCR --> DB[(SQLite: text + metadata)]
    OCR --> PDF[Searchable PDF]
    DB --> Search[Search across all documents]
    DB --> Extract[Phones, dates, totals, categories]
    PDF --> Send[Share via the user's own apps]
    DB --> Backup[Encrypted backup file]
    Backup -->|optional, drive.appdata| Drive[(User's Google Drive, hidden app folder)]
```

## Privacy & Security
- **On-device processing.** Scanning, text recognition, search, extraction and translation run on the phone. Documents are not sent to any server; the app has none.
- **No account, no ads, no analytics SDK.** Google ML Kit components may send Google technical diagnostics under Google's terms, never document content. Otherwise the only network use is downloading language models (translation, optional recognition languages) and, if the user turns it on, the Drive backup.
- **Verified downloads.** Optional recognition-language files are checked against a fixed SHA-256 before they are loaded.
- **Encrypted backups.** Manual and Drive backups are the same file: AES-256-GCM, key derived from the user's password with PBKDF2-SHA256 (200,000 rounds), sealed in 1 MB chunks so a cut or reordered file is rejected. The password never leaves the phone.
- **Least-privilege Drive access.** Only the `drive.appdata` scope is requested: the app cannot see or change any other file in the user's Drive.
- **Vault and locked folders.** Hidden from lists, search, exports and auto-save; screenshots and the recent-apps preview are blocked while open (`FLAG_SECURE`); notifications don't name locked documents. A recovery code is shown once and only its salted PBKDF2 hash is stored.
- **Sharing is always the user's action**, through the user's own apps and accounts.

## Links
- Website: https://siteflys.com/tiyuk/
- Privacy policy: https://siteflys.com/tiyuk/privacy/
- Contact: siteflys@gmail.com

Built with Claude Code.

---
© Siteflys. All rights reserved. This repository is a showcase; the application's source code is not included.
