# crosscarry-lab: Why I Centered Multi-Bot Consolidation Around Redis Snapshots and Strict Boundaries

`crosscarry-lab` started by merging separate trading bots—kimchi premium, new-listing hedging, manual/reserved spot-futures hedging, and funding monitoring—into a single Go server.  
At first, putting everything into one process sounded like an easy way to simplify operations.  
In practice, once multiple strategies shared one codebase, the hardest problem was no longer the trading logic itself—it was **multiple modules independently calling the same exchange APIs and WebSockets and interpreting the same state differently**.

What I cared about most while rebuilding this system was the following:

- making every strategy and dashboard view read from one shared state (Redis snapshots) without introducing a separate RDB
- eliminating duplicate API and WebSocket calls while keeping unavoidable exceptions explicitly allowlisted
- never letting a failed fetch or missing field look like a real `0` balance
- refusing to guess and retry when an order response is lost
- enforcing architecture boundaries through automated static code checks rather than documentation alone

In that sense, this project was less about adding more alpha strategies and more about building **a disciplined shared foundation where multiple exchanges and strategies could coexist safely**.

## 1. Why I centered the system on Redis shared snapshots without a separate DB

This system intentionally does not run a relational database.  
Order books, spreads, funding rates, account snapshots, open orders, and listing slots change continuously in real time, and a lightweight shared in-memory store fit that lifecycle far better.

I consolidated all polling loops and WebSocket feeds across six exchanges (Upbit, Bithumb, Binance, Bybit, OKX, and Hyperliquid) into **one single collector per data surface**, writing latest snapshots into **Redis**.

The rule became simple:

- Strategies and the Next.js dashboard do not query exchanges directly; they read shared snapshots back from Redis.
- Opening more browser tabs or adding more strategy consumers never increases exchange call frequency.
- Only narrow, file-allowlisted exception paths (such as pre-order verification when a snapshot alone is insufficient) are allowed to make direct exchange API calls.

Once this boundary was in place, both rate-limit spikes and screen-vs-strategy mismatches became controllable at the source.

## 2. Why I separated kimchi, listing, and hedge workflows while sharing slots

Even inside one server, different trading modes need different levels of operator control:

- **Kimchi arbitrage**: Monitors domestic (Upbit/Bithumb) vs. global spreads and executes automatically in the backend. It has no separate manual control page and **shares the same 5 execution slots with Listing** so two strategies never collide on capital or exposure.
- **Listing auto-hedge**: Crawls Upbit and Bithumb announcements to detect new listings and surfaces them on the `Listing` view. When triggered under configured switches and budgets, it **automatically opens a hedged position (spot buy + futures short) across Binance and Bybit** within the 5-slot cap.
- **Hedge console**: Lets the operator pick any coin and spot/futures venue pair (for example, `BTC` on Binance Spot / Bybit Futures), attach live order books and real-time spot-futures spread tracking, and run target-gap reservations, limit orders, manual dual-leg entries/exits, or quantity alignment.

Keeping automated strategies and interactive hedging distinct in the UI while sharing the underlying data plane and slot boundaries made live operation far clearer.

## 3. Why I separated balance values from fetch health

One of the most dangerous bugs in automated trading is when "I failed to fetch the balance" silently turns into "the balance is `0`."

If a transient API error or an unsupported exchange field is coerced to `0`, capital calculations break and the bot can enter duplicate positions or misjudge hedges.

In the shared account snapshot board, I separated the last known value from the current fetch status:

- A real `0` is only trusted when confirmed by a healthy fetch.
- On transient failure, the UI keeps showing the last good value with an error label while new entries pause conservatively.
- Prolonged staleness combined with failure is escalated into a fault state so expired credentials never hide behind "just delayed."
- Missing or uncomputable fields remain empty/unconfirmed rather than turning into `0`, blocking new entries.

From my perspective, a system that honestly stops when uncertain is far safer than one that keeps trading on fabricated zeros.

## 4. Why open-order tracking became a WS–API hybrid

Relying on a single channel for open orders always left a gap:

- Per-symbol HTTP API polling lags behind real fills and hits rate limits as symbols grow.
- Re-querying the API on every WebSocket event explodes API usage during bursts of fills.
- WebSocket alone has no initial snapshot on startup and cannot recover events missed during disconnects.

I moved to **one account-wide open-order owner (`O(1)` API calls)**: Private WebSocket handles real-time updates, while full HTTP API snapshots run only on startup, reconnect, 60-second reconciliation, and right before orders.

To seal the overlap window between the two channels:

- Right before an API snapshot starts, a temporary buffer captures arriving WebSocket events and replays them in order once the snapshot lands.
- Comparisons rely strictly on **local receive timestamps** (avoiding exchange clock skew), and **terminal order records** block delayed past packets from resurrecting filled or canceled orders.

## 5. Why lost order responses never auto-retry and restarts always land OFF

A timeout or lost response after submitting an order is neither success nor failure.  
Blindly retrying risks duplicate orders; automatically unwinding risks opening an unintended opposite exposure.

Order outcomes are strictly classified into `not_sent`, `sent`, or `unknown`.  
In `unknown`, automatic retries and automatic unwinds are prohibited, and new entries for that session stop until resolved.

Restart behavior follows the same conservative bias:

- Every restart forces the new-listing entry switch to `OFF`.
- Interactive hedge tracking sessions are not blindly restored; the server re-reads live exchange state cleanly.
- Sub-minimum residual quantities caused by venue step-size differences are preserved with cost basis instead of being rounded away to `0`.

## 6. Why I enforced architecture boundaries with static code checks

Under time pressure, it is always tempting to sneak in "just one quick direct API call."  
Writing architectural rules in documentation was never enough—even I would eventually violate them weeks later.

So I codified the boundaries into automated static code tests: blocking forbidden cross-plane imports, preventing strategy packages from importing exchange transports, enforcing the signed-API file allowlist, freezing public data owners, and banning direct browser-to-exchange WebSocket connections.

Observability follows the strict containment rule `Discord alerts ⊂ System Feed ⊂ structured logs`, ensuring silent failures cannot masquerade as healthy operation.

## Closing thoughts

The biggest lesson from `crosscarry-lab` was that when consolidating trading bots, the real bottleneck is rarely the math—it is **maintaining a single source of truth and clear failure boundaries**.

- Centering the runtime on Redis shared snapshots (without a separate DB) cleanly separated data collection from decision-making.
- Separating values from fetch status prevented automation from acting on misleading zeros.
- Combining WebSocket and HTTP API meant sealing their overlap window with buffering and local timestamps.
- Structural boundaries only survive if breaking them fails the test suite.

In that sense, `crosscarry-lab` was less about chasing speed and more about building **a unified, boundary-enforced state model for multi-exchange automation**.
