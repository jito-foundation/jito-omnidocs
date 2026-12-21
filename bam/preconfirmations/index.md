---
title: Preconfirmations
subtitle: The stream of transactions BAM has sent to the leader to execute, published before shreds.
---

# Preconfirmations

BAM Preconfirmations are a stream of the transactions a BAM Node has dispatched
to the current leader, published before those transactions are shredded and
propagated across the network. They are distributed through Helius and
Triton. For the launch announcement, read
[BAM preconfirmations are live](https://bam.dev/blog/bam-preconfirmations-are-live/).

- **Consuming the stream** (trading desks, searchers, apps):
  [Searchers](/bam/preconfirmations/searchers)
- **Connecting straight to BAM Nodes** with an approved key:
  [Direct stream](/bam/preconfirmations/direct-stream)
- **Running a BAM validator**: [Validators](/bam/preconfirmations/validators)

## What a preconfirmation is

When a BAM Node schedules a batch, it dispatches the batch to the leader for
execution. Dispatching is what triggers publication of the batch's transactions
on the preconfirmation stream. The node does not wait for the leader to confirm,
so subscribers see transactions further upstream than any shred-based feed.

- **It is scheduled work, not a guess.** The transaction has won its place in
  BAM's auction and is on its way to the leader, in that order. Pending work that
  has not been scheduled is never streamed.
- **It is not a commitment from the leader.** Dispatched work can still miss the
  slot, for example when it reaches the leader too late.
- **It is not finality.** The leader can still skip its slot, or the block can
  land on a fork. Confirm landing on your own RPC.
- **It only covers BAM leaders**, and only those that have not opted out.
  Non-BAM leaders produce no preconfirmations.

Work dispatched near the end of a leader's slot is the most likely to miss it. For
that work, the node waits and publishes only once the leader has committed.

## How a preconfirmation reaches a subscriber

1. A BAM-enabled validator comes up on the leader schedule; the BAM Node
   receives orderflow and schedules it.
2. The BAM Node dispatches the scheduled transactions to the leader for
   execution.
3. As it dispatches them, the BAM Node streams the preconfirmations out to
   co-located distributors.
4. Distributors receive the preconfirmations and serve them to their
   subscribers.
