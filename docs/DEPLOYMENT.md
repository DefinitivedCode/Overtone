# Deployment

The build is static. `npm run build` also writes `dist/_headers` (strict CSP, `nosniff`, immutable caching for hashed assets and versioned packs) for Cloudflare Pages and Netlify.

```bash
npm run packs && npm run build
npx wrangler pages deploy dist --project-name overtone    # Cloudflare Pages
```

For GitHub Pages use a base path: `VITE_BASE=/<repo>/ npm run build`, then publish `dist/`. Build locally rather than on a build server, because the packs download large source files.

Do not deploy a `dist/` that lacks `packs/`, because language downloads would 404. The release checklist is in [RELEASE.md](RELEASE.md).
