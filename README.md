<a name="top"></a>

# A List of Prediction Market Tools You Should Know Before Losing Money

![Maintained](https://img.shields.io/badge/Maintained%3F-yes-brightgreen.svg)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-blue.svg)

Maintained by Tal Shmuel Harel: [X](https://x.com/TalHarelTal) · [LinkedIn](https://www.linkedin.com/in/talshmuelharel/)

A working list of tools for trading, tracking, researching, and financing positions on prediction markets (Polymarket, Kalshi, and others). Each entry covers what it does, what it's best for, who's behind it (where that's actually public), pricing, and phase. Entries are added as they're found. Nothing here is guaranteed to be maintained by its creators, so vet anything you connect a wallet to.

Entries are re-checked on a rolling basis, oldest first, to catch dead links, pulled products, and anything that's gone quiet. Each one shows the month it was last reviewed. Flag anything we've missed and we'll get to it.

If this list saves you some digging, a ⭐ on the repo helps more people find it (no pressure either way, the list stays free and open regardless).

## 📊 At a Glance

| Tools | Categories | Contributors | GitHub views (Oct-Nov) |
|---|---|---|---|
| 100 (+22 since last update) | 8 | 60 (+21 since last update) | 1,274 |

*Updated on the 1st and 15th of every month.*

## Contents

| Category | What it covers | Tools |
|---|---|---|
| [🌐 Cross-Platform Odds Aggregators](#cross-platform-odds-aggregators) | compare odds and volume across platforms at once. | 9 |
| [🤖 Trade Copying & Automation](#trade-copying--automation) | mirror or auto-copy other traders' positions. | 9 |
| [⚡ Trading Terminals & Execution](#trading-terminals--execution) | place and manage trades across venues from one interface. | 11 |
| [📡 Signal & Fair-Value](#signal--fair-value) | spot mispriced markets and model-vs-market gaps. | 6 |
| [🔍 Wallet & Trader Analytics](#wallet--trader-analytics) | research other traders' wallets and track records. | 17 |
| [🐋 Alerts & Whale Monitoring](#alerts--whale-monitoring) | get pinged on big trades and unusual wallet activity. | 8 |
| [🧠 Research & Market Discovery](#research--market-discovery) | find and dig into markets and data worth watching. | 23 |
| [💸 Leverage, Lending & Yield](#leverage-lending--yield) | borrow against, lever up, or earn yield on positions. | 2 |
| [☠️ No Longer Maintained](#no-longer-maintained) | tools that used to be here, now dead or abandoned. | 3 |

---

<a name="cross-platform-odds-aggregators"></a>

## 🌐 Cross-Platform Odds Aggregators

- **[Predxy](https://predxy.com/)**: Index that matches the same question across 15 venues, including Polymarket and Kalshi, and combines them into one volume-weighted probability.
  - **Best for:** finding the odds on a question without searching every venue.
  - **Team:** not publicly listed.
  - **Pricing:** free to browse; API pricing not yet published ([developers](https://predxy.com/developers)).
  - **Phase:** live.
  - **Added:** Nov 2026 · **Reviewed:** Nov 2026

- **[Polyrama](https://polyrama.io/)**: Free real-time terminal and [open-source MCP server](https://github.com/Polyrama/mcp) for Polymarket and Kalshi: live odds, market search, wallet analytics, leaderboards and whale signals.
  The MCP tools support research and paper orders only, not live execution.
  - **Best for:** researchers and AI agents that need one typed interface for cross-venue market and trader intelligence.
  - **Team:** independent Polyrama team. Young project with little public commit history so far.
  - **Pricing:** free.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Dec 2026

- **[Predictefy](https://predictefy.com/)**: Aggregates and normalizes odds and volume across Polymarket, Kalshi, and other venues into one terminal.
  Built for spotting cross-platform arbitrage without juggling multiple tabs.
  - **Best for:** traders comparing odds across platforms instead of tab-hopping.
  - **Team:** bootstrapped, built by "Tafcir" and co-founders (per their own dev.to post). No external funding disclosed.
  - **Pricing:** not publicly listed.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Dec 2026

- **[PredictionHero](https://predictionhero.com/)**: Aggregates live odds across Polymarket, Kalshi, Limitless, Predict.Fun, and Opinion.
  Trending, new, and ending-soon views, plus a "War Index" for markets seeing heavy activity.
  - **Best for:** hunting the widest net for where markets on the same event disagree.
  - **Team:** not publicly listed.
  - **Pricing:** not publicly listed.
  - **Phase:** beta.
  - **Added:** Aug 2026 · **Reviewed:** Dec 2026

- **[Predictions Network](https://www.thebestpredictionmarkets.com/)**: Compares the same outcome across 12 venues side by side, including Polymarket, Kalshi, Limitless and Hyperliquid, and highlights the best price **after fees**.
  Read-only: no wallet connection, no execution. Prices are date-stamped so a quote is never shown as fresher than it is.
  - **Best for:** checking which venue actually prices an outcome best before you open an account there.
  - **Team:** independent, bootstrapped. No funding disclosed.
  - **Pricing:** free.
  - **Phase:** live (more venues in onboarding).
  - **Added:** Aug 2026 · **Reviewed:** Aug 2026

- **[EventTracker](https://eventtracker.podcomet.ai)**: Dashboard combining 28 prediction-market and event-contract venues, including Polymarket, Kalshi, Novig and ProphetX.
  Whale-wallet following, cross-venue arbitrage detection and resolution alerts. Display-only: no wagers, no execution.
  - **Best for:** arbitrage and mispricing checks across a wider venue set than most single-platform aggregators cover.
  - **Team:** six co-founders, headed by Tal Ayalon (PhD student, Drexel; prior UN and World Bank data work).
  - **Pricing:** free tier; premium $22/month or $199/year.
  - **Phase:** live.
  - **Added:** Sep 2026 · **Reviewed:** Sep 2026

- **[pdata](https://pdata.world/)**: Read-only aggregator of live odds, 24h volume and price history from 8 venues (Polymarket, Kalshi, Manifold, Myriad, Limitless, Predict, Opinion, Gemini) in one schema, with similar questions on other venues linked.
  Free REST API, MCP server, nightly bulk files and read-only Postgres, no key or account. Cross-venue links are made automatically and can pair different questions. Price history is deleted 10 days after a market closes.
  - **Best for:** reading odds from eight venues through one schema, without writing a client per venue.
  - **Team:** not publicly listed.
  - **Pricing:** free, no key or signup; fair use up to 50 requests a second per IP. Data under CC BY 4.0.
  - **Phase:** live.
  - **Added:** Nov 2026 · **Reviewed:** Nov 2026

- **[Can I Bet In?](https://canibetin.com)**: Free US state-by-state map of where Kalshi, Polymarket, PredictIt, sportsbooks and online casinos are legal (sourced and dated), plus live Kalshi vs Polymarket vs PredictIt price comparison.
  Prices refresh every 60 seconds. No account required.
  - **Best for:** US traders checking where they can trade and which venue is cheaper.
  - **Team:** Felix Trevelyan (solo, UK).
  - **Pricing:** free.
  - **Phase:** live.
  - **Added:** Nov 2026 · **Reviewed:** Nov 2026

- **[Polymarket & Kalshi Odds API (Apify)](https://apify.com/sequined_lacework/polymarket-kalshi-arbitrage)**: Pay-per-use API that returns Polymarket and Kalshi markets in one schema (probability, best bid/ask, top-3 order book depth, 24h volume) and matches the same events across both venues with the price gap in points.
  Read-only data: it flags gaps where YES on one venue plus NO on the other costs under $0.98, but does not trade; fees and resolution rules differ.
  - **Best for:** developers and AI agents that need normalized cross-venue odds and depth via API, n8n or MCP.
  - **Team:** solo developer (sequined_lacework on Apify).
  - **Pricing:** $0.02 per run + $0.0015 per market returned ([pricing](https://apify.com/sequined_lacework/polymarket-kalshi-arbitrage)).
  - **Phase:** live.
  - **Added:** Dec 2026 · **Reviewed:** Dec 2026

- **[Webin Prediction Market Odds & Arbitrage Gateway](https://webinstudio-plugins.github.io/webin-studio-products/arbitrage.html)**: Read-only REST API and Streamable HTTP MCP server aggregating Polymarket Gamma, Kalshi v2, and Manifold odds into volume-weighted consensus and cross-venue spreads.
  Read-only market data only (no custody, wallets, or trade execution); MIT starter scripts in [webin-mcp-starter-kits](https://github.com/webinstudio-plugins/webin-mcp-starter-kits).
  - **Best for:** developers and AI agents pulling cross-venue Polymarket, Kalshi, and Manifold odds via REST or MCP.
  - **Team:** Webin Studio, South Korea ([operator & terms](https://webinstudio-plugins.github.io/webin-studio-products/terms.html)).
  - **Pricing:** free preview & 25-call trial; `$19/mo` Pro or `$0.005`/call x402 ([pricing](https://webinstudio-plugins.github.io/webin-studio-products/)).
  - **Phase:** live.
  - **Added:** Dec 2026 · **Reviewed:** Dec 2026

- **[Prow](https://prowdex.com/predictions)**: Compares prices for matching prediction markets across Polymarket, predict.fun and Hyperliquid. Users can inspect the rules and place orders from their own venue accounts.
  Users control their wallet keys. Prow cannot withdraw funds. Similar markets may settle differently.
  - **Best for:** checking prices and settlement rules for one event across venues.
  - **Team:** not publicly listed.
  - **Pricing:** Prow charges 0% through Dec 2026, then 1% on trades except on predict.fun. Venue fees may apply.
  - **Phase:** live.
  - **Added:** Dec 2026 · **Reviewed:** Dec 2026

[↑ Back to top](#top)

---

<a name="trade-copying--automation"></a>

## 🤖 Trade Copying & Automation

- **[Whalidate](https://whalidate.com/)**: Web app for copy trading on Polymarket that scores wallets on how they made their money (settled trades, worst drawdown, share of profit from one trade) and copies only the trades that pass your rules.
  Paper first, free. Live trading (paid) runs either through a revocable session key on your own Polymarket account (can't withdraw) or from a Polygon wallet the service creates and holds the private keys of.
  - **Best for:** screening out wallets whose record rests on one lucky trade, then testing a copy strategy on paper before any real money moves.
  - **Team:** not publicly listed.
  - **Pricing:** free (paper only); paid plans $49 to $349/mo, in crypto, no per-trade fee.
  - **Phase:** live.
  - **Added:** Oct 2026 · **Reviewed:** Oct 2026

- **[PolyCopy](https://polycopy.app/)**: Non-custodial Polymarket copy-trading dashboard with an algorithmic "Copy Score."
  Grades traders by category track record rather than raw follower counts, with optional auto-copy bots.
  - **Best for:** picking who to copy based on real category performance, not follower count.
  - **Team:** not publicly listed.
  - **Pricing:** free tier, Premium $30/mo.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Dec 2026

- **[PolyTrackers](https://polytrackers.com/)**: Copy [graded Polymarket traders](https://polytrackers.com/polymarket-trader-grade) or test trades with a $10,000 paper wallet. Agents can [compare current sportsbook consensus](https://polytrackers.com/docs/api#sportsbook-gap-scanner) with the Polymarket price for their order size after fees on supported sports markets.
  Live orders require wallet funding and authorization; encrypted trading credentials are stored and orders signed on the server.
  - **Best for:** checking a trader’s historical entries with a [copy backtest](https://polytrackers.com/polymarket-trader-grade) that includes fees and slippage.
  - **Team:** [PolyTrackers LLC](https://polytrackers.com/terms).
  - **Pricing:** Free; Pro $19/mo; Elite $49/mo; real taker fee 0.25%, maker 0%; venue fees separate.
  - **Phase:** live.
  - **Added:** Nov 2026 · **Reviewed:** Nov 2026

- **[Kreo](https://enter.kreo.app/)**: Telegram- and web-based non-custodial copy-trading tool for Polymarket and Kalshi wallets.
  Sub-3-second execution and insider-flow alerts.
  - **Best for:** traders who want fast wallet-copying without a subscription.
  - **Team:** not publicly listed.
  - **Pricing:** flat 0.5% fee, no subscription.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Dec 2026

- **[Polyfollow](https://www.polyfollow.com/)**: Polymarket trader discovery and copy-trading platform with public wallet profiles, rankings, performance comparisons, risk analysis, and optional automated copying.
  Lets users browse traders and compare public performance data before deciding whom to follow.
  - **Best for:** researching public wallet performance before following or copying a trader.
  - **Team:** Sebastian Legarraga (owner/operator).
  - **Pricing:** no subscription or performance fee; copied orders carry a builder fee of 1% on taker fills and 0.5% on maker fills (since Oct 2026).
  - **Phase:** live.
  - **Added:** Sep 2026 · **Reviewed:** Sep 2026

- **[PolyBot](https://polybot.trading/)**: Telegram-native, self-custodial Polymarket trading bot that ranks smart wallets by copyability and copies them through your own Safe.
  Sizing, price and category filters, daily and per-position caps, and stop-loss, take-profit and trailing-stop controls.
  - **Best for:** finding wallets worth copying and automating the trade without leaving Telegram.
  - **Team:** not publicly listed. Young domain flagged low-trust by scanners; self-custodial, but vet before connecting a wallet.
  - **Pricing:** 1% fee on successful trades.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Dec 2026

- **[Garnet](https://github.com/AndreySchurko/garnet-polymarket)**: Self-hosted, source-available Polymarket copy-trading engine written in Rust.
  Detects followed wallets' trades three independent ways and mirrors them under per-event exposure caps, a daily loss stop and a killswitch, with a shadow mode that pays live fees.
  - **Best for:** traders who know which wallets to copy and want to run the bot on their own server and key.
  - **Team:** Andrey Schurko (author).
  - **Pricing:** free for individuals (BUSL-1.1, Apache-2.0 from 2030); commercial license for companies.
  - **Phase:** live (v0.1.0).
  - **Added:** Sep 2026 · **Reviewed:** Sep 2026

- **[Windmill](https://windmill.markets/)**: Hosted builder that turns a plain-English strategy into an AI agent trading Kalshi on a schedule, on paper or live by connecting your Kalshi account.
  Paper orders fill against Kalshi's live order books with Kalshi's fees; its own [published paper tests](https://windmill.markets/research/kalshi-90-strategies) (90 strategies, 4,200 settled bets) found no lasting edge.
  - **Best for:** testing a Kalshi rule on paper before putting money on it.
  - **Team:** not publicly listed.
  - **Pricing:** free tier (paper and live, limited daily runs); [Pro $20/mo](https://windmill.markets/pricing).
  - **Phase:** live.
  - **Added:** Oct 2026 · **Reviewed:** Oct 2026

- **[DexTrading](https://dextrading.com/predictions/top-wallets)**: Automatic copy trading of Solana prediction-market wallets, one wallet or a group: a group copy makes a prediction only when the number of its 2–5 wallets you set take the same side before the event starts.
  Copies run from a predictions wallet DexTrading holds for your account (withdrawable any time); stop loss and take profit are optional, and the free AI Copilot answers questions on open markets and prediction wallets.
  - **Best for:** copying only the predictions several wallets agree on, instead of every bet one wallet makes.
  - **Team:** not publicly listed.
  - **Pricing:** no subscription; 2% per copied prediction plus the market's fee; Copilot free, paid AI pay as you go.
  - **Phase:** live.
  - **Added:** Dec 2026 · **Reviewed:** Dec 2026

[↑ Back to top](#top)

---

<a name="trading-terminals--execution"></a>

## ⚡ Trading Terminals & Execution

- **[Perpex](https://perpex.co/)**: HIP-4 outcome markets on Hyperliquid. Browse markets, view outcome prices and place orders on web, iOS and Android. Perpex also supports perps, spot and HIP-3 markets.
  Orders go through an agent key that can trade but cannot withdraw. Perps carry leverage risk.
  - **Best for:** Hyperliquid traders who want HIP-4 outcome markets on mobile alongside their perp positions.
  - **Team:** not publicly listed.
  - **Pricing:** builder fee of up to 0.10%; see [fees](https://perpex.co/fees).
  - **Phase:** live.
  - **Added:** Nov 2026 · **Reviewed:** Nov 2026

- **[EVDESK](https://evdesk.ai/)**: Trading desk for Kalshi: every open market, the full order book, the fee on both routes (take now or rest a limit order), Kelly sizing, and order placement on Kalshi from your own account.
  Also runs free Kalshi tools: a [fee calculator](https://evdesk.ai/tools/kalshi-fee-calculator), an [odds converter](https://evdesk.ai/tools/kalshi-odds-converter) that shows the after-fee break-even, and a [Kelly and EV calculator](https://evdesk.ai/tools/kelly-ev-calculator).
  - **Best for:** Kalshi traders who want book depth, the exact fee and position sizing on one screen before they place an order.
  - **Team:** EVDESK LLC (New Mexico); individuals not publicly listed.
  - **Pricing:** tools free; desk from $149/mo after a three-day trial.
  - **Phase:** live.
  - **Added:** Nov 2026 · **Reviewed:** Nov 2026

- **[Lucyd MCP](https://github.com/Lucyd-trade/mcp-server)**: Open-source MCP server for trading Lucyd's onchain Bitcoin Up/Down markets (5m to daily) from Claude, Cursor or any MCP agent.
  Keys stay local; without a key it runs read-only. Lucyd currently runs on testnet (Sepolia).
  - **Best for:** letting an AI agent read order books and place or cancel orders on short BTC Up/Down markets.
  - **Team:** not publicly listed.
  - **Pricing:** free, open-source (MIT).
  - **Phase:** beta.
  - **Added:** Oct 2026 · **Reviewed:** Oct 2026

- **[Melbo](https://melbo.io/)**: Web app for trading Polymarket markets with email, Google or Telegram sign-in, no extension or seed phrase. Orders execute on Polymarket's order book; Melbo pays the gas.
  Non-custodial wallet you can export. USDC on Polygon only, $1 minimum. Not available in restricted jurisdictions (Terms §3.2).
  - **Best for:** people new to onchain markets who want email sign-in, gasless trades and an interface in 18 languages.
  - **Team:** not publicly listed; Terms name only "MELBO" (BVI law).
  - **Pricing:** 1% on market orders on top of the market's fee; limit orders free. [Fees](https://melbo.io/en/fees).
  - **Phase:** live.
  - **Added:** Oct 2026 · **Reviewed:** Oct 2026

- **[oracle3](https://github.com/YichengYang-Ethan/oracle3-prediction-market-agent)**: Open-source trading engine for Kalshi, Polymarket and Solana that checks fee-adjusted arbitrage across related contracts.
  Backtesting, live or paper trading under pre-trade risk limits, and an MCP server for AI agents.
  - **Best for:** finding cross-contract and cross-venue arbitrage net of fees, from Python or from an AI agent.
  - **Team:** Yicheng Yang (open-source maintainer).
  - **Pricing:** free, open-source (Apache-2.0).
  - **Phase:** live.
  - **Added:** Sep 2026 · **Reviewed:** Sep 2026

- **[Homerun](https://github.com/braedonsaunders/homerun)**: Open-source prediction-market trading platform for Polymarket and Kalshi.
  Write full Python strategies and data sources, backtest on L2 book replay, then paper or live trade from one self-hosted stack (25+ built-in strategies, copy trading, AI scoring, real-time dashboard).
  - **Best for:** builders who want a full Python strategy/backtest/live stack instead of a hosted terminal alone.
  - **Team:** Braedon Saunders (open-source maintainer).
  - **Pricing:** free, open-source (AGPL-3.0).
  - **Phase:** live.
  - **Added:** Sep 2026 · **Reviewed:** Sep 2026

- **[Sonist](https://sonist.tech/)**: Automates live mention-market trading on Kalshi and Polymarket.
  Monitors live audio, subtitles or captions for configured words and, when one is said, sends the trade through your account within your risk limits.
  - **Best for:** mention-market traders who want automated execution from the lowest-latency live source available for each event.
  - **Team:** independent, founder-built.
  - **Pricing:** free tier; Plus $29/mo; Pro $49/mo.
  - **Phase:** live.
  - **Added:** Sep 2026 · **Reviewed:** Sep 2026

- **[Stand](https://www.stand.trade/)**: Trading terminal and aggregator for Kalshi and Polymarket with a "counter-trading" feature.
  Auto-fades historically unprofitable wallets instead of following the crowd.
  - **Best for:** traders who'd rather fade known losers than copy winners.
  - **Team:** co-founded by Edward Ridgely (per Finance Magnates and The Defiant); no public funding disclosed.
  - **Pricing:** not publicly listed.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Dec 2026

- **[Traderline](https://traderline.com/)**: Free third-party ladder-trading interface with real-time charts and hotkeys.
  Faster order execution on Polymarket and Betfair. Also covers Betfair, not just prediction markets.
  - **Best for:** execution speed over analytics.
  - **Team:** built by Mythical Technologies Lda (Portugal), operating trading software since ~2011 (self-reported).
  - **Pricing:** free.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Dec 2026

- **[Kairos](https://kairos.trade/)**: Trading terminal and API across Kalshi, Polymarket, Predict.fun and Hyperliquid that merges matching contracts into one order book and routes to the best price.
  Strategy templates, backtesting on recorded books, and REST + WebSocket APIs with a free sandbox.
  - **Best for:** heavy cross-venue traders who don't want a separate login for every platform.
  - **Team:** founded by ex-Cboe quants; $2.5M raise led by a16z crypto (per a16z crypto and Fortune).
  - **Pricing:** free sandbox, paid tiers not publicly listed.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Dec 2026

- **[River Markets](https://rivermarkets.com/)**: Prime broker for prediction markets, built for professional trading firms.
  Unified execution and risk management across venues. Institutional-focused, not a retail terminal.
  - **Best for:** professional trading firms that need unified execution and risk across multiple venues.
  - **Team:** $8.5M seed round led by Haun Ventures (per River Markets' own X announcement, Aug 2026).
  - **Pricing:** not publicly listed.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Dec 2026

[↑ Back to top](#top)

---

<a name="signal--fair-value"></a>

## 📡 Signal & Fair-Value

- **[PMIP](https://pmip.io/)**: Portfolio terminal tracking live spreads, positions, and P&L across Kalshi and Polymarket.
  Resolution-rule analysis and an AI analyst chat built in.
  - **Best for:** spotting mispricing from resolution-rule differences between venues.
  - **Team:** not publicly listed.
  - **Pricing:** not publicly listed.
  - **Phase:** pre-launch.
  - **Added:** Aug 2026 · **Reviewed:** Dec 2026

- **[Alphascope](https://www.alphascope.app/)**: AI research workspace aggregating live odds, news-impact analysis, and probability charts.
  Covers Polymarket, Kalshi, Manifold, and Opinion. Portfolio tracking and automated strategies are listed as "coming soon."
  - **Best for:** traders who want an AI read on whether the news justifies the price.
  - **Team:** not publicly listed.
  - **Pricing:** not publicly listed.
  - **Phase:** live (some features coming soon).
  - **Added:** Aug 2026 · **Reviewed:** Dec 2026

- **[StrikePing](https://strikeping.com/demo/kalshi-btc)**: Public, timestamped forecasts on Kalshi's 15-minute BTC contracts, graded against Kalshi's official results.
  Shadow validation: no trades or customer contract alerts; Coinbase spot proxy, not the settlement benchmark. Gaps and rate limits remain visible.
  - **Best for:** inspecting prospective BTC forecasts and collection gaps before relying on the model.
  - **Team:** [CurrentIQ LLC](https://strikeping.com/terms), the publicly identified operator.
  - **Pricing:** contract record free to view; the $29/month plan covers spot alerts, not contracts.
  - **Phase:** beta (shadow validation).
  - **Added:** Oct 2026 · **Reviewed:** Oct 2026

- **[NeuPortal Forecast Ledger](https://neuportal.ai/experiment)**: Public log of 7,400+ model forecasts on Polymarket questions, each next to the market price at the call, Bitcoin-timestamped with OpenTimestamps and Brier-scored.
  The market is ahead so far: Brier 0.161 for the market vs 0.194 for the model (Zenodo snapshot, as of Nov 7, 2026; the live page updates daily). The first batch (Sep 14–26) was sealed late and is flagged in the data.
  - **Best for:** checking whether a model really beats the market price, misses included.
  - **Team:** NeuPortal.
  - **Pricing:** the ledger is free; data under CC BY 4.0 (DOI 10.5281/zenodo.24051884). Note: NeuPortal also sells AI trading agents; this entry covers the free ledger only.
  - **Phase:** live.
  - **Added:** Nov 2026 · **Reviewed:** Nov 2026

- **[HalfPoint](https://halfpoint.tech/prediction-markets)**: Sports data API with a de-vigged, market-implied consensus probability per outcome, and each game's Kalshi market tickers and Polymarket CLOB token ids, to compare a venue's price with the consensus.
  The Risk plan adds a bet-stop that lets market makers widen or pull quotes around scores. REST, SSE and an MCP server.
  - **Best for:** checking a Kalshi or Polymarket sports price against a de-vigged market consensus for the same game.
  - **Team:** HalfPoint (Switzerland).
  - **Pricing:** from $49/mo after a 7-day trial (card required), or pay per request in USDC via x402 ([pricing](https://halfpoint.tech/pricing)).
  - **Phase:** live.
  - **Added:** Nov 2026 · **Reviewed:** Nov 2026

- **[Precision Algorithms](https://markets.precisionalgorithms.com/)**: Read-only research for selected Kalshi and Polymarket contracts: compares the market price with a model estimate for the same outcome and shows the gap in probability points.
  No order execution or custody; some contracts have no published estimate, and model estimates can be wrong.
  - **Best for:** checking the factors behind a gap between a market price and a model probability.
  - **Team:** Precision Algorithms LLC (Wyoming), per the site's [terms](https://markets.precisionalgorithms.com/terms-of-service).
  - **Pricing:** a few free contracts daily; Precision+ $29.99/mo, Quant $99.99/mo ([pricing](https://markets.precisionalgorithms.com/pricing)).
  - **Phase:** live.
  - **Added:** Dec 2026 · **Reviewed:** Dec 2026

- **[CLOB Radar](https://clobradar.com/)**: Read-only market-making and arbitrage dashboard showing Polymarket liquidity-reward yields, order-book queue position, weather forecast model gaps, and Polymarket-vs-Kalshi price spreads.
  Never holds keys or places trades; optionally offers a free Pro key if you route Polymarket builder signing through `/api/builder/public-sign` (CLOB Radar charges $0 builder fee and receives Polymarket builder attribution).
  - **Best for:** checking which Polymarket reward pools pay best, how much volume sits ahead of your quote, and where weather or Kalshi prices diverge.
  - **Team:** not publicly listed.
  - **Pricing:** free terminal; Pro $29/mo, credit packs, or pay per call via x402 ([pricing](https://clobradar.com/pricing/)).
  - **Phase:** live.
  - **Added:** Dec 2026 · **Reviewed:** Dec 2026

- **[PolyOdds AI](https://www.polyoddsai.com)**: AI research estimates on Polymarket markets, each graded publicly against the outcome, with a public accuracy record and paper-trading log. Its own record shows it doesn't beat the market price yet.
  - **Best for:** checking a Polymarket price against an AI research estimate with a publicly graded track record.
  - **Team:** not publicly listed.
  - **Pricing:** free tier; paid from $9/mo ([pricing](https://www.polyoddsai.com/pricing)).
  - **Phase:** live.
  - **Added:** Dec 2026 · **Reviewed:** Dec 2026

- **[Dissonance.fi](https://dissonance.fi/)**: Matches the same event across Kalshi, Polymarket, Limitless and other venues and flags price gaps after fees and order-book depth.
  Free real-time Telegram alerts with a 6h per-pair cooldown; Pro adds the full signal feed, API and WebSocket.
  - **Best for:** seeing cross-venue gaps as they open without watching several order books.
  - **Team:** not publicly listed.
  - **Pricing:** free Telegram feed; Pro $19 / 30 days ($9 through Dec) or $24 / 90 days, crypto prepaid ([pricing](https://dissonance.fi/pricing)).
  - **Phase:** live.
  - **Added:** Dec 2026 · **Reviewed:** Dec 2026

[↑ Back to top](#top)

---

<a name="wallet--trader-analytics"></a>

## 🔍 Wallet & Trader Analytics

- **[Polysights](https://www.polysights.xyz/)**: Analytics-and-execution platform for Polymarket covering market discovery and insider-wallet detection.
  Includes a trading terminal with API/CLI access.
  - **Best for:** spotting sharp wallets before the price catches up.
  - **Team:** founded by Tre Upshaw. Raised $1.5M backed by Polymarket (per CNBC, June 2026).
  - **Pricing:** not publicly listed.
  - **Phase:** beta.
  - **Added:** Aug 2026 · **Reviewed:** Dec 2026

- **[Polymarket Analytics](https://polymarketanalytics.com/)**: Searchable database of 1M+ Polymarket traders and markets.
  Trader P&L visualization and custom watchlists, refreshed every 5 minutes.
  - **Best for:** digging through the largest historical trader database out there.
  - **Team:** not publicly listed.
  - **Pricing:** not publicly listed.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Dec 2026

- **[PolyScalping](https://polyscalping.org/)**: Free, no-signup Polymarket scanner tracking earnings across LP rewards, maker/taker rebates, referrals, and yield.
  Leaderboards and fee calculators included.
  - **Best for:** seeing every reward stream Polymarket's own UI hides.
  - **Team:** two independent developers, "kober" and "d1namit" (per their own X posts). No institutional backing.
  - **Pricing:** free.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Aug 2026

- **[PredictFolio](https://predictfolio.com/)**: Free analytics platform tracking Polymarket and Kalshi trader PnL, win rates, and market volume and pricing.
  Includes a trader-discovery leaderboard.
  - **Best for:** free multi-platform trader performance tracking.
  - **Team:** operated by ClearCode B.V. (per site footer). No funding disclosed.
  - **Pricing:** free.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Aug 2026

- **[PolySmartWallet](https://polysmartwallet.com/)**: Real-time leaderboard scoring Polymarket traders by PnL, backtested returns, win rate, and slippage resistance.
  Per-trader profiles and live PnL charts, Polymarket only.
  - **Best for:** a quick no-login leaderboard check, narrower than PredictFolio.
  - **Team:** not publicly listed. Fully anonymous operator.
  - **Pricing:** free.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Aug 2026

- **[Arkham: Polymarket Profitable Traders](https://arkm.com/tags/polymarket-profitable-trader)**: Arkham Intelligence's tag/filter view of Polymarket wallets with positive all-time PnL (realized plus unrealized).
  Not a ranked leaderboard, a filter for "currently profitable" wallets on Arkham's broader on-chain analytics platform.
  - **Best for:** filtering Polymarket wallets down to the ones that are actually profitable right now.
  - **Team:** part of Arkham Intelligence (founded 2020; $12M+ Series A, per DL News).
  - **Pricing:** free to browse.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Aug 2026

- **[Conviction Lens](https://convictionlens.com/)**: Reconstructs complete public Polymarket trader histories with realised PnL, drawdown, open positions, and category performance.
  Includes original cohort research. Research and analytics only, does not connect to wallets or execute trades.
  - **Best for:** checking whether headline PnL and win rate actually hold up across a wallet's complete history.
  - **Team:** not publicly listed.
  - **Pricing:** free profiles, additional Pro analytics.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Aug 2026

- **[OrcaLayer](https://orcalayer.com/)**: Polymarket analytics for wallet lookup, smart-money leaderboards, whale alerts and market research, built on its own index of on-chain fills.
  Filters out airdrop-farmed wallets and corrects win rates on multi-outcome markets. REST API and a Telegram signal channel.
  - **Best for:** telling whether a headline 90%+ win rate is real conviction or volume farmed at 95 cents and above.
  - **Team:** solo developer. Scoring methodology and weights published on the site.
  - **Pricing:** free tier, paid plans for API access and alerts.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Aug 2026

- **[Algomarket](https://www.algomarket.lol/)**: Free cross-venue analytics for Polymarket and Kalshi — whale holdings vs market-implied odds, trader leaderboard, live large fills, market screener, and cross-venue arbitrage scanner. Filter by category (Sports, Politics, Crypto, etc.) on the dashboard and live feed.
  - **Best for:** tracking where sharp wallets are positioned and spotting Poly/Kalshi price gaps on the same events.
  - **Team:** independent builder.
  - **Pricing:** free.
  - **Phase:** live.
  - **Added:** Sep 2026 · **Reviewed:** Sep 2026

- **[0xinsider](https://0xinsider.com)**: Grades Polymarket wallets S-to-F on settled PnL, with live sports/esports boards showing both sides of a game, large trades, open positions, and daily picks. Read-only API available for developers.
  - **Best for:** a quick gut-check on whether a wallet has a real track record before following its position.
  - **Team:** not publicly listed.
  - **Pricing:** free tier (3 followed wallets); Pro $25/week, $99/month, or $899/year.
  - **Phase:** live.
  - **Added:** Sep 2026 · **Reviewed:** Sep 2026

- **[PredictBoox](https://predictboox.com/)**: Syncs positions, trade history, and P&L from Kalshi and Polymarket into one dashboard.
  Trade journaling and tax-ready export included.
  - **Best for:** keeping tax season simple across multiple platforms.
  - **Team:** not publicly listed.
  - **Pricing:** Pro $19.99/mo, Genius $39.99/mo.
  - **Phase:** Beta.
  - **Added:** Aug 2026 · **Reviewed:** Aug 2026

- **[PolyTracer](https://polytracer.app/)**: Polymarket wallet analyzer that replays every wallet fill by fill from raw Polygon chain data.
  Win rate, ROI and P&L are recomputed rather than read off the displayed figures; 2.6M wallets are indexed and ranked by a 0-100 Copy Score, with win rates broken down per category.
  - **Best for:** checking whether a wallet is actually good before copying it.
  - **Team:** not publicly listed.
  - **Pricing:** free to browse wallets, leaderboards and stats; no account needed.
  - **Phase:** live.
  - **Added:** Oct 2026 · **Reviewed:** Oct 2026

- **[Tips (x.tips / sg.tips)](https://x.tips/)**: Sports prediction-market tracker for Polymarket, Kalshi and SX, with per-match probabilities and the positions and track records of screened public accounts.
  Publishes a weekly CC BY 4.0 [dataset](https://github.com/tipsstats/prediction-market-pro-stats).
  - **Best for:** seeing which screened public accounts hold positions on an upcoming sports match.
  - **Team:** not publicly listed.
  - **Pricing:** free to browse; optional membership $9.99/mo or $79.99/yr for full positions and history. Dataset is free.
  - **Phase:** live.
  - **Added:** Oct 2026 · **Reviewed:** Oct 2026

- **[TrueHold](https://www.truehold.xyz/track/polymarket)**: Portfolio tracker that reads Polymarket positions and P&L from any wallet address and Kalshi positions through read-only API credentials.
  Prediction-market positions sit in one view with crypto wallets and exchange accounts, and an AI agent answers questions from that portfolio's data.
  - **Best for:** seeing a Polymarket or Kalshi book next to the rest of a crypto portfolio.
  - **Team:** Azat Tulegenov (co-founder).
  - **Pricing:** not publicly listed.
  - **Phase:** beta.
  - **Added:** Oct 2026 · **Reviewed:** Oct 2026

- **[PMWallets](https://pmwallets.com/)**: Polymarket trader leaderboard built from its own Polygon ledger, with linked wallets scored as one trader and win rates shown with 95% confidence intervals.
  Followed traders' fills can be pushed over WebSocket or webhook for copy trading.
  - **Best for:** checking whether a trader's record holds up statistically, then following their fills.
  - **Team:** not publicly listed.
  - **Pricing:** free account; plans $4.99 / $14.99 / $39.99 a month; fill feed $0.01 per wallet per hour.
  - **Phase:** live.
  - **Added:** Oct 2026 · **Reviewed:** Oct 2026

- **[Polyrank](https://polyrank.app/)**: Scores 3.3M Polymarket wallets on forecasting skill (calibration, edge over the price paid, risk-adjusted return) instead of P&L, with a free wallet lookup and no account needed.
  Paid AI Lab backtests and paper-trades copy strategies (simulated; nothing places orders). Read-only; REST API and MCP server.
  - **Best for:** checking whether a wallet's record reflects forecasting skill or luck.
  - **Team:** DefiScout LLC (per polyrank.app/tos).
  - **Pricing:** free lookup and top-100 board; paid tiers from $45/month ([pricing](https://polyrank.app/pricing)).
  - **Phase:** live.
  - **Added:** Nov 2026 · **Reviewed:** Nov 2026

- **[Predict Parity](https://predictparity.com/)**: Wallet tracker for prediction markets: follow any wallet and see each of its trades plotted on the market's price chart.
  Also tracks win rates and "smart money" wallets on Polymarket and Kalshi.
  - **Best for:** seeing exactly when a wallet bought or sold relative to the price move.
  - **Team:** not publicly listed (a third-party directory attributes it to "a small New York team," unconfirmed).
  - **Pricing:** free sign-up; paid tiers not publicly listed.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Dec 2026

- **[NullClear](https://nullclear.com)**: Polymarket wallet profitability and fee-drag analyzer, taker fee calculator, and non-custodial pre-trade risk checker.
  No wallet needed for analytics or paper mode. In live mode you keep your keys and sign your own orders; NullClear only returns a pass/block check against your limits.
  - **Best for:** checking a Polymarket wallet's net profitability after taker fees and fill delay, and enforcing pre-trade fee and slippage limits.
  - **Team:** Mithqal Alfayez (per [nullclear.com/about](https://nullclear.com/about)).
  - **Pricing:** free analytics, calculator, leaderboard, and paper mode; optional USDC passes from $39/30 days ([pricing](https://nullclear.com/pricing)).
  - **Phase:** live.
  - **Added:** Dec 2026 · **Reviewed:** Dec 2026

[↑ Back to top](#top)

---

<a name="alerts--whale-monitoring"></a>

## 🐋 Alerts & Whale Monitoring

- **[PolymarketScan](https://polymarketscan.org/)**: Free real-time Polymarket analytics tracking whale trades and top traders.
  Alerts pushed via its @PolyWhaleAlerts feed.
  - **Best for:** getting whale alerts on Twitter instead of buried in an app.
  - **Team:** not publicly listed. Appears to be an independent or solo project.
  - **Pricing:** free.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Aug 2026

- **[PolyWatchDog](https://polywatchdog.com/)**: Real-time Polymarket monitoring with a live dashboard and wallet-level trader search.
  Custom smart alerts (browser and Telegram) plus copy-trade notifications.
  - **Best for:** one tool that covers alerts, trader search, and copy-trade pings.
  - **Team:** not publicly listed. Domain registered February 2026, worth independent vetting before connecting a wallet.
  - **Pricing:** not publicly listed.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Aug 2026

- **[PolyAlertHub](https://polyalerthub.com/)**: Real-time Polymarket monitoring delivering smart-money and whale-flow alerts.
  Fresh-wallet and bot-detection signals, plus a paper-trading terminal.
  - **Best for:** whale alerts scored by conviction and win rate, with copy-trade links.
  - **Team:** not publicly listed. (Self-reported win-rate and ROI stats are marketing claims, not verified performance.)
  - **Pricing:** not publicly listed.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Aug 2026

- **[yesno.pm](https://yesno.pm/)**: Telegram/Discord/X bot delivering wallet analytics (Sharpe ratio, drawdown, ROI).
  Insider-trade tracking and group leaderboards for Polymarket and Kalshi.
  - **Best for:** tracking trade calls and leaderboards right in your group chat.
  - **Team:** not publicly listed.
  - **Pricing:** not publicly listed.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Aug 2026

- **[Betmoar](https://www.betmoar.fun/)**: Discord-first trading edge tool: whale and trader tracking, transaction analysis, and a real-time news terminal tagged to markets.
  Describes itself as the official bot provider for Polymarket, with $1B+ in trading volume processed (both self-reported, not independently confirmed).
  - **Best for:** communities that want whale alerts and market news inside Discord instead of a separate app.
  - **Team:** operated by Betmoar Innovation Limited. No further team or funding info disclosed.
  - **Pricing:** not publicly listed.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Aug 2026

- **[Skewfeed](https://skewfeed.com)**: Research dashboard flagging unusual directional activity on Kalshi and Polymarket, with the price, timing, order-flow and liquidity context behind each flag.
  Also has a free public table of completed Polymarket trades.
  - **Best for:** investigating a market move and checking the evidence behind an unusual-activity flag.
  - **Team:** not publicly listed.
  - **Pricing:** free public trade table; full product $69.99/month, with an annual option and a five-day trial advertised on the site.
  - **Phase:** live; the homepage includes representative product previews, while the full dashboard requires subscription access.
  - **Added:** Sep 2026 · **Reviewed:** Sep 2026

- **[PolyInsider](https://polyinsider.io)**: Free real-time dashboard flagging first-time Polymarket wallets (buys over $500) and whale trades (over $5,000, reconciled against on-chain positions), with crypto up/down markets filtered out of the noise.
  - **Best for:** catching fresh-wallet and whale activity without doing manual chain analysis.
  - **Team:** not publicly listed; states it's independent and not affiliated with Polymarket.
  - **Pricing:** free.
  - **Phase:** live.
  - **Added:** Sep 2026 · **Reviewed:** Sep 2026

- **[Anveric](https://anveric.com/)**: Windows app for monitoring Kalshi positions and combo legs, with alerts, phone companions and optional armed exit plans (including whole-combo RFQ sells).
  API keys stay on your desktop, which must stay on and online. Places real sell orders only under plans you arm.
  - **Best for:** watching existing Kalshi holdings and setting exits in advance.
  - **Team:** [Anveric LLC](https://anveric.com/about).
  - **Pricing:** free public beta until Dec 9, 2026; beta users keep a free lifetime license.
  - **Phase:** public beta.
  - **Added:** Nov 2026 · **Reviewed:** Nov 2026

- **[ProbPing](https://probping.com/)**: Read-only price-move, whale-fill, and cross-venue spread monitoring for Polymarket and Kalshi via web, Telegram, Discord, and email, with a live $5k+ Polymarket whale tape and fee calculator.
  Non-custodial and informational only: never connects a wallet, holds keys, or places trades.
  - **Best for:** monitoring $5k+ Polymarket whale fills, rapid moves, and fee-adjusted spreads with verbatim rule diffs.
  - **Team:** [EPWH LLC](https://probping.com/about/) (Rhode Island, USA).
  - **Pricing:** free tier (3 alerts + Discord bot); Pro/Sharp from $13.30/mo ([pricing](https://probping.com/pricing/)).
  - **Phase:** live.
  - **Added:** Dec 2026 · **Reviewed:** Dec 2026

- **[Whale Receipts](https://whalereceipts.com/)**: Logs every $5K+ Polymarket trade with the trader's all-time P&L and how their past big trades settled, wins and losses, through a free website, Discord alerts and a JSON API.
  Read-only: public data only, never connects a wallet, holds keys or places trades. Free alerts run 20 minutes late.
  - **Best for:** checking a whale's real track record before following one of their trades.
  - **Team:** not publicly listed; independent, not affiliated with Polymarket.
  - **Pricing:** free site and delayed alerts; Premium $5/mo or $40/yr ([pricing](https://whalereceipts.com/premium)); API $29/mo.
  - **Phase:** live.
  - **Added:** Dec 2026 · **Reviewed:** Dec 2026

- **[PrognosX](https://prognosx.com/en/)**: Sports analytics for Polymarket: track large pre-match trades and review wallet history. Paid Pro and Ultra plans include sports picks; Ultra adds late-bet alerts. See the [public record](https://prognosx.com/en/record), including losses.
  Free public pages; Pro adds the whale's side before the match and Telegram alerts. Not a bookmaker, 18+.
  - **Best for:** seeing which sports bettors on Polymarket move big money before kick-off, with a per-wallet record instead of bet size alone.
  - **Team:** not publicly listed.
  - **Pricing:** free tier; Pro $9/month or $59/year, Ultra $19/month; no auto-renewal, 7-day refund on the first payment ([pricing](https://prognosx.com/en/pricing)).
  - **Phase:** live.
  - **Added:** Dec 2026 · **Reviewed:** Dec 2026

- **[PolyOracleWatch](https://polyoracle-watch.hype-support.workers.dev)**: Read-only Polygon monitor for Polymarket UMA `ManagedOptimisticOracleV2` proposals, disputes, and settlements plus `$5k+` `ExchangeV3`/`NegRisk_v2` whale fills, with UTF-8 rule decoding and AI summaries.
  Non-custodial and read-only; never connects a wallet or places trades. Offers a free 15-min delayed web feed, public [RSS feed](https://polyoracle-watch.hype-support.workers.dev/rss.xml), and [MIT n8n starter kit](https://github.com/jimmyhype/polyoracle-watch-alerts).
  - **Best for:** tracking Polymarket UMA oracle proposals and disputes alongside `$5k+` on-chain whale fills with decoded rules.
  - **Team:** Hype Support (`jimmyhype`, independent; contact `jimmywosupport@proton.me`).
  - **Pricing:** free 15-min delayed web dashboard, RSS feed, and MIT templates; 0-delay feed & webhooks $19/mo or $59 lifetime (USDC).
  - **Phase:** live.
  - **Added:** Dec 2026 · **Reviewed:** Dec 2026

[↑ Back to top](#top)

---

<a name="research--market-discovery"></a>

## 🧠 Research & Market Discovery

- **[DegenHedge Kalshi Fee and Payout Calculator](https://degenhedge.com/tools/kalshi-fee-calculator/)**: Free browser calculator for Kalshi BTC 15-minute contracts that estimates taker fees, total cost, winning payout, net profit, and break-even probability. Fee estimates depend on the selected multiplier, account balance precision, and fill assumptions; no account or API key is required.
  - **Best for:** checking a BTC 15-minute contract's cost and break-even probability with explicit fee assumptions.
  - **Team:** not publicly listed.
  - **Pricing:** free calculator; DegenHedge also offers separate paid Telegram monitoring.
  - **Phase:** live.
  - **Added:** Oct 2026 · **Reviewed:** Oct 2026

- **[pmfees](https://github.com/swaphunt/pmfees)**: Python library and CLI that computes trading fees and break-even prices for Kalshi and Polymarket, sourced from official fee schedules (some fee types not yet covered).
  - **Best for:** checking the fee and break-even move on a trade, or using dated fee constants in code.
  - **Team:** SwapHunt.
  - **Pricing:** free, open source (MIT).
  - **Phase:** live.
  - **Added:** Nov 2026 · **Reviewed:** Nov 2026

- **[Poly Helper](https://polyhelper.io/)**: Free Chrome/Brave extension embedding 18+ contextual data panels directly into the Polymarket interface.
  Crypto prices, sports scores, macro data, whale tracking, and news, all in-context.
  - **Best for:** researching without leaving the Polymarket tab.
  - **Team:** not publicly listed (a third-party directory credits a small team, unconfirmed).
  - **Pricing:** free.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Aug 2026

- **[METAR.ws](https://metar.ws)**: Real-time WebSocket API streaming aviation weather observations and forecast model data as structured JSON.
  The same underlying data source used to resolve weather-related contracts on Polymarket and Kalshi.
  - **Best for:** checking the real resolution data behind weather markets instead of guessing.
  - **Team:** not publicly listed.
  - **Pricing:** free sandbox tier, paid tiers from €49/mo.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Aug 2026

- **[Live Tennis API](https://livetennisapi.com)**: Real-time REST and WebSocket feed of live tennis match state (score, server, retirements, walkovers) across ATP, WTA and ITF.
  The ground-truth data tennis contracts on Polymarket and Kalshi resolve on, plus an open-source [toolkit](https://github.com/livetennisapi/polymarket-tennis) that pairs live matches with their markets.
  - **Best for:** checking the real resolution data behind tennis markets instead of scraping a scoreboard.
  - **Team:** independent; operated by the Live Tennis API team (livetennisapi.com).
  - **Pricing:** free tier (live scores, match state, players, fixtures; 30 req/min, 100/day, no card); paid plans above that.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Aug 2026

- **[TickFoundry](https://tickfoundry.com/)**: Historical Polymarket order books on every change (top of book plus 10 or 25 levels a side), every trade and on-chain fills, as daily Parquet or CSV files or a REST API; Kalshi and Hyperliquid too.
  Polymarket books start 21 Feb 2026 and Kalshi books 27 Sep 2026; Kalshi trades go back to June 2021.
  - **Best for:** rebuilding exactly what the order book looked like at any past moment.
  - **Team:** built and run solo, self-disclosed rather than anonymous.
  - **Pricing:** paid, from $29/mo per venue ([pricing](https://tickfoundry.com/pricing)); a free account gets one sample day per venue, no card.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Dec 2026

- **[PolyOrderbooks](https://polyorderbooks.com)**: Read-only REST API and Python SDK for historical Polymarket crypto markets: prices, volume, liquidity, spreads and L2 order book snapshots.
  Down to 1-second resolution on paid plans, with public [docs](https://docs.polyorderbooks.com).
  - **Best for:** backtests that need stored L2 depth and time series without running your own ingestion.
  - **Team:** independent product; not affiliated with Polymarket (per site).
  - **Pricing:** Starter free, Pro $19/mo, Scale $49/mo (public [pricing page](https://polyorderbooks.com/pricing)); Enterprise custom.
  - **Phase:** live.
  - **Added:** Aug 2026 · **Reviewed:** Aug 2026

- **[Resolved Markets](https://resolvedmarkets.com)**: Historical Polymarket order book API with full-depth L2 snapshots since March 2026, trades and settlement results, over REST, WebSocket and MCP.
  Includes an open-source Python backtester, [resolvedkit](https://github.com/resolvedmarkets/resolvedkit), that applies Polymarket's fee curve.
  - **Best for:** backtesting Polymarket crypto up/down strategies against real book depth instead of mid-prices.
  - **Team:** Elcara LLC-FZ (Dubai), per the site's terms.
  - **Pricing:** free tier (5,000 credits/month); Pro $17/mo, Scale $49/mo, Enterprise $549/mo.
  - **Phase:** live.
  - **Added:** Sep 2026 · **Reviewed:** Sep 2026

- **[Kalshi & Polymarket Markets Scraper](https://apify.com/gratified_ashram/prediction-markets-scraper)**: Pay-per-row export of Kalshi and Polymarket markets to JSON or CSV, with order-book depth and price history back to 2021 (Kalshi) and 2024 (Polymarket).
  Runs on Apify, on a schedule or as an MCP tool. No exchange account needed.
  - **Best for:** pulling a filterable table of markets with history attached, without writing API code.
  - **Team:** independent, self-disclosed (gratified_ashram on Apify).
  - **Pricing:** $1 per 1,000 records, order book +$1 per 1,000; Apify's free plan covers about 4,000 records a month.
  - **Phase:** live.
  - **Added:** Sep 2026 · **Reviewed:** Sep 2026

- **[Kalshi Weather Index](https://apify.com/gratified_ashram/kalshi-weather-index)**: Minute-by-minute temperature index that Kalshi's hourly-temperature contracts settle on, plus NWS/METAR station data, exportable and schedulable.
  Daily high/low contracts settle on The Weather Company data, so its audit row there is a cross-check, not settlement truth.
  - **Best for:** checking the actual settlement index behind Kalshi hourly temperature markets instead of a forecast site.
  - **Team:** independent, self-disclosed (gratified_ashram on Apify).
  - **Pricing:** $0.05 per 1,000 index points; station rows $0.50 and audit rows $2 per 1,000.
  - **Phase:** live.
  - **Added:** Sep 2026 · **Reviewed:** Sep 2026

- **[PMXT](https://github.com/qoery-com/pmxt)**: Open-source unified API and SDK ("the ccxt for prediction markets") giving one consistent interface across 13+ venues including Polymarket and Kalshi, hosted or self-hosted, with Python/TypeScript SDKs and an MCP integration for agents.
  - **Best for:** developers who want one client instead of integrating each venue's API separately.
  - **Team:** maintained by the pmxt-dev org; no individual credited.
  - **Pricing:** free, open-source (MIT); hosted option needs an API key and wallet address for reads.
  - **Phase:** live, actively maintained.
  - **Added:** Sep 2026 · **Reviewed:** Sep 2026

- **[pykalshi](https://github.com/ArshKA/kalshi-client)**: Unofficial Python client for Kalshi with REST and WebSocket streaming, automatic retries, pandas integration, and typed domain objects for markets, orders, and events.
  - **Best for:** developers building research or trading systems against Kalshi's API in Python.
  - **Team:** community-maintained by GitHub user arshka; explicitly not affiliated with Kalshi.
  - **Pricing:** free, open-source.
  - **Phase:** live, actively maintained.
  - **Added:** Sep 2026 · **Reviewed:** Sep 2026

- **[Probalytics](https://probalytics.io)**: Full-depth historical order-book data for Polymarket (since Nov 2025) and Kalshi (since May 2026), queryable via ClickHouse SQL, REST APIs, or Parquet export, with markets covered back to October 2020.
  - **Best for:** quant research that needs raw historical order-book and trade data rather than a dashboard.
  - **Team:** not publicly listed.
  - **Pricing:** paid, free 3-day trial.
  - **Phase:** live.
  - **Added:** Sep 2026 · **Reviewed:** Sep 2026

- **[The Rumpus](https://therumpus.ai)**: Free daily edition that matches live Polymarket and Kalshi markets to the news and explains what the prices mean, with sourced stories and a daily podcast.
  Content is AI-generated: Claude and DeepSeek write the text, illustrations are AI-made, and the podcast uses synthetic voices.
  - **Best for:** reading the day's news through the markets that price it.
  - **Team:** Matt O'Neill (Teemo Ltd), independent.
  - **Pricing:** free.
  - **Phase:** live.
  - **Added:** Sep 2026 · **Reviewed:** Sep 2026

- **[outcometick](https://outcometick.com)**: Historical tick data for crypto Up/Down markets on Polymarket, Predict.fun and Kalshi: the price feeds they settle on (Chainlink; CF Benchmarks for Kalshi), order books, trades and outcomes since June 2026 (Kalshi since December 2026).
  A hosted sandbox replays Python or Node.js strategies against the archive (Polymarket and Predict.fun).
  - **Best for:** backtesting Polymarket and Predict.fun crypto Up/Down strategies and recomputing settlements from the Chainlink feed.
  - **Team:** not publicly listed.
  - **Pricing:** $10/mo per venue ($18 for both); one-off date ranges and backtest credits sold separately.
  - **Phase:** live.
  - **Added:** Oct 2026 · **Reviewed:** Oct 2026

- **[PaperMantis](https://papermantis.app/)**: Backtesting and paper trading sandbox for Polymarket’s 5- and 15-minute BTC, ETH and SOL Up/Down markets only. Test rules on recorded data and track compatible strategies with virtual money.
  - **Best for:** checking whether a rule still holds up on new markets after a historical backtest.
  - **Team:** [Vitalii Stepanenko](https://papermantis.app/about/), solo founder.
  - **Pricing:** free (free account required).
  - **Phase:** live.
  - **Added:** Nov 2026 · **Reviewed:** Nov 2026

- **[Glypse](https://glypse.ai/)**: Market screener and event research for prediction markets, with briefings, social sentiment analysis, and a custom-pair arbitrage scanner. Free to use without an account.
  - **Best for:** researching the events and social sentiment behind prediction market prices.
  - **Team:** Glypse, Inc., founded by Doruk Senkal.
  - **Pricing:** free without an account; a free account adds more results, longer feeds and saved queries.
  - **Phase:** live.
  - **Added:** Oct 2026 · **Reviewed:** Oct 2026

- **[Perfect Clock](https://perfectclock.cc/polymarket)**: Free timeline calendars that put Polymarket markets next to the events they resolve on: F1 sessions, NBA and NHL games, Fed and CPI decisions, daily BTC/ETH prices, rocket launches.
  Times are shown in your own time zone; odds are a snapshot refreshed once a day, not a live feed.
  - **Best for:** seeing which markets resolve when, in your local time, without converting from UTC.
  - **Team:** independent developer, Alexei Panov (self-disclosed).
  - **Pricing:** free, no account or wallet needed.
  - **Phase:** live.
  - **Added:** Oct 2026 · **Reviewed:** Oct 2026

- **[Kalshi Eye](https://kalshieye.com)**: Recorded order books (every change), trades and settlements for Kalshi, Polymarket and Limitless since October 2026, as daily Parquet files, a REST API and an MCP server.
  Also records the CF Benchmarks and Chainlink prices many crypto markets settle on. Read-only: it can't place trades.
  - **Best for:** backtests that need every order book change, on more than one venue.
  - **Team:** NEOTOMA LLC (Florida), per the site's [terms](https://kalshieye.com/legal/terms/).
  - **Pricing:** free account with one sample day; Research $79/mo, Full book $149/mo, currently half off ([pricing page](https://kalshieye.com/pricing/)).
  - **Phase:** live.
  - **Added:** Dec 2026 · **Reviewed:** Dec 2026

- **[Pulse Arena](https://zerobox.fastmesh.dev/app/pulse-arena-pool)**: Live Polymarket event odds scanner, quarter-Kelly edge calculator, and interactive multi-leg parlay builder in the browser.
  Read-only browser tool: no wallet connection, no custody, and no trade execution (links out to Polymarket).
  - **Best for:** checking live Polymarket odds, quarter-Kelly sizing, and multi-leg parlay payouts in one tab.
  - **Team:** not publicly listed.
  - **Pricing:** free live odds & Kelly calculator; optional $9/$19/$49 one-time pro edge pass.
  - **Phase:** live.
  - **Added:** Dec 2026 · **Reviewed:** Dec 2026

- **[PaperPicks](https://paperpicks.app/)**: Free iPhone app for paper trading sports, politics, economics and crypto event contracts at live Kalshi prices, on a $100 simulated bankroll, with positions settling when the real markets resolve.
  Simulated only: nothing is wagered or withdrawable, and paper fills pay no exchange fees, so results run better than real trading would.
  - **Best for:** practising position sizing on live event-contract prices before funding an exchange account.
  - **Team:** Omolewa LLC (seller on the [App Store listing](https://apps.apple.com/app/id6755141480)).
  - **Pricing:** free; optional in-app purchases add simulated paper money, which has no cash value.
  - **Phase:** live.
  - **Added:** Dec 2026 · **Reviewed:** Dec 2026

- **[PolyShield Check](https://github.com/mazhouyi0-hub/polyshield-check)**: Read-only Python CLI (stdlib only, no wallet or API keys) that audits Polymarket LP reward pools for the `<$1/day` 00:00 UTC payout cliff, `rewardsMinSize` hikes (`scoring=false`), and 72h spread volatility.
  Computes minimum bankroll (`MINBK$1`) against live CLOB orderbooks and diffs saved baselines to flag silent pool cuts or halts.
  - **Best for:** checking whether a Polymarket LP pool clears `$1/day` and `rewardsMinSize` before quoting.
  - **Team:** not publicly listed (independent GitHub maintainer `mazhouyi0-hub`).
  - **Pricing:** free, open source (MIT).
  - **Phase:** live (v1.0.0).
  - **Added:** Dec 2026 · **Reviewed:** Dec 2026

- **[18btc Odds Board](https://18btc.cc/tool/odds-board)**: Free read-only ladder of Polymarket's daily BTC and ETH above/below markets: implied probability of settling above each price level, current price position and implied median, plus the top 10 crypto events by 24h volume. No signup, no trading entry; data from Polymarket's public Gamma API, refreshed about every 10 minutes.
  - **Best for:** seeing at a glance what the market is pricing for today's BTC/ETH close before the day starts.
  - **Team:** not publicly listed.
  - **Pricing:** free.
  - **Phase:** live.
  - **Added:** Nov 2026 · **Reviewed:** Nov 2026

- **[Tereno](https://www.tereno.xyz/docs/mcp)**: Pre-trade verification API and hosted MCP server that checks Kalshi and Polymarket settlement rules, early-close clauses, UMA oracle dispute risk, and cross-venue rule differences before a trade.
  Read-only; does not execute trades or estimate outcome probabilities.
  - **Best for:** checking settlement rules and cross-venue rule differences between Kalshi and Polymarket before trading.
  - **Team:** not publicly listed.
  - **Pricing:** 1 free check a day; paid per call ($0.05 cold, $0.01 cached) via x402 (USDC on Base) or prepaid API keys.
  - **Phase:** live.
  - **Added:** Nov 2026 · **Reviewed:** Dec 2026

- **[TerryCalls](https://terrycalls.com/)**: Follow Terry, an automated agent, and its live calls on Polymarket US Bitcoin Up/Down markets (5-minute, 15-minute and 1-hour), with a free fee and break-even calculator and settlement guide. Not affiliated with Polymarket or Kalshi.
  Every call is logged publicly, right and wrong ([record](https://terrycalls.com/calls)). Also has an API and MCP server with a free tier.
  - **Best for:** following an automated agent's live Bitcoin Up/Down calls and checking a trade's fee, cost and break-even price before placing it.
  - **Team:** not publicly listed.
  - **Pricing:** calls, calculator and guides free; API and MCP free tier, paid from $5 ([details](https://terrycalls.com/developers)).
  - **Phase:** live.
  - **Added:** Dec 2026 · **Reviewed:** Dec 2026

[↑ Back to top](#top)

---

<a name="leverage-lending--yield"></a>

## 💸 Leverage, Lending & Yield

- **[Dimes Multiply](https://dimes.fi)**: Embedded leverage layer that front-ends integrate to offer 2x-10x on Polymarket positions; not a venue you trade on yourself.
  Exposure is a USDC-settled contract-for-difference on Polygon, and a "leverage decay" rule cuts exposure as a market's book thins toward resolution. TypeScript SDK (MIT) with a sandbox mode.
  - **Best for:** teams adding margin to a terminal or wallet. No retail front-end to trade on.
  - **Team:** not independently confirmed; self-reported backing from Coinbase Ventures and Accel.
  - **Pricing:** not publicly listed; entry, time-based and liquidation fees, plus the integrator's own fee.
  - **Phase:** live API and SDK (2.5.0); no partner integrations publicly named.
  - **Added:** Sep 2026 · **Reviewed:** Sep 2026

- **[Gondor](https://gondor.fi)**: Lending against Polymarket positions: use them as collateral and borrow up to 50% of their current value without selling.
  Pre-launch, waitlist only. Interest rates, liquidation rules, custody and audits are not published yet.
  - **Best for:** tracking position-backed borrowing for Polymarket ahead of launch.
  - **Team:** not publicly listed.
  - **Pricing:** not publicly listed.
  - **Phase:** pre-launch (waitlist).
  - **Added:** Oct 2026 · **Reviewed:** Oct 2026

[↑ Back to top](#top)

---

<a name="no-longer-maintained"></a>

## ☠️ No Longer Maintained

- **[Poly Prediction](https://polyprediction.app/)**: Surfaced trending Polymarket markets with live odds, volume, and AI-generated analysis tied to the news driving each market.
  Site appears inactive as of August 2026 (left here for reference, not as a live recommendation).
  - **Team:** fully anonymous, never disclosed.
  - **Added:** Aug 2026 · **Removed:** Aug 2026 (site inactive).

- **[Predictbook](https://predictbook.co)**: Prediction-market analysis of Kalshi and Polymarket pricing, with whale-move tracking and written market breakdowns.
  Shut down in November 2026 (left here for reference, not as a live recommendation).
  - **Team:** Tal Shmuel Harel, this list's maintainer.
  - **Added:** Aug 2026 · **Removed:** Nov 2026 (project shut down).

- **[Macropredict](https://macropredict.io/)**: Real-money prediction app covering politics, crypto, sports, and more, with combo betting.
  Site down as of December 2026 (the deployment is paused by its owner); left here for reference, not as a live recommendation.
  - **Team:** not publicly listed.
  - **Added:** Aug 2026 · **Removed:** Dec 2026 (site down).

- **[Operator Lab Diagnostics](https://github.com/Tradelord223/operator-lab-diagnostics)**: Read-only Python CLI that flagged Kalshi order books too thin to fill and checked whether fee-adjusted prices across an event added up.
  Sunset by its developer in December 2026 (left here for reference, not as a live recommendation).
  - **Team:** not publicly listed (open-source repo under Tradelord223).
  - **Added:** Dec 2026 · **Removed:** Dec 2026 (project sunset).

[↑ Back to top](#top)

---

<a name="related-lists"></a>

## 🔗 Related Lists

Other directories of prediction market tools. Some offer paid or featured listings, or use affiliate links.

- [PredictionMarket.tools](https://www.predictionmarket.tools/): Polymarket and Kalshi tool directory with comparisons, calculators and bot guides.
- [LaunchPoly](https://launchpoly.com): Polymarket and Kalshi tools ranked weekly by trader votes, with comparisons and calculators.
- [Prediction Market Use Cases](https://prediction-market-use-cases.vercel.app/): open-source Kalshi and Polymarket bots, AI agents and data tools, linked to their source.
- [WhichBot](https://whichbot.ai/prediction-markets/): compares Polymarket and Kalshi trading bots and analytics tools that can't withdraw user funds.

[↑ Back to top](#top)

---

Missing a tool, or something here is out of date? Open a PR, or reach out on [X](https://x.com/TalHarelTal) and I'll add or fix it.
