---
title: How BAM schedules transactions
subtitle: Block Engine regions, bundle checks, scoring, auction rounds and what to optimize as a sender.
---

# How BAM schedules transactions

This page covers how a transaction or bundle reaches a BAM Node, how BAM ranks
it, and what you can do to land more often. For the longer read, see the blog
post [How BAM Schedules Transactions](https://bam.dev/blog/how-bam-schedules-transactions/).

![Inside a BAM Node: inputs are filtered, buffered, ranked in auction rounds, executed by Wavefront and sent to the leader](/bam/images/scheduling-overview.png)

## Tips for senders

- **Right-size your compute.** Set an accurate compute-unit limit and lower
  your loaded-accounts-data-size limit. Over-requesting lowers your score.
- **Tip with a top-level System Program `Transfer`** to a Jito tip account.
  Tips sent through CPI or `TransferWithSeed` do not count toward your score.
- **Pay both a tip and a priority fee on bundles.** BAM counts both. The Block
  Engine auction counts only the tip.
- **Send to the right region.** With a Block Engine key, use the Block Engine
  region [paired with the leader's BAM region](#block-engine-regions). With
  [DBI](/bam/dbi), send to the leader's BAM Node.
- **Aim for the round, not the microsecond.** Arriving 200 µs earlier in the
  same round changes nothing. Missing the round costs you the round.
- **Don't send duplicates.** They are removed at several stages.
- **Watch the per-account limit.** On a hot account, a smaller compute
  footprint lets more of your transactions fit.
- **Use a staked connection for the TPU.** Unstaked traffic is throttled first
  under load.

## How work reaches a BAM Node

### Transactions

A validator connected to BAM advertises its BAM Node's TPU address in gossip,
so transactions sent directly to the leader reach the BAM Node first. If the
validator disconnects or the node becomes unhealthy, the validator goes back to
advertising its own TPU.

The node runs a QUIC TPU with stake-weighted quality of service. It removes
duplicates, drops transactions that were already processed or whose blockhash
has expired, verifies signatures, then validates, scores and queues what is
left.

### Bundles

Bundles reach a BAM Node in two ways: through the Block Engine, or directly with
[Direct Bundle Ingest (DBI)](/bam/dbi).

### Block Engine regions

**In short:** with an authorized Block Engine key, submit to the Block Engine
region paired with the upcoming BAM leader's region. That is the fastest path:
your bundle is sent straight to the BAM Nodes in that region.

| Block Engine region | BAM regions it sends bundles straight to |
|---|---|
| Amsterdam | Amsterdam (`ams`) |
| Dublin | Dublin (`dub`) |
| Frankfurt | Frankfurt (`fra`), Šiauliai (`sqq`) |
| London | London (`lon`) |
| New York | Newark (`ewr`), Ashburn (`iad`), Pittsburgh (`pit`) |
| Salt Lake City | Salt Lake City (`slc`), Dallas (`dfw`), Los Angeles (`lax`), Seattle (`sea`) |
| Singapore | Singapore (`sin`), Hong Kong (`hkg`) |
| Tokyo | Tokyo (`tyo`) |

Bundles still reach BAM leaders in every other region, but they go through Block
Engine processing first, which adds latency. What happens next depends on the
tip:

| Tip | Reaching BAM leaders in other regions |
|---|---|
| 0.01 SOL or more | Sent to every BAM region once the Block Engine has simulated the bundle |
| Less than 0.01 SOL | Competes with other bundles in the Block Engine first. Only winners are forwarded |

For example, if you submit to Tokyo and the leader is on `sin`, your bundle takes
this slower path. Submit to Singapore instead.

"Authorized" means a UUID or gRPC key that Jito has provisioned. Bundles sent
without one always go through Block Engine processing first.

To find the leader's region, look up the validator in
[`https://explorer.bam.dev/api/v1/validators`](https://explorer.bam.dev/api/v1/validators).
The first part of `bam_node_connection` is the region: `tyo-mainnet-bam-1-tee`
is `tyo`.

## Bundle checks

A bundle must pass these checks before it can compete:

1. **A BAM leader is close.** Bundles are buffered only just before and during a
   connected BAM leader's slots. At other times they are dropped.
2. **Shape.** One to five transactions, each with a valid signature.
3. **Validation.** Every transaction must have a usable blockhash or nonce,
   resolvable lookup tables and valid account locks. Bundles must not reference
   validator vote accounts, validator identities or authorized voters.
4. **`jitodontfront` rules.** See [Sandwich mitigation](https://docs.jito.wtf/lowlatencytxnsend/#sandwich-mitigation).
5. **Fee payer.** The fee payer must be able to pay.
6. **Simulation.** Every transaction must succeed, or the whole bundle is
   dropped.

The Block Engine requires a minimum tip of 1,000 lamports. DBI has
[no minimum](/bam/dbi#tips-and-fees).

## Scoring

Transactions and bundles compete on one score, the validator's revenue per unit
of estimated cost:

```
priority = reward × 1,000,000 / (cost + 1)
```

![One score for transactions and bundles: reward divided by estimated cost](/bam/images/scheduling-score.png)

### Reward

| | Single transaction | Bundle |
|---|---|---|
| Fees | Priority fee in full, plus 50% of the base signature fee | The same, summed over every transaction |
| Tips | Not counted | Lamports sent to a Jito tip account by a top-level System Program `Transfer`, summed over the bundle |

BAM ranks work before executing it, so it only counts tips it can read directly
from the transaction. The leader still receives other tips if the bundle lands,
but they do not improve its rank.

### Cost

Cost is an estimate made when the transaction arrives, not a simulation result.

| Component | Cost |
|---|---|
| Signatures | 720 CU per signature; precompile signatures cost more |
| Write locks | 300 CU per writable account |
| Instruction data | 1 CU per 4 bytes |
| Execution | Your requested compute-unit limit |
| Loaded account data | 8 CU per 32 KiB of your loaded-accounts-data-size limit |

Legacy and v0 transactions that set no limits get defaults: 200,000 CU for each
instruction that isn't a builtin program, and 64 MiB of loaded account data. v1
transactions set both limits in the message header, and an unset value means 0.

**Example.** A transaction has one signature, two writable accounts and about
100 bytes of instruction data. It pays a 5,000-lamport base fee and a
2,000-lamport priority fee, so its reward is 4,500 lamports.

| | Default limits (200k CU, 64 MiB) | Right-sized (60k CU, 256 KiB) |
|---|---|---|
| Estimated cost | 217,729 | 61,409 |
| Score | 20,667 | 73,277 |

The payment is the same and the score is about 3.5 times higher. Two of the
right-sized transactions in a bundle with a 50,000-lamport tip have a reward of
59,000, a cost of about 122,818 and a score of about 480,000.

### Order

BAM repeatedly compares the best waiting transaction with the best waiting
bundle and takes the higher score. A tie goes to the bundle. Arrival time does
not break ties.

Two things are scheduled ahead of this comparison: BAM's own clock transaction
and [Maker Plugin](/bam/maker-plugin/how-it-works) updates.

## Auction rounds

BAM groups work into rounds of **40 ms**, about five per 200 ms slot. Everything
that is waiting when a round starts competes on score alone.

![One 200 ms slot has five 40 ms rounds, and capacity is released across the slot](/bam/images/scheduling-rounds.png)

- Work that arrives during a round waits for the next one. It then competes with
  what is left from earlier rounds.
- There is one exception. At the very end of a leader's last slot, new arrivals
  can still join the current round, unless the next leader also runs BAM.
- The Block Engine's own auction is separate and runs every 50 ms.

### Slot pacing

BAM releases the block compute limit and the per-account write limit steadily
across the slot, and finishes slightly early so work has time to reach the
leader. On a busy oracle or pool, everyone shares the same per-account limit, so
score decides who gets it.

If large bundles hold the block behind this schedule, BAM can pause bundles for
part of a round and fill with single transactions until it catches up.

## Execution

BAM executes ranked work speculatively before sending it to the leader. Its
execution engine, Wavefront, builds a graph of account conflicts in priority
order. Work on unrelated accounts runs in parallel, and work that touches the
same accounts runs in rank order. Bundles always execute on their own.

The leader receives the result as an ordered stream, with each bundle as one
all-or-nothing batch.
