# hyper-trade: Why I Solved PostgreSQL Bottlenecks and Execution Safety First in Copy Trading

`hyper-trade` is a Node.js + PostgreSQL backend that watches public Hyperliquid wallet fills in real time and executes copy orders across Coinone (KRW spot) and Binance (USDT futures).

On paper, the strategy is simple: rank profitable wallets and mirror their position changes.  
Once I scaled the data to 100,000 wallets and wired it into live exchange execution, however, the real challenge was no longer the ranking formula—it was **handling large-scale PostgreSQL reads, lock contention, and write bursts without blocking order execution or sending duplicate orders**.

What I cared about most while building this system was the following:

- ensuring large wallet-selection, startup-recovery, and activity-update workloads never stall live order transactions
- drawing a clean line between memory cache and PostgreSQL instead of preloading everything blindly on startup
- never mixing source wallet statistics with my own exchange execution and settlement state
- preventing duplicate orders at the database and pre-dispatch layers even across lost responses or restarts
- keeping operator controls (exchange OFF, manual close) conservatively scoped so they never liquidate unrelated holdings

In that sense, this project was less about "copying trades as fast as possible" and more about building **a backend where heavy analytics and conservative order execution coexist safely on one PostgreSQL database**.

## 1. Why PostgreSQL query and lock bottlenecks came before strategy tweaks

With a small set of wallets, loading candidate combinations into Node.js memory to sort and update them worked fine.  
The moment I ran isolated load tests at 100,000 wallets (~670,000 candidate combinations), the bottleneck surfaced immediately:

- Daily wallet selection pulled all **670,000 candidate rows** into application memory and took **7.37–7.58 seconds**.
- Wide locks during the apply phase risked blocking concurrent live order transactions sharing the same database.

The real issue was not micro-tuning one query—it was **redrawing the boundary between what PostgreSQL should filter and what the application should hold**.

## 2. Why I moved 100k-wallet selection to DB window functions and minimal-lock batches

Across the 8 coin/direction pools (`BTC/ETH/SOL/XRP × LONG/SHORT`), the application only ever needed the top 25 candidates per pool plus any rows already tracked or holding active responsibility.

I redesigned the selection pipeline in two steps:

- **In-DB filtering with window functions**: Using PostgreSQL `row_number()` partitioned by pool, the database returns only the top 25 and currently tracked/active rows, eliminating the 670k-row transfer and in-app sort.
- **PK-ordered minimal locks + optimistic-version batch `UPDATE`**: The apply transaction locks only the rows whose status actually changes in deterministic primary-key order and updates them in one batch guarded by version checks.

In isolated 100,000-wallet load tests, selection time dropped roughly **10× from 7.5s to 0.77s (`0.746–0.771s`)**, while concurrent order updates stayed at **p95 `3.3–3.4ms`**.

## 3. Why I stopped preloading 800k rows on startup

To keep live order checks fast, the server maintains an in-memory cache restored from PostgreSQL on startup.  
Initially, startup recovery copied **800,000 rows** including untracked combinations that were never needed for live orders.

That caused **21+ second startup delays and out-of-memory (OOM) pressure** before the server could even resume.

I narrowed startup preloading to **active responsibility only**:

- Startup cache recovery loads only currently tracked combinations or those with open positions/cleanup obligations.
- Untracked analytics are kept out of resident memory and fetched via targeted single-row queries only when needed.

A cache does not become safer or faster by holding everything—it becomes reliable when it holds only what execution actually depends on.

## 4. Why wallet activity updates moved to sorted locks and conditional batches

During active trading bursts on Hyperliquid, updating each wallet's last-active timestamp became a write storm:

- Issuing one transaction per address update flooded PostgreSQL with small writes.
- Concurrent updates locking addresses in inconsistent orders risked deadlocks.
- Even when the timestamp did not advance, bumping the `version` column triggered unnecessary optimistic-lock conflicts.

I buffered events briefly in memory to keep only the latest timestamp per address, acquired row locks in **ascending address order** (eliminating deadlocks), and ran a **single conditional batch `UPDATE`** that only writes rows where the incoming timestamp is strictly newer.

This collapsed per-address writes into a single batch transaction (`3 → 1`) and drove duplicate writes and no-op version increments down to **zero**.

## 5. Why source stats and execution state stay separate, and DB constraints guard duplicates

Copy trading constantly tempts you to blur two different realities:

- **Source wallet reality**: Hyperliquid historical stats and observed fills (gross source metrics)
- **My exchange reality**: Actual fills, holdings, fees, and settled PnL on Coinone (KRW spot LONG) and Binance (USDT futures LONG/SHORT)

Mixing the two corrupts performance reporting and leads to double-processing after reconnects.  
Both the backend and the UI (`Tracked Wallets` vs. `Live Trading`) keep source stats and realized net results strictly separate, and remaining execution quantity is always derived from **target quantity minus confirmed exchange execution**.

On the order path, I backed application checks with database invariants:

- Order intent and slot reservation are committed in a short PostgreSQL transaction before any HTTP POST leaves the server.
- `UNIQUE(account_id, client_order_id)` and conditional unique indexes (one active slot/coin per account) enforce uniqueness at the schema layer.
- Right before sending, ownership, freshness, and exchange-ON state are rechecked synchronously; if an HTTP response is lost, the server never blindly retries and instead reconciles with the exchange using the same `client_order_id`.

## 6. Why exchange OFF and manual close have conservative boundaries

The two operator actions most likely to cause accidental damage were toggling an exchange OFF and manually closing a position:

- **Exchange OFF**: Turning an exchange off means "stop opening new or additional entries," not "panic-liquidate existing positions." Existing open positions retain their orderly exit/cancellation path while new entries are blocked immediately.
- **Manual close**: Treating an account's entire available balance as closable would sell unrelated holdings. Manual close is restricted strictly to the selected trade's managed quantity and explicitly permitted residuals, and unsettled closes stay in `pending settlement` rather than polluting completed trade stats.

## Closing thoughts

The main lesson from `hyper-trade` was that database performance and execution safety share the same root principle: **strictly bounding scope**.

- Limiting queries, startup preloads, and batch writes to only the rows that truly matter solved latency, OOM, and lock contention together.
- Keeping source signals separate from exchange execution state kept quantities trustworthy across disconnects.
- Database constraints and intent-first commits proved far more reliable than ad-hoc application guards.
- Operator controls should default to conservative boundaries so routine actions cannot cause unintended liquidations.

In that sense, `hyper-trade` was less a simple copy-trading script and more **a backend engineering exercise in PostgreSQL bottleneck optimization and safe order execution**.
