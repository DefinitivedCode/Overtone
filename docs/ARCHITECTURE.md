# How it works

## Principles

- **Local-first.** Songs, progress, corrections and settings live in IndexedDB on your device.
- **Offline-first.** After the first visit the app shell works with no network. Language data is downloaded once (from the same site) and then used offline.
- **No backend.** It is a folder of static files. Free to host anywhere.
- **Honest about accuracy.** Pronunciation comes from established open libraries and dictionaries. Uncertain readings are marked, and anything can be corrected. See [Known limitations](KNOWN_LIMITATIONS.md).

## Main parts

- **Language engine** (`src/engine`): runs in a Web Worker. Korean uses its own rule-based romaniser; Japanese uses Lindera/IPADIC (WASM) with Hepburn and furigana alignment; Mandarin uses pinyin-pro and a CC-CEDICT max-match segmenter; Cantonese uses to-jyutping with CC-Canto.
- **Language packs** (`scripts/packs`): dictionaries are built from pinned, checksummed upstream sources into versioned files that install into IndexedDB in blocks.
- **Corrections** are a render-time overlay, so editing never re-runs analysis and Learn, Karaoke and Clean update together.
- **PWA**: a small generated service worker precaches the shell (about 1.6 MiB) and serves packs cache-first.

Architecture decisions, with measurements, are in [`docs/adr`](adr). The original plan is in [`planning/`](../planning/README.md).
