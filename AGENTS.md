# Repository Guidelines

## Project Structure & Module Organization
Keep marketplace assets split between `assets/chat` and `assets/support`; prefer kebab-case so screenshots stay traceable. App metadata belongs in `manifest.json`, translations in `translations/en.json` (mirror keys for new locales), and runtime bundles stay in `tmp/`—never edit those archives manually. Maintain `.zcliignore` to strip `node_modules`, docs, and tooling before shipping. Update root configs (`.babelrc`, `.browserslistrc`, `.travis.yml`, `.zat`) whenever the build toolchain changes.

## Build, Test, and Development Commands
- `npm install` pulls dev tooling, including `@zendesk/zcli@1.0.0-beta.53`, for the Node 18 workflow.
- `npm run dev` starts `zcli apps:server --open`; run `npx zcli login -i` first so the preview can authenticate.
- `npm run build` invokes `scripts/package.js` to output a clean zip in `tmp/`; upload that file to Zendesk.
- `npm run validate` calls `zcli apps:validate` (requires network and an authenticated profile).
- `npm test` is a placeholder—replace with linting or specs before promoting to CI blocking status.

## Coding Style & Naming Conventions
Use 2-space indentation and single quotes in JavaScript. Stick to ES2015 features that transpile through the `env` preset and the `last 2 versions, IE 11` browser list; polyfill anything newer. Name modules and helpers in camelCase, keep shared logic out of view scripts, and store localized strings with lower_snake_case keys to align with `translations/en.json`.

## Testing Guidelines
Co-locate future specs using the `*.test.js` suffix so watch modes can scope work. Mock Zendesk API calls and analytics beacons to keep tests deterministic on Node 18. Focus coverage on helper utilities and any UI state transitions; if gaps remain, document the risk in the PR. Always run `npm test` before packaging or deploying.

## Commit & Pull Request Guidelines
Write concise, imperative commit titles (e.g. “Fix screenshot paths”) and mention Zendesk or Linear tickets in the body when relevant. Pull requests should summarise the change, include chat/support screenshots for UI tweaks, and list the commands you ran (`npm test`, `npm run build`, `npm run validate`). Request product sign-off before merging and update `DEPLOY.md` when releases ship.
