# Development

Requires Node.js 22+ and npm. The quick start is in the [README](../README.md#getting-started).

## Scripts

| Script                  | What it does                                                                                    |
| ----------------------- | ----------------------------------------------------------------------------------------------- |
| `npm run dev`           | development server at http://localhost:5173                                                     |
| `npm run packs`         | builds the language packs into `public/packs` (the first run downloads about 240 MB of sources) |
| `npm run verify`        | packs, lint, typecheck, unit tests, production build, Playwright (WebKit + Chromium)            |
| `npm run test:ling`     | linguistic accuracy and dictionary coverage suites                                              |
| `npm run brand`         | regenerate icons, splash screens and the banner from `brand/*.svg`                              |
| `npm run licences`      | regenerate the About & licences data                                                            |
| `npm run review-sheets` | regenerate the fluent-speaker review sheets in [`docs/review`](review/README.md)                |

Install the browsers for the end-to-end tests once with `npx playwright install chromium webkit`.

Before opening a pull request, see [CONTRIBUTING.md](../CONTRIBUTING.md).
