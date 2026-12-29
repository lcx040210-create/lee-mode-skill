# Blast radius and explain the number

Merged from pstack's blast-radius skill and its explain-the-number principle.
Trigger: a small-looking change about to ship, a diff nobody trusts, or any
measured number about to be reported to Lee or published.

## Blast radius

Listing callers is not the job; grep does that in a second. The job is the
breakage grep will not show: the JSON an API returns, a wire format, another
system reading the same bytes, a feature flag, code three hops downstream, a
scheduled job sharing the same route, an account state the change assumes.

1. Read the change. What it adds, changes and deletes, including the part the
   diff does not spell out.
2. Find the one fact it is safe because of. Most risky-looking changes are
   safe because of a single fact. Spend the time there, not on a long list
   of maybes.
3. Look where grep stops. Read the source of what you call, its pinned
   version, and when things actually run: order, timing, retries, timezones.
4. Rate each risk honestly: how likely, how bad, how to check. Confirmed
   risks and checked-and-cleared risks are separate lists. Cite a real file
   and line; a search that finds nothing is still an answer. Never invent a
   caller or an API.
5. Prove the one fact by running real code. A writeup that sounds right is
   worthless; it reads as convincing whether or not it is true.

How sure are you, weakest to strongest: you said so; you pointed at the line;
you walked the failure step by step and it does not reach; you ran it; you
reproduced it in the running system. State where each load-bearing fact
stopped. Unproven gets written as unproven.

Reply: what it does, the one safety fact with its proof level, risks,
cleared, and the cheapest check that catches the real bug before shipping.

## Explain the number

Before trusting, reporting or acting on a measured number (a speedup, a
count, a rate, a price, an engagement figure, an eval result):

1. Name what the number actually measured: the instrument, the window, the
   population, the denominator. A rate without its denominator is a guess.
2. Find what limits it. The bottleneck, the quota, the sample size, the
   selection effect. If the limit is the instrument, the number describes
   the instrument, not the work.
3. Rule out the boring explanations first: stale data, wrong timezone,
   double counting, a changed definition, a test that measured a cache.
4. Report the number with its source, timestamp and limits in the same
   breath. Volatile numbers get refreshed before Lee acts or publishes.
5. Never cite an illustrative number from a source post or guide as measured
   data. Illustrative stays labeled illustrative.
