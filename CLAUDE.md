# basketeer (fork: magyar Tesco + Brave)

Fork of tobyandrews1985/basketeer: TypeScript SDK, CLI and MCP server for a personal Tesco grocery account.

## What this fork adds
- `hu` market (bevasarlas.tesco.hu / www.tesco.hu, HUF, Europe/Budapest), community, **not yet verified live**.
- `BASKETEER_BROWSER_PATH` env var: launch Brave (or any Chromium) instead of the Google Chrome channel for login/refresh (`src/auth/browser/playwright.ts`).

## Environment
- Runs on the user's NUC (Ubuntu), browser is Brave.
- `export TESCO_MARKET=hu BASKETEER_BROWSER_PATH=$(which brave-browser || which brave)`
- Over SSH there is no display: `export DISPLAY=:0` so login/refresh windows open on the NUC's screen (the user watches it via JetKVM). Without it, token refresh fails after ~1h.
- The user reaches the NUC via JetKVM (no copy/paste from their own machine), so keep commands short.

## Commands
- `npm ci`, `npm test`, `npx tsc --noEmit`
- CLI: `npx tsx src/cli.ts search tej`, `... login`, `... basket get`
- MCP server (stdio): `npx tsx src/mcp-server.ts`

## Verification checklist for `hu` (update as confirmed)
- [x] anonymous search (`search tej` works, 2026-12-19)
- [x] login via Brave (2026-12-19)
- [ ] basket get/set (get works on an empty basket, 2026-12-19; set untested)
- [x] favourites (works incl. Clubcard promo prices, 2026-12-19); lists get returns [] (account has no lists?), list writes untested
- [ ] slots list: returns [] (no error) on 2026-12-19 – investigate (delivery address set? date window / HU slot query?)
- [~] orders list returns [] (no open orders), 2026-12-19
- [ ] token refresh (browser); try `TESCO_AUTH=http` too
- [ ] checkout URL

## Rules
- Never complete a payment; checkout stops at the payment URL by design.
- Don't book slots, cancel or amend orders without the user's explicit OK.
- Keep the fork's changes small so upstream merges stay easy; consider upstreaming `hu` once verified.
