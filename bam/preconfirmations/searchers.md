---
title: Searchers
subtitle: What a preconfirmation gives a subscriber, and how to start consuming the stream.
---

# Preconfirmations for Searchers

A preconfirmation is a transaction that BAM has **dispatched to the current
leader** to execute, in a known order, published before the leader shreds the
block. Subscribers see what the rest of the slot is building on earlier than any
shred-based feed. Early testing with distribution partners measured a
**p50 advantage of 5–10ms** over their existing shred streams.

## What you get

Each update carries one transaction:

- the leader **slot** and the serialized **transaction**;
- the batch it was scheduled in (`sequence_id`) and its position within that
  batch (`bundle_position`);
- how many transactions that batch has (`bundle_length`);
- whether the batch is all-or-nothing (`is_revert_on_error`);
- optionally, whether the transaction executed successfully
  (`execution_success`), when that is known;
- the `stage`: `PRECONF_STAGE_DISPATCHED` for most updates, or
  `PRECONF_STAGE_COMMITTED` for work sent near the end of the leader's slot.

These are the fields BAM Nodes publish. Your distribution partner may serve them
in a different form.

## What it is, and what it is not

- **Scheduled work, not a guess.** A transaction appears only after BAM has
  scheduled it and dispatched it to the leader. Pending work that has not been
  scheduled is never streamed.
- **Not a commitment from the leader.** Dispatched work can still miss the slot,
  so not everything you see will land.
- **Not finality.** The leader can still skip its slot or land on a fork.
  Confirm landing on your own RPC.
- **No reordering.** Seeing a transaction early tells you what the slot is
  building on; it does not let anyone reorder or front-run that transaction
  within its batch.
- **BAM leaders only.** Non-BAM leaders, and BAM validators that have opted
  out, produce no preconfirmations. The
  [BAM explorer](https://bam.dev/explorer/) shows the current share of
  network stake running BAM.

## How to start consuming preconfirmations

Access is through Jito's distribution partners, who handle pricing, billing,
onboarding and support. You do not need an account with Jito, and Jito does
not sell the stream directly.

- **Helius:** [pre-confirmations documentation](https://www.helius.dev/docs/pre-confirmations/overview)
- **Triton:** [customer onboarding](https://customers.triton.one/onboarding/)

Your partner's documentation covers their endpoint, authentication and message
format.

## Connecting straight to BAM Nodes

Approved keys can also read the gRPC stream straight from BAM Nodes. See
[Direct stream](/bam/preconfirmations/direct-stream) for how to connect,
authenticate and read updates.
