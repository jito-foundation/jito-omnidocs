---
title: Getting started
subtitle: Integration and onboarding path for market maker teams.
---

# Getting started

## Getting Enrolled

Jito manages enrollment; there is no self-serve registration API. For each market, provide:

| Field | What to provide |
| --- | --- |
| Signing pubkey | The pubkey of the keypair your transactions will be signed with (up to 64 per program) |
| Program ID | The Solana program your market update instruction targets |
| Market account | The writable market account pubkey your transactions update (up to 256 per program) |
| Update mode | `single_market` (one market per transaction) or `multi_market` (one instruction updates several markets) |
| Seqno offset | Byte offset within your instruction data where the sequence number begins |
| Seqno length | `8` for a u64 or `4` for a u32, little-endian |
| Seqno indexed from end | Optional: read the offset backwards from the end of the instruction data. The seqno starts at `data_len - offset`, so a u64 in the last 8 bytes is offset `8`. Use this when its position from the start varies |
| Seqno XOR mask | Optional: a mask XOR'd against the decoded value |
| Account filter | Optional additional account used to disambiguate markets |

If you would like to get enrolled, please fill out this [form](https://forms.gle/b4eTh2tD97rTnA2x9).

> **One seqno position per program.** If you send more than one instruction type, each must carry the seqno at the enrolled offset. Otherwise BAM reads the wrong bytes, treats those updates as stale or duplicate, and they lose maker priority.

### Configuration requirements

Jito checks every configuration on-chain before enrolling or changing it, and may re-check it later. A configuration that fails is not enrolled.

- **Program:** deployed and executable on the network you are enrolling on. Mainnet and testnet are configured separately.
- **Market accounts:** each must be owned by the enrolled program, normally as a PDA. Markets are matched by exact pubkey, so new markets must be added to your configuration.
- **Accounts not yet created:** each market account should exist when you request enrollment. If one will be created later, say so in your request.
- **Signer:** a plain wallet, owned by the System Program, that pays the transaction fee. It can't also be one of your market accounts, and it can be enrolled for only one program.
- **Retired markets and signers:** ask Jito to remove them when you stop using them.

### Am I enrolled?

> **Important:** anything using port `9090` for the BAM node API should use
> `9443` instead. `9443` is the TLS version of the BAM node API, and `9090` is
> scheduled to be removed on February 1, 2027.

Every BAM node publishes its live enrollment config, including each enrolled program's signers, markets, seqno layout and the current CU-price floor (`minimum_maker_lamports`, in lamports per CU). Query any node from the [BAM node registry](#finding-bam-nodes) by IP over HTTPS:

```sh
curl -sS https://63.254.180.11:9443/api/v1/mpp/config
```

### Checking a transaction before you send it

Packets that fail validation are silently discarded. To find out why, run a transaction through the same validation path:

```sh
curl -X POST https://<node-ip>:9443/api/v1/mpp/simulate \
  -H 'content-type: application/json' \
  -d '{"transaction":"<base64-encoded VersionedTransaction>"}'
```

An accepted transaction returns `{"status": "valid", "seqno": "..."}` with the seqno the node extracted; a rejected one returns `{"status": "invalid", "error": "..."}`. See [what each error means](/bam/maker-plugin/debugging#simulate-errors). It does not execute the transaction or check its signature. Check that the returned seqno is the one you wrote: that confirms your offset.

The `config`, `simulate` and `validators` endpoints on each node share a limit of 1 request per second per IP. Requests over the limit get HTTP 429, so space out your calls.

If a transaction passes here but doesn't land where you expect, see [Debugging](/bam/maker-plugin/debugging).

---

## Transaction Format

Legacy, v0 and v1 (SIMD-0385) transactions are supported. The price floor is the same for all of them, 1 lamport per compute unit, but it is read from a different place:

| Version | Max size | Where the priority fee is read from |
| --- | --- | --- |
| Legacy / v0 | 1,232 bytes | A `SetComputeUnitPrice` instruction of at least 1,000,000 micro-lamports |
| v1 | 4,096 bytes | The message header: `priority_fee_lamports` must be at least 1 lamport × `compute_unit_limit`, and `compute_unit_limit` must be set and non-zero |

**Lookup tables:** list every account you write to directly in the transaction. A v0 transaction that writes to an account through an address lookup table is rejected.

In a v1 transaction, `priority_fee_lamports` is a total, not a per-CU price, and Compute Budget instructions do not count toward the floor. In a legacy or v0 transaction you can usually leave out `SetLoadedAccountsDataSizeLimit`: maker updates are scheduled first whatever their score. Large v1 transactions can exceed the network's packet size (often about 1,500 bytes), and a UDP datagram that gets fragmented may be lost on the way.

### Canonical structure (legacy and v0)

```
Transaction {
    signers: [ <enrolled_signing_keypair> ],
    instructions: [
        SetComputeUnitLimit { units: <your_cu_limit> },
        SetComputeUnitPrice { micro_lamports: >= 1_000_000 },   // 1 lamport/CU floor
        MarketUpdateInstruction {
            program: <enrolled_program_id>,
            data: [
                <...prefix bytes...>,
                <seqno as u64 little-endian at configured offset>,
                <...suffix bytes...>
            ],
            accounts: [
                { pubkey: <enrolled_signer>,  signer: true,  writable: false },
                { pubkey: <market_account>,   signer: false, writable: true  },
                ...
            ]
        }
    ]
}
```

### Sending protocol

Send raw wire-format Solana transactions as **UDP datagrams** to the PTPU socket.

| Parameter | Value |
| --- | --- |
| Protocol | UDP (raw datagrams, no framing) |
| Encoding | Standard Solana wire format |
| Port | **5012** |
| Destinations | `<ip>:5012` for every node in the [BAM node registry](#finding-bam-nodes) |

Jito recommends sending to every node in the registry, which needs no leader-tracking logic. Fetch the registry every 60 seconds so your destinations follow nodes as they join, drain or fail over. [jito-labs/mpp-sender](https://github.com/jito-labs/mpp-sender) is a working Rust example that targets upcoming BAM leaders instead.

### Finding BAM nodes

The BAM node registry publishes the list of healthy BAM nodes that are accepting traffic:

| Network | Registry |
|---|---|
| Mainnet | `https://mainnet.registry.bam.jito.wtf/v1/nodes` |
| Testnet | `https://testnet.registry.bam.jito.wtf/v1/nodes` |

List every PTPU destination:

```sh
curl -sS https://mainnet.registry.bam.jito.wtf/v1/nodes | jq -r '.nodes[] | "\(.ip):5012"'
```

- **Use each node's `ip`.** Ignore `grpc_port`; it is the validator port. The PTPU is on UDP 5012 and the HTTP API (`/api/v1/mpp/config`, `/api/v1/mpp/simulate`, `/api/v1/validators`) is on `https://<ip>:9443`.
- **Connect to the HTTP API by IP.** Each node's TLS certificate names its IP address, so an HTTPS request to a DNS name fails the certificate check. Use normal certificate verification; no pinning or custom CA is needed.
- **Targeting the leader's node (optional).** Look up the leader in `https://explorer.bam.dev/api/v1/validators` and match its `bam_node_connection` to a `region` in the registry. That value reflects the validator's connection within about the last minute and does not predict a switch.

The PTPU, wire format, enrollment and fee floor are unchanged. The `<region>.{mainnet,testnet}.bam.jito.wtf` names and plain HTTP on port 9090 keep working until **February 1, 2027**, when they are retired. Each regional name now points at a single node in its region, so sending to them alone misses nodes.

There is no connection handshake. Send and forget. Retransmitting the same packet within the 370ms deduplication window is safe — duplicates are filtered at no cost. For a newer update, send a new transaction with a higher seqno rather than retransmitting.

### Blockhash

Refresh your blockhash with `getLatestBlockhash` well inside its 150-slot validity window, which is about 30 seconds at today's 200 ms slots. Transactions that fail the age check are dropped silently during buffering.

---

## Seqno Strategy

The seqno determines which update survives coalescing within a batch. Rules:

- **Always increase seqno for newer data.** The buffer keeps only the highest seqno per market. A lower seqno than one already buffered will be dropped.
- **Per-market coalescing.** Coalescing is independent per market account, so one counter that rises over time works for every market.
- **Unique per transaction in `multi_market` mode.** If two buffered transactions for your program carry the same seqno, only the latest is kept, even if they update different markets.
- **No gap requirement.** Any monotonically increasing scheme works (increment by 1, by microseconds, etc.).
- **Always rising.** The highest seen seqno carries over between auction rounds and resets only when the BAM node has no upcoming leader slots to serve. Use a source that keeps rising across restarts.

**Recommended:** Unix timestamp in microseconds (`u64`, 8-byte width).
