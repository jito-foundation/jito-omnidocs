---
title: Debugging
subtitle: Find out what happened to a maker transaction.
---

# Debugging

## Start here

1. **Check enrollment.** Your signer, program and markets should appear in
   [`/api/v1/mpp/config`](/bam/maker-plugin/getting-started#am-i-enrolled).
2. **Check the transaction.** Run it through
   [`/api/v1/mpp/simulate`](/bam/maker-plugin/getting-started#checking-a-transaction-before-you-send-it)
   and confirm that the returned seqno is the one you wrote.
3. **Look up what happened** with the transaction endpoint below.

## Simulate errors

`simulate` reports the first check that failed, so fix it and run it again.

| `error` | What to do |
| --- | --- |
| `signer is not enrolled` | The fee payer must be your enrolled signer. Check that you are enrolled on this network |
| `invalid signer count: expected 1, got N` | Use exactly one signer |
| `instruction writes to unauthorized account <pubkey>` | Write only to your enrolled markets and your signer. This applies to every instruction |
| `transaction does not write to an enrolled writable market account` | Mark the market account as writable. Read-only references don't count |
| `single-market transaction writes to multiple enrolled writable market accounts` | Your program is enrolled in `single_market` mode. Write one market per transaction, or ask Jito to change the mode |
| `instruction account index out of bounds` | You are writing to an account through an address lookup table. List it directly in the transaction |
| `transaction contains instruction from disallowed program` | Use only your enrolled program, Compute Budget and the System program |
| `market oracle update instruction not found` | Add an instruction for your enrolled program |
| `seqno range out of bounds` | The instruction data is too short for the enrolled seqno offset |
| `compute unit price below configured minimum` | Raise the priority fee to the [price floor](/bam/maker-plugin/getting-started#transaction-format), or add it if it is missing |

These errors point to a problem with your enrollment, not your transaction.
Contact Jito if you see one: `no program mapping for signer`,
`no oracle account filters configured for program`,
`seqno memcmp not configured for signer/market pair` or
`seqno length must be 4 or 8 bytes, got N`.

A transaction that BAM cannot read returns HTTP 400 instead of 200.

## Look up a transaction

```http
GET https://explorer.bam.dev/api/v1/mpp/transaction?txSignature={signature}
```

```sh
curl -sS "https://explorer.bam.dev/api/v1/mpp/transaction?txSignature=<your-signature>" | jq .
```

The response is an array of events, oldest first. Events are kept for about one
month.

```json
[
  {
    "timestamp": 1777396897285,
    "signature": "8Y99GGBg8u4nqLuVSdyCiooc1vGJtwXEd2MQxmAnj9u2GaSznoDxhYuH9m5z1P4UTrb6YGNjpFFGHNkLwUvJvtn",
    "slot": 416263413,
    "event_type": "received",
    "event_status": "Ok(())",
    "entrypoint": "ptpu",
    "batch_uuid": "96c3c20a-12d6-4059-b17b-742334fad3c6"
  },
  {
    "timestamp": 1777396897309,
    "signature": "8Y99GGBg8u4nqLuVSdyCiooc1vGJtwXEd2MQxmAnj9u2GaSznoDxhYuH9m5z1P4UTrb6YGNjpFFGHNkLwUvJvtn",
    "slot": 416263413,
    "event_type": "forwarded",
    "event_status": "",
    "entrypoint": "",
    "batch_uuid": "96c3c20a-12d6-4059-b17b-742334fad3c6"
  },
  {
    "timestamp": 1777396897320,
    "signature": "8Y99GGBg8u4nqLuVSdyCiooc1vGJtwXEd2MQxmAnj9u2GaSznoDxhYuH9m5z1P4UTrb6YGNjpFFGHNkLwUvJvtn",
    "slot": 416263413,
    "event_type": "commit_attempted",
    "event_status": "COMMITTED",
    "entrypoint": "",
    "batch_uuid": "96c3c20a-12d6-4059-b17b-742334fad3c6"
  }
]
```

| Field | Meaning |
| --- | --- |
| `timestamp` | Unix time in milliseconds |
| `slot` | The leader slot |
| `event_type` | `received`, `forwarded` or `commit_attempted` |
| `event_status` | The result, on `received` and `commit_attempted` events |
| `entrypoint` | How the transaction arrived, on `received` events. `ptpu` is the Plugin TPU; any other value is another path, such as the normal TPU |
| `batch_uuid` | The batch it was scheduled in. May be `null` |

This endpoint only covers transactions that passed the Plugin TPU's checks. It
is for debugging, and is limited to 250 requests per 10 seconds.

### Reading the result

| What you see | What it means |
| --- | --- |
| An empty array | No node accepted it on the Plugin TPU. It failed validation, was lost on the way, or arrived when the node had no current or upcoming leader slot. Transactions older than about a month also return this |
| `received` but not `forwarded` | It was not sent to the leader. Often it arrived too late in the leader's rotation, or a newer update replaced it |
| `commit_attempted` with `COMMITTED` | It landed. It may still have failed in your program, so check it on-chain |
| `commit_attempted` with another status | The leader did not include it. The status is the reason |

Common reasons are `ALREADY_PROCESSED`, `BLOCKHASH_NOT_FOUND`,
`OUTSIDE_LEADER_SLOT`, `POH_TIMEOUT`, `ACCOUNT_NOT_FOUND`,
`INVALID_ACCOUNT_FOR_FEE`, `WOULD_EXCEED_MAX_ACCOUNT_COST_LIMIT` and
`MAX_LOADED_ACCOUNTS_DATA_SIZE_EXCEEDED`.

## Look up a batch

Use the `batch_uuid` and `slot` from the transaction events to see when the
batch opened and closed.

```http
GET https://explorer.bam.dev/api/v1/mpp/batch/{slot}/{batch_uuid}
```

```json
[
  {
    "slot": 425651119,
    "batch_uuid": "1ef30c93-2a2c-466d-9f63-210d81a9446d",
    "batch_start_time": 1781136355462961432,
    "batch_end_time": 1781136355473540361
  }
]
```

Both times are Unix time in **nanoseconds**. Transaction events use milliseconds.

## Landed without maker priority

If you send the same transaction to the Plugin TPU and the normal TPU, the
normal copy can land even when the maker copy was dropped. It then competes on
fees, and a tipped bundle can get ahead of it. Usual causes:

- **The wrong seqno bytes.** A second instruction type puts the seqno at a
  different offset, so BAM reads a constant or an old value. Compare the seqno
  from `simulate` for each instruction type.
- **A stale or repeated seqno.** See
  [Seqno strategy](/bam/maker-plugin/getting-started#seqno-strategy).
- **It missed the round.** Maker transactions wait for the next 40 ms round.
