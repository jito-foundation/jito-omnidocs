---
title: Multi-market updates
subtitle: How coalescing works when one instruction updates several markets.
---

# Multi-market updates

A multi-market update is one instruction that writes several market accounts. It
lets you update many markets for one base signature fee. Your program must be
enrolled in `multi_market` mode.

## The rule

In each auction round, a transaction is scheduled only if it carries the highest
seqno seen so far for **at least one** of the market accounts it writes. The
transactions that remain are scheduled in ascending seqno order.

Give every transaction its own seqno. If two buffered transactions for your
program share one, only the latest is kept, even if they write different markets.

## Examples

**Seqno 1 is dropped:** a higher seqno exists for every account it writes.

| Seqno | Accounts written | Scheduled |
| --- | --- | --- |
| 1 | A | No |
| 2 | B, C | Yes |
| 3 | A, B | Yes |

**Seqnos 2 and 3 are dropped:** seqno 4 covers every account they write.

| Seqno | Accounts written | Scheduled |
| --- | --- | --- |
| 1 | A | Yes |
| 2 | B, C | No |
| 3 | B, C, D | No |
| 4 | B, C, D, E | Yes |

**All are scheduled:** each has the highest seqno for at least one account.

| Seqno | Accounts written | Scheduled |
| --- | --- | --- |
| 1 | A, B, C | Yes |
| 2 | C, D, E | Yes |
| 3 | E, F | Yes |

In the last example, account C is written by seqno 1 and then by seqno 2. The
newest value still wins, because transactions run in ascending order.
