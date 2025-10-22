Note: Use Node.js 18+ and run all commands from the repository root.

## Develop locally
1. `npm install` – installs local dev tooling (zcli).
2. `npm run dev` – starts `zcli apps:server` and opens the Zendesk preview with live reload (requires `zcli login` first).

## Package for deployment
1. `npm install` (if not already done).
2. `npm run build` – runs `scripts/package.js` to generate a clean `.zip` in `tmp/` (respects `.zcliignore`).
3. Upload the generated `.zip` to the Zendesk Apps Marketplace on release.

## Validate before submitting
1. `npm run validate` – runs `zcli apps:validate` against the current manifest and assets (requires active `zcli login` and network access).
2. Resolve warnings or errors before packaging or publishing.
