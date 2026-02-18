# gme-notion-chart

Static site for embedding a TradingView candlestick chart of `NYSE:GME` in Notion.

## Files

- `index.html`: UI + TradingView widget loader
- `styles.css`: page styles
- `config.json`: default runtime config

## Default config

`config.json`:

```json
{
  "symbol": "NYSE:GME",
  "defaultInterval": "D",
  "theme": "dark",
  "height": 520
}
```

## Features

- TradingView official embed script (`https://s3.tradingview.com/tv.js`)
- Candlestick chart (`style: 1`)
- Volume study enabled
- Attempts to add SMA 20/50/200 through TradingView studies support
- Top button row to switch views:
  - `1m` (`interval=1`)
  - `3m` (`interval=3`)
  - `15m` (`interval=15`)
  - `Daily` (`interval=D`)
  - `Monthly` (`interval=M`)
  - `1Y (Daily)` (`interval=D` with `range=12M`)
- Re-renders widget by replacing chart container content on each switch
- Width `100%`, height `520px` for Notion-friendly embedding

## Querystring overrides

Supported URL params:

- `?symbol=NYSE:GME`
- `?interval=15` (also supports `1`, `3`, `D`, `M`)
- `?theme=dark` or `?theme=light`
- Optional: `?range=12M` (used by `1Y (Daily)`)

Example:

```text
https://<your-pages-domain>/gme-notion-chart/?symbol=NYSE:GME&interval=15&theme=dark

https://<your-pages-domain>/gme-notion-chart/?symbol=NYSE:GME&interval=D&theme=dark&range=12M
```

When a view button is clicked, the page updates the URL querystring with current `symbol`, `interval`, `theme`, and (when applicable) `range` so views are bookmarkable.

## TradingView studies note (SMA 20/50/200)

This implementation uses TradingView widget `studies` to request moving averages and volume.

TradingView embed behavior can vary by account/product/region. If SMA inputs are not applied exactly as 20/50/200 in the embedded widget:

1. Keep using this embed for candles + volume.
2. Open the same symbol directly on TradingView and add MAs manually.
3. If needed, use a richer TradingView setup outside basic embed constraints.

## Deploy to GitHub Pages (simple, reliable)

1. Create a new GitHub repository named `gme-notion-chart`.
2. Push this folder’s contents to the repository root.
3. On GitHub, open `Settings` -> `Pages`.
4. Under **Build and deployment**:
   - Source: `Deploy from a branch`
   - Branch: `main` (or your default branch)
   - Folder: `/ (root)`
5. Save and wait for GitHub Pages to publish.
6. Copy the published URL, typically:
   - `https://<your-username>.github.io/gme-notion-chart/`

## Notion embed

1. In Notion, type `/embed`.
2. Paste your public GitHub Pages URL.
3. Resize the embed block as needed.

## Security notes

- GitHub Pages is public by default; anything committed is publicly accessible.
- This project contains no secrets and does not connect to Notion APIs.
- Do **not** add Notion tokens, API keys, or private content to this repository.

## Manual QA checklist

- [ ] Open the page locally or on Pages and confirm no console errors.
- [ ] Verify chart renders for `NYSE:GME`.
- [ ] Verify dark theme by default.
- [ ] Verify height is 520px and width fills container.
- [ ] Click each button (`1m`, `3m`, `15m`, `Daily`, `Monthly`, `1Y (Daily)`) and confirm chart re-renders.
- [ ] Confirm URL querystring updates when buttons are clicked.
- [ ] Test direct URL overrides, e.g. `?interval=15&theme=light`.
- [ ] Confirm Notion `/embed` loads the public Pages URL.
