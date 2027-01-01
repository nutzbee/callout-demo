# Callout — Website Demo

A polished frontend-only demo of a social platform for memecoin callouts with linked positions and live PnL tracking.

## How to view

Just open `index.html` in any modern browser.

Or serve it locally:

```bash
npx serve .
# or
python3 -m http.server 3000
```

## What’s included (all simulated)

- Dark crypto UI
- Callout feed with linked positions
- Live-updating unrealized PnL (numbers move every ~3 seconds)
- Closed positions with realized PnL
- Wallet connect button (mock)
- New Callout composer + “Link Position”
- Leaderboard (Top Callers by 7D PnL)
- Trending tokens
- Live activity sidebar
- Supported launchpads: pump.fun, fomo, X Layer, four.meme, Flap.sh

## Notes for your memecoin launch

This is intentionally a pure frontend demo so you can:
- Share screenshots / screen recordings
- Embed it on a landing page
- Show the vision while the real product is built

Real version will connect actual wallets and pull live positions from Solana (pump.fun etc.), X Layer, and BNB Chain launchpads.
