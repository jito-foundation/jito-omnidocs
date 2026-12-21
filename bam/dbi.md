---
title: DBI
subtitle: Direct Bundle Ingest — send bundles straight to a BAM Node over JSON-RPC or QUIC.
---

# BAM Direct Bundle Ingest (DBI)

BAM Direct Bundle Ingest (DBI) lets an approved searcher or application send
bundles straight to a BAM Node over JSON-RPC or QUIC, without routing through
the Block Engine. It removes the Block Engine hop, for senders who want the
shortest path to BAM leader slots. Access is allowlisted.

## Using a Block Engine key instead

You do not need DBI to reach BAM leaders. **With an authorized Block Engine key,
submit to the Block Engine region paired with the upcoming BAM leader's region
for the fastest path.** Each Block Engine region sends bundles straight only to
its paired BAM regions: see the
[region table](/bam/scheduling#block-engine-regions).

Bundles for leaders in other regions still work, but they go through Block Engine
processing first, which adds latency. Tips under 0.01 SOL also compete there
before being forwarded.

## Get Access

DBI is allowlisted, and in this early phase of the rollout new users are
added gradually. Apply with the
[DBI access form](https://form.typeform.com/to/tQDIpkYh). Approvals aren't
immediate; Jito will contact you when your key is ready, so you don't need to
follow up in a new ticket. A Block Engine UUID or gRPC key does not grant DBI
access. DBI credentials are issued separately.

## Transports

> **Important:** anything using port `9090` for the BAM node API should use
> `9443` instead. `9443` is the TLS version of the BAM node API, and `9090` is
> scheduled to be removed on February 1, 2027.

| | JSON-RPC | QUIC |
|---|---|---|
| Endpoint | `https://<node-ip>:9443/api/v1/bundles` | `<node-ip>:11228` |
| Request | Standard `sendBundle` with `{"encoding": "base64"}` | One bundle per unidirectional stream, ALPN `solana-tpu` |
| Credential | Jito-issued UUID in the `x-jito-auth` header | Jito-allowlisted Ed25519 keypair |
| Response | A bundle ID (32 bytes, base64) | A stream acknowledgment only, no bundle ID |

- **The two credentials are separate.** A JSON-RPC UUID cannot authenticate
  QUIC, and a QUIC keypair cannot authenticate JSON-RPC. A JSON-RPC request
  without a valid UUID is answered with HTTP 401.
- New or changed access can take up to 80 seconds to reach every BAM node.
- For QUIC, use a dedicated keypair. It needs no SOL and should be neither
  your fee payer nor a trading wallet. Share only its public key with Jito.
- JSON-RPC accepts only `base64` encoding.
- `<node-ip>` is a node's `ip` from the [BAM node registry](#finding-bam-nodes).
  Both transports use TLS; JSON-RPC runs over HTTPS on port 9443, so your
  UUID is never sent in plaintext.

## Finding BAM nodes

The BAM node registry publishes the list of healthy BAM nodes that are
accepting traffic. It is refreshed every 60 seconds.

| Network | Registry |
|---|---|
| Mainnet | `https://mainnet.registry.bam.jito.wtf/v1/nodes` |
| Testnet | `https://testnet.registry.bam.jito.wtf/v1/nodes` |

```sh
curl -sS https://mainnet.registry.bam.jito.wtf/v1/nodes | jq .
```

```json
{
  "generated_at": "2026-12-09T18:05:30.64027Z",
  "nodes": [
    { "ip": "63.254.180.11", "grpc_port": 50056, "region": "sea-mainnet-bam-1-tee" },
    { "ip": "63.254.180.13", "grpc_port": 50056, "region": "sea-mainnet-bam-2-tee" }
  ]
}
```

- **Connect by IP, not by hostname.** Each node's TLS certificate names its IP
  address, so an HTTPS request to a DNS name fails the certificate check. Use
  normal certificate verification; no pinning or custom CA is needed.
- **Ignore `grpc_port`.** It is the validator port. DBI uses 9443 (JSON-RPC)
  and 11228 (QUIC).
- **Fetch the list every 60 seconds** and use each node's `ip`.
- **Send to the leader's node, or to every node.** Look up the leader in
  [`https://explorer.bam.dev/api/v1/validators`](https://explorer.bam.dev/api/v1/validators)
  and match its `bam_node_connection` to a `region` in the registry. That value
  reflects the validator's connection within about the last minute and does
  not predict a switch. Sending to every node needs no leader tracking.

### Migrating from regional hostnames

The `<region>.mainnet.bam.jito.wtf` names and plain HTTP on port 9090 keep
working until **February 1, 2027**, when they are retired. Regional names
also no longer cover every node: each points at a single node in its region.

| | Before | After |
|---|---|---|
| JSON-RPC | `http://sea.mainnet.bam.jito.wtf:9090/api/v1/bundles` | `https://63.254.180.11:9443/api/v1/bundles` |
| QUIC | `sea.mainnet.bam.jito.wtf:11228` | `63.254.180.11:11228` |

## Send over JSON-RPC

Send one to five signed transactions, base64-encoded, in bundle order:

```sh
curl -sS https://<node-ip>:9443/api/v1/bundles \
  -H 'content-type: application/json' \
  -H 'x-jito-auth: <your-uuid>' \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "sendBundle",
    "params": [
      ["<base64-signed-transaction-1>", "<base64-signed-transaction-2>"],
      { "encoding": "base64" }
    ]
  }'
```

```json
{ "jsonrpc": "2.0", "id": 1, "result": "<base64-bundle-id>" }
```

The bundle ID decodes to 32 bytes. Some tools show the same 32 bytes as hex.

### JSON-RPC errors

| Response | Meaning |
|---|---|
| HTTP 401 | The `x-jito-auth` UUID is missing or not recognized |
| HTTP 429 | You are over your key's [rate limit](#rate-limits) on this node |
| HTTP 503 | The node can't check credentials right now. Try another node |
| Error `-32700` or `-32600` | The body is not valid JSON, or not a valid request |
| Error `-32601` | The method is not `sendBundle` |
| Error `-32602` | A bad bundle: not one to five transactions, wrong encoding, or a transaction that is too large or malformed |
| Error `-32000` | The node's bundle queue is full or unavailable |

The `-32xxx` errors arrive in a JSON-RPC body with HTTP status 200, so check the
body as well as the status.

## Send over QUIC

1. Connect to `<node-ip>:11228` with ALPN `solana-tpu`. Present a self-signed
   X.509 client certificate built from your allowlisted Ed25519 keypair, the same
   way a Solana TPU client does.
2. Open one unidirectional stream per bundle, write one frame, and finish the
   stream.
3. Wait for the stream to close. If the node does not stop it with an error code,
   the bundle is acknowledged.

### Frame format

A frame is a 26-byte header followed by the signed transactions, back to back, in
bundle order. Integers are little-endian.

| Bytes | Field | Value |
|---|---|---|
| 0–3 | Magic | ASCII `BAMB` |
| 4 | Version | `0` |
| 5 | Reserved | `0` |
| 6 | Transaction count | `1` to `5` |
| 7 | Header size | `26` |
| 8–15 | Reserved | `0` |
| 16–25 | Transaction lengths | Five `u16` values, in bytes. Unused entries are `0` |
| 26 onward | Transactions | The raw signed transactions |

### Rust example

```toml
[dependencies]
anyhow = "1"
quinn = { version = "0.11", default-features = false, features = ["runtime-tokio", "rustls-ring"] }
solana-keypair = "3.1.2"
solana-tls-utils = { version = "3.1.9", features = ["agave-unstable-api"] }
tokio = { version = "1", features = ["macros", "net", "rt-multi-thread", "time"] }
```

```rust
use std::{net::SocketAddr, sync::Arc, time::Duration};

use anyhow::{bail, ensure, Result};
use quinn::{crypto::rustls::QuicClientConfig, ClientConfig, Endpoint};
use solana_keypair::Keypair;

const HEADER_SIZE: usize = 26;

/// `transactions` are signed, serialized transactions in bundle order.
fn encode_frame(transactions: &[Vec<u8>]) -> Result<Vec<u8>> {
    ensure!((1..=5).contains(&transactions.len()), "expected 1 to 5 transactions");
    let mut frame = Vec::new();
    frame.extend_from_slice(b"BAMB");
    frame.extend_from_slice(&[0, 0, transactions.len() as u8, HEADER_SIZE as u8]);
    frame.extend_from_slice(&[0; 8]);
    for tx in transactions {
        // v1 transactions start with 0x81 and may be larger.
        let limit = if tx.first() == Some(&0x81) { 4_096 } else { 1_232 };
        ensure!((1..=limit).contains(&tx.len()), "bad transaction size");
        frame.extend_from_slice(&(tx.len() as u16).to_le_bytes());
    }
    frame.resize(HEADER_SIZE, 0);
    for tx in transactions {
        frame.extend_from_slice(tx);
    }
    Ok(frame)
}

/// `node` is `<node-ip>:11228`. `credential` is your allowlisted keypair.
pub async fn send_bundle(
    node: SocketAddr,
    credential: &Keypair,
    transactions: &[Vec<u8>],
) -> Result<()> {
    let frame = encode_frame(transactions)?;

    let (certificate, key) = solana_tls_utils::new_dummy_x509_certificate(credential);
    let mut tls = solana_tls_utils::tls_client_config_builder()
        .with_client_auth_cert(vec![certificate], key)?;
    tls.alpn_protocols = vec![b"solana-tpu".to_vec()];

    let mut endpoint = Endpoint::client("0.0.0.0:0".parse()?)?;
    endpoint.set_default_client_config(ClientConfig::new(Arc::new(
        QuicClientConfig::try_from(tls)?,
    )));
    let server_name = solana_tls_utils::socket_addr_to_quic_server_name(node);

    tokio::time::timeout(Duration::from_secs(10), async {
        let connection = endpoint.connect(node, &server_name)?.await?;
        let mut stream = connection.open_uni().await?;
        stream.write_all(&frame).await?;
        stream.finish()?;
        if let Some(code) = stream.stopped().await? {
            bail!("node stopped the stream with code {code}");
        }
        connection.close(0u32.into(), b"done");
        Ok(())
    })
    .await??;
    endpoint.wait_idle().await;
    Ok(())
}
```

In production, keep the connection open and send each bundle on a new stream.

### QUIC connection closed with code 2

A QUIC connection closed with application error code 2 means the keypair is
not allowlisted, or its access has not been activated yet. If you have just
been approved, reconnect after activation (allow up to 80 seconds). The same
close code is also used when connections from one IP arrive too fast, so
reconnect with backoff rather than in a tight loop.

## Rate limits

DBI keys have their own rate limit, applied separately at each BAM node, so
sending to several nodes doesn't share one budget. Requests over the limit get
HTTP 429 on JSON-RPC; on QUIC, excess packets are dropped. Your limit is set
when your key is issued.

## Tips and fees

DBI does not enforce a minimum tip or priority fee. BAM ranks bundles by
reward per estimated compute unit (tips plus priority fees), so a bundle that
pays neither has nothing to win the auction with, and in practice will not land
when there is competition. Only tips sent with a top-level System Program
`Transfer` count. See [Scoring](/bam/scheduling#scoring).

## What happens to a DBI bundle

1. You submit one to five fully signed transactions, in bundle order.
2. The BAM Node verifies the signature on every transaction.
3. The bundle is simulated. Only bundles in which every transaction succeeds
   move forward.
4. Survivors enter BAM's auction and are ranked by
   [score](/bam/scheduling#scoring): fees and Jito tips over estimated compute
   units, the same as other BAM work.
5. Winners go to the current BAM leader as one atomic batch. If any
   transaction fails at execution, the whole bundle reverts.

You keep the usual bundle properties: pre-execution privacy, revert
protection, and all-or-nothing execution.

## Transaction versions

Both transports accept legacy, v0 and v1 (SIMD-0385) transactions, and one
bundle may mix them. The node reads each transaction's version from its bytes;
there is no request option for version or size.

| | Legacy / v0 | v1 (SIMD-0385) |
|---|---|---|
| Max serialized size | 1,232 bytes | 4,096 bytes |
| First wire byte | Signature count | `0x81` |
| Address lookup tables | v0 only | Not supported |
| Max accounts / instructions / signatures | Bounded by size | 64 / 64 / 12 |
| Compute budget settings | `ComputeBudget` instructions | Message header |

For v1 transactions:

- Set both the compute-unit limit and the loaded-accounts-data-size limit in
  the message header. Unset means 0.
- The priority fee is a total in lamports, not micro-lamports per compute
  unit. BAM ranks the transaction on it together with the compute-unit limit.
- List every account statically, because v1 has no address lookup tables.
- Check sizes per version: a transaction whose first byte is `0x81` may be up to
  4,096 bytes, and any other is limited to 1,232.
- In Rust, serialize with `wincode::serialize`. `bincode` does not produce the
  v1 wire format.
- Signatures come after the message in v1. Read them from the transaction
  object, not from a fixed byte offset.
- v1 transactions land only where the `enable_tx_v1` feature is active. On
  mainnet it has been active since slot 447,120,000 (epoch 1035). BAM accepts
  v1 regardless, so on a cluster without the feature a v1 bundle is
  acknowledged but will not land.

## Checking the outcome

A JSON-RPC bundle ID means the node accepted the request into its ingress
queue. A QUIC acknowledgment means the allowlisted connection was set up and
the bundle frame was written without the node stopping the stream. Neither
means the bundle was selected or landed.

The bundle explorer and its API do not show bundles submitted through DBI.
DBI and the Block Engine also derive bundle IDs differently, so a DBI bundle ID
will not match any Block Engine record. Confirm landing with
`getSignatureStatuses` on your own RPC, using your transaction signatures.

## When DBI is unavailable

DBI serves BAM leader slots only, and it pauses while BAM Nodes are in
Maintenance Mode. Block Engine bundles keep flowing during maintenance. Keep
the Block Engine path wired up as your fallback: it serves both BAM and
non-BAM leaders.

## Reference clients

This page has everything you need to integrate. If you would rather start from
runnable code, [jito-labs/bam-dbi](https://github.com/jito-labs/bam-dbi) has Rust
clients for both transports, with signed-transfer examples.
