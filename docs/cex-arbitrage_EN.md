# cex-arbitrage: Why I Designed This Bot Conservatively

`cex-arbitrage`, as a strategy category, is not something novel.  
But turning that kind of idea into a structure that can actually run 24/7 is a completely different problem.  
This project was closer to building a conservative automation system that could control unexpected states and repeated bad reactions than to building a bot that simply enters as soon as a condition appears.

What I cared about most while building the bot was the following:

- not overreacting to invalid or misleading conditions
- not continuing automatically when the system enters an unexpected state
- making the system understandable to the operator even when running 24/7
- treating repeated bad entries and state corruption as greater risks than missing some opportunities

In that sense, this bot was designed to be closer to **controlled automation** than to maximizing alpha.

## 1. Why I started with polling instead of WebSocket

At first, I was not sure how much load my environment could reliably handle.  
So rather than adding streaming logic and more complex state management from the start, I wanted to first verify whether a 0.5-second polling loop was already sufficient for operational use.

This decision was not only about saving compute.

A polling-based structure made it easier to:

- control when calculations happen
- interpret logs
- trace failures more simply
- integrate naturally with false positive filtering

The first problem I wanted to solve in this bot was not latency.  
It was operational manageability and debuggability.

## 2. Why I added cooldown

One of the things I wanted to avoid was having the system react too many times to the same condition.

This could happen because of another runtime, another bot, another IP, or simply because the same condition stayed visible long enough to trigger repeated reactions in a short period of time.

So cooldown was not added because it was elegant.  
It was added as a safeguard against duplicate and excessive reactions.

For me, it was more important to reduce repeated bad actions than to catch one more opportunity.

## 3. Why I chose stopping over auto-recovery in unexpected states

When the bot entered an unexpected state, I made it block new entries and move into an error state.

That state was not cleared automatically.  
Instead, it had to be reviewed and released manually from the dashboard.

The reason was simple.

What I considered more dangerous than temporary opportunity loss was the bot continuing to enter positions while incorrectly assuming that its internal state was still trustworthy.

If the system was already in a hedged state, I judged that requiring operator acknowledgement before resuming was safer than attempting aggressive auto-recovery.

## 4. Why I designed separate false positive filtering

In illiquid assets, a condition can appear valid simply because someone briefly sweeps part of the order book.

But in many of those cases, the opportunity is not really tradable:
size may not be available,
the condition may not persist,
or it may disappear immediately.

So I did not want the bot to trust a single hit too quickly.

Instead, a condition had to be confirmed repeatedly within a bounded observation window before it was allowed to pass.  
This was managed in a bounded `n-of-k` form.

I also did not treat every asset the same way.  
More liquid assets were handled with looser confirmation, while thinner assets were treated more strictly.

In other words, I cared less about catching a condition quickly and more about allowing through only conditions worth reacting to.

## 5. Why I treated transfer feasibility as part of the execution path

In this bot, asset transfer was not an afterthought.

Withdrawal network availability and deposit/withdrawal status on both sides were part of determining whether the trade path was actually real.

So I did not make entry decisions based only on price conditions.  
I also checked whether the transfer path was currently valid.

Instead of trusting a single route, I chose to validate multiple network candidates in a predefined order.

For me, a price path alone was not enough.  
An opportunity only counted as real if the settlement path was real as well.

## 6. Why I managed global control state explicitly

Global constraints such as cooldown, max trade gating, and in-flight restrictions are meaningless if they are not enforced consistently.

So in this bot, I managed those constraints through explicit shared control state, and used atomic/CAS-style handling to reduce duplicate execution and race conditions.

What I wanted was not clever control.  
I wanted a structure where it was always clear whether a new action was allowed or not.

## 7. Why I added rollback

If a condition breaks or an error occurs in the middle of a trade flow, leaving partially progressed state behind can be more dangerous than rejecting the flow early.

So when intermediate steps failed, the bot was designed to return to a known-good state as much as possible.

What mattered more to me was not forcing every opportunity to completion, but keeping the internal state of the system trustworthy.

## 8. Why I put heavy emphasis on logging and Discord alerts

In this bot, logging was not just record-keeping.  
It was an incident analysis tool.

So I logged as much detail as I reasonably could, rotated files by both size and time, and limited retention to what was operationally useful.

I also did not treat alerts as simple notifications.

Instead, I used Discord alerts and logs as input for statistics and used those statistics to refine thresholds and safeguards over time.

In that sense, observability was not an extra feature.  
It was part of the feedback loop used to strengthen the system.

## 9. Why I chose not to open-source the skeleton structure

At one point, I considered organizing this project into a public skeleton and releasing it.

But I do not think we live in a time when people fail to build these systems because they do not know the strategy category itself.

In fact, once the basic runtime structure, control flow, validation stages, and safeguard layout are exposed, modern AI tools can significantly reduce the cost of replication.

I believed the core value of this project lay less in the strategy label itself and more in the way the system was structured to run reliably 24/7.

So in this document, I chose to leave behind the design principles and operational judgments, while not exposing the actual skeleton code or any directly reproducible structure.

## Closing

`cex-arbitrage` was not designed to be the most aggressive automated trading bot.

What I cared about more while building it was:

- reducing repeated bad reactions
- filtering false positives
- not continuing automatically in unexpected states
- evaluating execution together with transfer feasibility
- making the system understandable and intervenable for the operator

That is why this bot is closer to a **conservative 24/7 automation system** than to a fast-entry execution engine.