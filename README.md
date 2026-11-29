<div align="center">

<picture>
  <img src="brand/banner.svg" alt="Overtone: Read it. Say it. Sing it." width="100%">
</picture>

<br>
<br>

![Status](https://img.shields.io/badge/status-pre--release-0F6E56?style=flat-square&labelColor=2C2C2A)
[![License](https://img.shields.io/badge/license-MIT-0F6E56?style=flat-square&labelColor=2C2C2A)](LICENSE)
![Stack](https://img.shields.io/badge/stack-TypeScript%20%C2%B7%20React-0F6E56?style=flat-square&labelColor=2C2C2A)
![Hosted on](https://img.shields.io/badge/hosted%20on-Cloudflare-0F6E56?style=flat-square&labelColor=2C2C2A)

**Learn the songs you love: read the lyrics, understand every word, and sing along.** A local-first lyrics learner for Korean, Japanese, Mandarin and Cantonese.

[Getting started](#getting-started) · [Documentation](#documentation)

</div>

## Getting started

Requires Node.js 22+ and npm.

```bash
git clone https://github.com/DefinitivedCode/Overtone.git
cd Overtone
npm ci
npm run packs   # builds the language packs into public/packs (first run downloads ~240 MB of sources)
npm run dev
```

Open http://localhost:5173. To use it on a phone, deploy the static build (see [Deployment](docs/DEPLOYMENT.md)) and install it as described under [Install it](#install-it).

## Usage

Singing along in a language you are still learning is slow: you hunt for a romanisation, paste words into a dictionary, and lose your place. Overtone puts all of it on one screen. Paste the lyrics (or pull them from the free LRCLIB database), and every word gets its pronunciation, its meaning on a tap, and a progress check you can tick off line by line.

It is designed first for the **iPhone Home Screen**, works **offline** once installed (checked on a real iPhone, including after the app is swiped away), needs **no account and no server of its own**, and keeps your lyrics and library on your device. What can leave the device is listed under **Private by design** below.

### Features

| | |
|---|---|
| **Learn** | Pronunciation above every word: furigana and romaji for Japanese, pinyin for Mandarin, Jyutping for Cantonese, Revised Romanization for Korean. Mixed-language lines work, with English kept in the same reading row. Tick lines off as you learn them. |
| **Word meanings** | Tap any word for its dictionary form, part of speech and senses, from offline dictionaries (JMdict, CC-CEDICT, CC-Canto, Wiktionary, kengdic). Missing entries say so honestly instead of guessing. |
| **Corrections** | Reading wrong? Fix a reading, add your own meaning, split or merge words, or mark a word as English. Corrections survive lyric edits and show in every mode. |
| **Karaoke** | Big, clean romanised text to sing from. Korean can be split into syllables (`sa-rang-hae`), following real sound changes. Keeps the screen awake. |
| **Clean** | A plain, selectable layout, original or romanised. |
| **Your library** | Search by title, artist, lyrics or romanisation (`saranghae` finds 사랑해). Per-song progress, backups as one JSON file, and a recovery screen if a browser clears storage. |
| **Optional lyric search** | Search LRCLIB from inside the app. Pasting lyrics always works with no network. |
| **Romanised lyrics** | Paste romanised Korean or Japanese and review a suggested original-script version. With the Korean dictionary installed, Korean spellings are ordered so real words come first. Japanese starts as kana, and with the Japanese dictionary installed common kanji are offered as extra options (not for conjugated verbs, names or slang). Nothing changes until you accept. Mandarin and Cantonese are not supported. |
| **Private by design** | No analytics, no third-party scripts or fonts, a strict content security policy. Your songs, progress and settings never leave the device. The only network requests are to the app's own origin (the app itself and the language packs you choose to download; your host's ordinary request logs apply) and, **only when you use Search online**, to `lrclib.net`, which receives the title and artist you typed. |

### Screenshots

<div align="center">

| Learn | Karaoke | Word sheet |
| :---: | :---: | :---: |
| <img src="docs/screenshots/learn.png" width="230" alt="Learn mode with romanisation above Korean words"> | <img src="docs/screenshots/karaoke.png" width="230" alt="Karaoke mode with syllable-separated romanisation"> | <img src="docs/screenshots/word-sheet.png" width="230" alt="Word sheet with dictionary meanings"> |

| Library | Add song | Settings |
| :---: | :---: | :---: |
| <img src="docs/screenshots/library.png" width="230" alt="Library"> | <img src="docs/screenshots/add-song.png" width="230" alt="Add song sheet"> | <img src="docs/screenshots/settings.png" width="230" alt="Settings"> |

</div>

The practice text in the screenshots was written for this project; it is not a real song.

### Install it

Open your deployed copy in Safari on an iPhone, tap **Share → Add to Home Screen**, then launch it from the Home Screen. Do this before relying on it: an installed app gets its own storage and is much less likely to be cleared. It also works in Chrome and on the desktop.

**Back up your songs.** Settings → Backup & storage → Export backup saves one JSON file you can import on any device. Overtone reminds you after a week of unsaved changes.

## Limitations

- Every linguistic test fixture was written by the project author, **not reviewed by a fluent speaker**, so scores are consistency checks, not proof of native-level accuracy. Details in [`docs/LINGUISTIC_REPORT.md`](docs/LINGUISTIC_REPORT.md).
- Japanese gives one contextual reading per word; rare names and poetic readings may need correcting.
- Korean and Japanese are the most-tested languages. Mandarin has had only light manual testing, and Cantonese none beyond the automated fixtures.
- **Tested on a real iPhone** (2026-11-06, device and iOS version not recorded): cold launch in airplane mode after swiping the app away, the update prompt, sheet positioning, scroll position across modes and toggles, the Library sort menu, the animations, and the romanised-import review for Korean and Japanese all behaved correctly. Earlier testing found the sheet and scroll problems ([#1](https://github.com/DefinitivedCode/Overtone/issues/1), [#2](https://github.com/DefinitivedCode/Overtone/issues/2), [#5](https://github.com/DefinitivedCode/Overtone/issues/5)), now fixed. Most of the checklist is still unchecked, for example the install icon and splash, keyboard behaviour, VoiceOver, landscape and week-long storage persistence. See [`docs/IOS_VERIFICATION.md`](docs/IOS_VERIFICATION.md).
- Reviewing the readings with a fluent speaker is set up but not done: ready-made sheets are in [`docs/review`](docs/review/README.md).
- Full list: [`docs/KNOWN_LIMITATIONS.md`](docs/KNOWN_LIMITATIONS.md).

## Documentation

- **[How it works](docs/ARCHITECTURE.md)**: the principles, the language engine, language packs, the corrections overlay and the service worker.
- **[Architecture decisions](docs/adr)**: one record per design decision, with measurements.
- **[Development](docs/DEVELOPMENT.md)**: all scripts, the full verification run and end-to-end test setup.
- **[Deployment](docs/DEPLOYMENT.md)**: deploying the static build to Cloudflare Pages, Netlify or GitHub Pages.
- **[Release checklist](docs/RELEASE.md)**: automated gates, content checks and the manual iPhone test for v0.1.0.
- **[Known limitations](docs/KNOWN_LIMITATIONS.md)**: the full list of known limits and gaps.
- **[Linguistic report](docs/LINGUISTIC_REPORT.md)**: accuracy and dictionary coverage results per language.
- **[iPhone verification](docs/IOS_VERIFICATION.md)**: the real-device checklist and what has been verified so far.
- **[Fluent-speaker review](docs/review/README.md)**: ready-made review sheets for each language.
- **[Traceability](docs/TRACEABILITY.md)**: each acceptance criterion mapped to its test.
- **[Progress](docs/PROGRESS.md)**: the build log, milestone by milestone.
- **[Original plan](planning/README.md)**: the design system and implementation plan the project started from.
- **[Contributing](CONTRIBUTING.md)**: setting up, checks before a pull request, ground rules and reporting problems.

## Credits

- Made by [DefinitivedCode](https://github.com/DefinitivedCode) · [masonmau.com](https://masonmau.com)
- **Language data is not MIT.** The dictionaries downloaded by the app keep their own licences, and if you redistribute built packs, the ShareAlike terms apply to them. Attribution is shown in the app under **Settings → About & licences** (generated by `npm run licences`) and in `scripts/packs/sources.json`.
  - [JMdict](https://www.edrdg.org/): Japanese–English dictionary, by the Electronic Dictionary Research and Development Group, under CC BY-SA 4.0 (EDRDG licence).
  - [CC-CEDICT](https://www.mdbg.net/chinese/dictionary?page=cc-cedict): Chinese–English dictionary, community maintained and published by MDBG, under CC BY-SA 4.0.
  - [CC-Canto](https://cantonese.org): Cantonese dictionary and readings, by Pleco, under CC BY-SA 3.0.
  - [Wiktionary](https://en.wiktionary.org): Korean definitions by the English Wiktionary contributors, via [kaikki.org](https://kaikki.org), under CC BY-SA 4.0 and GFDL.
  - [kengdic](https://github.com/garfieldnate/kengdic): Korean–English dictionary, by Joe Speigle and contributors, maintained by Nathan Glenn, under CC BY-SA 3.0.
  - [Lindera](https://github.com/lindera/lindera) with IPADIC: the Japanese tokenizer, under MIT, with the dictionary under IPADIC terms.
- [Instrument Serif](https://github.com/Instrument/instrument-serif): the display typeface, by the Instrument Serif Project Authors, under the SIL Open Font License.
- [LRCLIB](https://lrclib.net): the free lyrics database used by the optional online search.
- **Lyrics** belong to their owners. Overtone ships none and stores only what you add or explicitly save from LRCLIB, for personal study.

## License

MIT. See [LICENSE](LICENSE).
