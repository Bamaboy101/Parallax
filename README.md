<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/brand/parallax-mark.svg" />
    <img src="docs/brand/parallax-mark-light.svg" alt="Parallax Terminal logo" width="64" height="64" />
  </picture>
</p>

# Parallax Terminal

A free market terminal that runs in your browser and shows live crypto, FX, US stocks on your own key, rates, macro, news and filings in one dockable cockpit where every number shows its source and its age.

[![CI](https://github.com/Bamaboy101/Parallax/actions/workflows/ci.yml/badge.svg)](https://github.com/Bamaboy101/Parallax/actions/workflows/ci.yml)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/architecture-dark.svg">
  <img src="docs/diagrams/architecture-light.svg" alt="Architecture diagram: market feeds, public APIs and a cached edge Worker supply a feed hub and store inside your browser, which drive the widgets, a paper trading link and a co pilot that uses your own AI key">
</picture>

## Contents

[What it does](#what-it-does) · [Screenshots](#screenshots) · [Data limits](#the-honest-part-what-free-and-no-delay-allow) · [Quick start](#quick-start) · [How it works](#how-it-works) · [Project layout](#project-layout) · [Status](#status-and-next-steps) · [Licence](#licence-and-attributions)

**Live:** <https://parallax-terminal.pages.dev>. No account and no install. Crypto,
FX, perpetual futures, macro and news work the moment the page loads.

> Parallax shows market data as delivered by its public sources. It is
> not investment advice, and nothing here is guaranteed to be correct,
> complete or timely. Trading results are never guaranteed.

## What it does

| Area                | What you get                                                                                                        |
| ------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Overview            | The Rundown: world markets, big moves, crypto, the dollar, oil, gold, events, calendar and headlines in plain words |
| Live markets        | Crypto, FX and perpetual futures with no key; US stocks and ETFs on your own Alpaca or Finnhub key                  |
| Charts and depth    | Candles, order book, tape, liquidity heatmap, options chain (your Alpaca key), whale radar                          |
| Macro and filings   | Rates, energy, global macro, economic calendar, insider trades and large holders                                    |
| Workspace           | Dockable panels, linked symbols, command bar, share links, separate windows, installable app                        |
| Time                | Rewind over the last hour and a session recorder that saves market data to a file                                   |
| Learning and alerts | Learn mode, price and move alerts while a tab is open, voice commands                                               |
| Guarded extras      | Paper trading with fake money on Alpaca, and a co pilot that explains but does not advise                           |

<details>
<summary>Every feature in detail</summary>

- **Rundown.** The first screen answers "what's happening in markets right
  now?" in plain words and big numbers: world markets by region, the biggest
  moves, crypto, the dollar, oil and gold, the events markets are betting on,
  today's calendar and the latest headlines. No key needed. One button opens
  the full cockpit. A short daily brief at the top sums it up in sentences,
  written by rules from the numbers on the page (no AI, no key).
- **Simple or Pro.** Simple mode uses plain names ("Bitcoin", "Euro, in
  dollars"), keeps to the essential panels and turns on Learn hints; Pro is
  the full terminal. Each keeps its own layout.
- **Truth badges.** Every panel header carries a pill — `LIVE 140ms`,
  `POLLED 15s`, `EOD`, `NO KEY`, `RATE LIMITED`, `OFFLINE` — plus the source
  name. A panel fed by several feeds shows its worst one.
- **Constellation.** A living map instead of a tile grid: each instrument is
  a body sized by traded value and coloured by its move, and bodies drift
  together when their prices move together, from correlation computed live
  in your browser. Click a body and every linked panel follows.
- **Rewind.** The terminal keeps the last hour of everything it has seen.
  Drag the scrubber in the top bar and the whole desk — chart, book, tape,
  constellation, news — replays in sync. "What happened at 14:32?" is one
  drag.
- **Session recorder.** Record what the markets did while you watched, save it
  as a file, and replay it later through Rewind at 1×, 4× or 16×. Market data
  only: no keys or settings go into the file.
- **Terminal as a link.** A workspace, its symbols and even a Rewind moment
  encode into the URL. Send the link; the other person opens your exact
  screen, live, with no account.
- **Market weather.** A faint glow behind the panels shifts from mint to
  orchid as your watchlist's short-term volatility rises. You sense the
  regime before you read a number.
- **Mission Control.** The default workspace: the constellation in the
  centre with sessions, world proxies, derivatives, breadth and headlines
  around it — the bridge of a ship, in chrome and mint, dark or light.
- **Command bar.** `/` or Ctrl+K anywhere: `aapl tape`, `btc chart 1h`,
  `news tesla`, `watch sol`, `layout macro`. Fuzzy, keyboard-only, results
  as you type.
- **Linked panels.** Each panel has a colour link dot; panels in one group
  follow the same symbol, so one click retargets chart, book and news
  together.
- **Event odds.** Market-moving events from Polymarket — central-bank
  decisions, inflation and jobs prints, elections, conflicts, tariffs, oil
  supply, shutdowns — grouped by theme and region, each beside the assets it
  moves (Fed odds next to the 2-year yield, gold and the dollar). Labelled
  for what they are: market odds, not forecasts.
- **Paper trading.** Trade from any stock or ETF chart with fake money on
  your free Alpaca paper account: market and limit orders, open orders,
  positions, profit and loss, cancel. Live trading is not possible in
  Parallax: the code can only reach Alpaca's paper environment.
- **Learn mode.** One switch explains the terminal for students and new
  traders: what each panel shows, what its badge means right now, and, on
  hover or focus, every number, column and label in plain words.
- **Co-pilot.** Ask in plain words — "why is BTC down?", "brief me on
  today" — and get an answer from the panels on your screen and recent
  headlines, with the panels and headlines it used listed beside it. It
  explains; it never tells you to buy or sell. It runs on your own
  Anthropic or OpenAI key, which stays in your browser and goes only to that
  provider.
- **Liquidity heatmap.** Turn on "Liquidity" on a crypto or FX chart to see
  where buy and sell orders have been resting, shaded behind the candles,
  for as long as the page has been watching the book.
- **Smart alerts.** Type `alert BTC above 65000` or `alert ETH down 2% in
15m` and get a browser notification, with the price, source and time,
  when it happens. Alerts run while Parallax is open in a tab.
- **Multi-screen.** The window button on any panel moves it into its own
  browser window for a second monitor. It stays linked and live, and follows
  your theme; one click brings it back.
- **World globe.** Day and night as they are now, the exchanges that are open
  lit, and arcs from New York to the three markets whose country ETF moved
  most today. Drag to turn it.
- **Whale radar.** Unusually large trades, and big liquidations on the
  matching futures, show as a quiet dotted ring on the Constellation and a
  marked row on the tape, with a 15-minute summary.
- **On-chain.** Bitcoin fees, mempool and the latest blocks, Ethereum gas,
  stablecoin supply on Ethereum and the daily Fear & Greed Index, read by
  your browser with no key.
- **Energy.** US oil, fuel and gas in storage, oil production and refinery
  use from the government's weekly EIA reports, each week's change set
  against the same week of the five years before, plus WTI and Henry Hub
  spot prices.
- **Corporate events.** A company's next earnings date and estimates (with a
  free Finnhub key), the shares its insiders bought and sold (SEC Form 4),
  and the investors holding more than 5% (Schedules 13D and 13G).
- **Global macro.** A world map of this year's growth, inflation or government
  debt (IMF estimates), and the 50 largest economies with their size in US
  dollars (World Bank).
- **Voice commands.** Press the microphone in the command bar and say
  "Bitcoin chart one hour" or "alert Ether below 1,800". Recognition runs on
  your device where the browser can; its online speech service is used only
  if you allow it.
- **Sound layer.** Off by default. Switched on in Settings, it plays a short
  tone when an alert fires, a whale prints on an open tape, or the network
  goes away.
- **Install it.** Parallax installs as an app (Settings › App, or your
  browser's menu) and opens without a connection; market data and keys never
  go through its offline copy.

</details>

## Screenshots

![The Rundown, the first screen: what's happening in markets right now](docs/screenshots/rundown-desktop.png)

![Mission Control, dark mode](docs/screenshots/mission-control-dark.png)

|                                                                            |                                                      |
| -------------------------------------------------------------------------- | ---------------------------------------------------- |
| ![Mission Control, light mode](docs/screenshots/mission-control-light.png) | ![Constellation](docs/screenshots/constellation.png) |
| ![Command bar](docs/screenshots/command-bar.png)                           | ![On a phone](docs/screenshots/mobile.png)           |
| ![The Rundown on a phone](docs/screenshots/rundown-phone.png)              |                                                      |

## The honest part: what "free" and "no delay" allow

Free, tick-level data exists for crypto and for a slice of US stocks;
everything else is a live proxy, delayed or daily. Exchanges charge licence
fees for consolidated real-time feeds, and no free API gets around that.

| Asset class                                            | Free and live?                   | How we get it                                                                                                                | The catch                                                                                          |
| ------------------------------------------------------ | -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| Crypto spot, order book, trades                        | Yes, tick by tick                | Public WebSockets from Binance, Coinbase, Kraken. No key                                                                     | Binance is blocked in some countries; the app falls back to Coinbase or Kraken                     |
| US stocks and ETFs                                     | Yes, partly                      | Alpaca (IEX) or Finnhub WebSocket, on your own free key                                                                      | IEX is one exchange, not the full tape; volume is partial; Alpaca's free stream caps at 30 symbols |
| US options                                             | Indicative only                  | Alpaca's free indicative options feed, on your own free Alpaca key                                                           | Quotes adjusted from OPRA, trades 15 minutes late; IV and delta are Alpaca's model values          |
| US indices, world indices, sectors, bonds, commodities | No (TAIEX: daily close)          | Live ETF proxies (SPY, QQQ, EWJ, EWG, …) on the World markets, Europe and Asia-Pacific boards; TAIEX from Taiwan's open data | Labelled "proxy, US hours only"; official index levels need a licence from each index provider     |
| FX majors                                              | Yes, partly                      | Kraken spot pairs, live; ECB daily reference rates for ~30 currencies                                                        | Exchange price, not interbank; the ECB fixes once a working day                                    |
| Gold                                                   | Proxy only                       | PAXG gold token on crypto exchanges, live                                                                                    | Tracks spot gold closely; not the futures price                                                    |
| Perpetual futures                                      | Yes                              | Bybit, with OKX and Binance futures as fallbacks: funding, mark, open interest, liquidations                                 | USDT-margined perps; some exchanges refuse US visitors                                             |
| Rates and macro                                        | Daily, which is how they publish | US Treasury yield curve and New York Fed SOFR and EFFR, read by your browser; FRED through the project's edge cache          | Nothing to fix; daily by nature                                                                    |
| News and filings                                       | Minutes                          | Publisher RSS and FRED/SEC through the edge cache; Finnhub company news on your key                                          | Not a paid newswire                                                                                |
| Prediction markets                                     | Yes, polled every 15 s           | Polymarket public data, read by your browser. No key                                                                         | Market odds, not forecasts; Kalshi is not used without its written permission                      |
| On-chain                                               | Yes, polled                      | mempool.space, PublicNode (Ethereum JSON-RPC), alternative.me Fear & Greed; read by your browser. No key                     | DeFi totals wait for DefiLlama's written permission; stablecoin supply is Ethereum's only          |

Two limits, stated plainly:

> "Without any delay" is not physically possible. The target is under one
> second from exchange to screen on live feeds, with the measured age shown
> on every badge. What a bank desk pays for — full US tape, depth across
> venues, futures, a newswire — cannot be free.

> We never re-broadcast one account's data to all visitors. Your key serves
> you only; it stays in your browser's local storage and goes only to its
> own provider.

## Quick start

Just want to use it? Nothing to install.

1. Open <https://parallax-terminal.pages.dev>. The Rundown opens first; **Open
   the full cockpit** shows the panels (Simple or Pro, switched in the top bar).
2. For US stocks, open **Settings** (the key icon) and paste a free
   [Alpaca](https://alpaca.markets) or [Finnhub](https://finnhub.io) key.
   Settings can test the key before saving it.
3. Arrange panels by dragging; switch workspaces from the top-bar menu or
   `layout <name>`; share your screen with **Copy share link**.
4. Drag the Rewind scrubber to replay the last hour; **Back to live**
   returns.

### Run it yourself

You need Node 22 or newer and pnpm (`package.json` pins `pnpm@9.15.0`). These commands were run on 23 December 2026 in a fresh clone with an empty home folder, on macOS with Node 24.21.0, and each one succeeded.

```sh
git clone https://github.com/Bamaboy101/Parallax.git
cd Parallax
pnpm install
pnpm lint
pnpm typecheck
pnpm test
pnpm build
pnpm dev            # web app on http://localhost:5173
```

The app calls the project's deployed edge Worker for news and other slow data unless you set `VITE_EDGE_URL` to your own at build time.

### Run your own edge Worker (not verified)

The edge Worker (`apps/edge`) caches slow sources: publisher news, FRED, SEC, the release calendar, EIA, IMF and World Bank. FRED, SEC and EIA routes need secrets; without them those routes answer 503 and say so.

These steps were not verified for this page. A local `wrangler dev` did not start on the test machine because the Cloudflare runtime needs a newer macOS, and the other commands change a Cloudflare account.

```sh
cd apps/edge
wrangler secret put FRED_API_KEY      # a free FRED key
wrangler secret put SEC_USER_AGENT    # your name and contact email
wrangler secret put EIA_API_KEY       # a free EIA key
wrangler dev                          # or: wrangler deploy
```

Point the app at your Worker with `VITE_EDGE_URL=https://…` at build time. Hosting is a static site (Cloudflare Pages here) plus one small Worker, and both have free tiers.

## How it works

One Web Worker owns every market socket. Each feed it manages moves through the states below. A failing feed backs off and, after three failed attempts, moves its symbols elsewhere, provided every one of them has another usable feed. A refused key stops the retries.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/lifecycle-dark.svg">
  <img src="docs/diagrams/lifecycle-light.svg" alt="Lifecycle diagram of one market data feed: idle, connecting and live, with reconnecting, down after repeated failures, no key and key rejected paths">
</picture>

<details>
<summary>Feed hub and adapters</summary>

`apps/web/src/feeds/` has one adapter file per provider and a router that lists the preferred feeds for each symbol. The hub in `hub.ts` handles reconnects with exponential backoff, failover, rate limit waits, staleness and batching one set of events per frame. USD crypto never routes to Binance, because Binance quotes USDT.

</details>

<details>
<summary>Browser store and widgets</summary>

`apps/web/src/store/` holds ticks, up to an hour of history and the Rewind cursor. Widgets in `apps/web/src/widgets/` read from the store and never open a socket or call a provider. Each widget is one folder with a `meta.ts` and an `index.tsx`.

</details>

<details>
<summary>Keys</summary>

`store/keys.ts` keeps your keys in this browser's local storage. The hub receives them and each adapter sends a key only to its own provider. Keys are never sent to the edge Worker.

</details>

<details>
<summary>Edge Worker and public sources</summary>

`apps/edge` answers only allowed origins, caches each route and passes upstream rate limits through. Other keyless data, such as Polymarket, US Treasury, New York Fed, Frankfurter, TWSE and on chain sources, is read directly by your browser.

</details>

<details>
<summary>Co-pilot</summary>

Common ways of asking for buy or sell advice are caught by a check in code and refused without calling the AI, and an answer that matches the recommendation patterns is withheld. Finnhub and Alpaca market data are left out of what is sent to your AI provider, because their terms bar sharing it. You bring your own Anthropic or OpenAI key.

</details>

<details>
<summary>Paper trading</summary>

`store/paper/client.ts` is the only trading client. It builds requests for Alpaca's paper origin only, refuses a key that looks like a live trading key, and lint rejects the live trading host anywhere in the source.

</details>

<details>
<summary>Stack and deployment</summary>

Vite, React and TypeScript strict, dockview for the dock, Lightweight Charts for candles, Zustand for ticks and layout, Tailwind over design tokens and Vitest. Two deployables: the web app and the edge Worker. CI runs lint, typecheck, test and build, and a deploy workflow publishes to Cloudflare after CI passes on `main`.

</details>

Deeper reading:

- [`docs/architecture.md`](docs/architecture.md): data flow, the adapter contract, the hub
  protocol, workspaces, sharing.
- [`docs/design.md`](docs/design.md): palette, type, density, motion and panel rules.
- [`docs/data-sources.md`](docs/data-sources.md): every source, its terms, limits and what was confirmed
  where.
- [`CONTRIBUTING.md`](CONTRIBUTING.md): setup, the rules, and how to add a widget or a feed adapter.

## Project layout

```text
apps/web/            Vite + React terminal
  src/feeds/         hub worker, router, one adapter per provider
  src/store/         ticks, history, data stores, co-pilot, paper trading
  src/widgets/       one folder per panel
  src/workspaces/    preset layouts
apps/edge/           Cloudflare Worker that caches slow public data
docs/                architecture, design, data sources, roadmap, diagrams, screenshots
.github/workflows/   CI and deploy
```

## Status and next steps

The [roadmap](docs/roadmap.md) marks v0.2 complete and it was released as v0.2.0. It is live at <https://parallax-terminal.pages.dev>.

Still waiting for written permission from the providers, and therefore not included: Kalshi odds, DefiLlama DeFi totals, GeckoTerminal or CoinGecko trending DEX pools and DEX Screener pair lookups. Official levels for most world indices need licences, so the boards show labelled ETF proxies.

## Licence and attributions

Apache License 2.0 — see [LICENSE](LICENSE). Third-party components and
their licences (TradingView's chart library, the Inter and JetBrains Mono
fonts, React, dockview, zustand) are listed in [NOTICE](NOTICE); the chart
panel carries the required "Charting by TradingView" attribution.

Parallax Terminal was called Open Terminal until 18 November 2026. The earlier addresses,
open-terminal.pages.dev and parallax-markets.pages.dev, were set to point here until 18 December 2026.
This project is not affiliated with Bloomberg LP or any data provider it displays.
