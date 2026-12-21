---
title: Direct stream
subtitle: Connect to the gRPC preconfirmation stream on BAM Nodes, authenticate and read updates.
---

# Direct preconfirmation stream

BAM Nodes serve a gRPC stream on port `50062`, over TLS, to approved keys. This
page covers how to connect, authenticate and read it. If you use a Helius or
Triton endpoint, follow their documentation instead.

**In short:** take a node IP from the registry, connect to
`https://<node-ip>:50062`, sign a recent slot with your approved key, and read
updates as BAM dispatches transactions to the leader.

## Get access

You need an allowlisted Ed25519 keypair. Access is granted through Jito's
distribution partners, [Helius](https://www.helius.dev/docs/pre-confirmations/overview)
and [Triton](https://customers.triton.one/onboarding/). Share only the public key.

## Find a node

The BAM node registry lists the healthy nodes and is refreshed every 60 seconds.
To list the stream endpoints in one region, such as Tokyo:

```sh
curl -sS https://mainnet.registry.bam.jito.wtf/v1/nodes \
  | jq -r '.nodes[] | select(.region | startswith("tyo")) | "https://\(.ip):50062"'
```

- **Use the `ip`, not a hostname.** Each node's certificate covers its IP address
  only. The `<region>.mainnet.bam.jito.wtf` names retire on **February 1, 2027**.
- **Ignore `grpc_port`.** It is the validator port.
- **Pick a node near you, and be ready to switch.** If a connection to port
  `50062` fails, try another node from the registry.
- **A node streams only its own leaders.** To cover every BAM leader, subscribe to
  several nodes.

## Connect

- Use an `https://` endpoint and normal certificate verification. The certificate
  comes from a public CA, so you need no custom CA. Some gRPC clients, such as
  Rust's `tonic`, load the system's root certificates only if you ask them to.
- Don't pin the certificate or its key. They are replaced about once a week.
- There is no client certificate. You authenticate in the request.

To see the certificate a node serves:

```sh
echo | openssl s_client -connect <node-ip>:50062 -alpn h2 2>/dev/null \
  | openssl x509 -noout -ext subjectAltName -dates
```

## Authenticate

1. Put your base58 public key in the `x-bam-pubkey` gRPC metadata header.
2. Set `slot` to a recent slot, from an RPC `getSlot` call just before you
   connect. It can be at most 64 slots behind the node's slot, and not ahead of
   it.
3. Set `signature` to the Ed25519 signature of that slot, encoded as 8 bytes,
   little-endian.

If you get a "future slot" rejection, your RPC is ahead of the node. Sign a slot
slightly further back.

## Read updates

Each update carries one transaction:

| Field | Meaning |
|---|---|
| `slot` | The leader slot the transaction is scheduled for |
| `sequence_id` | The batch it was scheduled in |
| `bundle_position` | Its position within that batch |
| `bundle_length` | The number of transactions in that batch |
| `is_revert_on_error` | `true` if the batch is all-or-nothing (a bundle) |
| `transaction` | The serialized transaction |
| `execution_success` | Whether the transaction succeeded. Absent when not known, and always absent on `DISPATCHED` |
| `stage` | How far the transaction has got. See below |

| `stage` | Meaning |
|---|---|
| `PRECONF_STAGE_DISPATCHED` | BAM has dispatched the transaction to the leader. This is what most updates carry. The leader has **not** committed to it yet, so it can still miss the slot |
| `PRECONF_STAGE_COMMITTED` | The leader has committed to including the transaction. Used for work sent near the end of the leader's slot, which is the most likely to miss it |
| `PRECONF_STAGE_UNSPECIFIED` | The node did not report a stage |

- **Don't wait for a `COMMITTED` update after a `DISPATCHED` one.** Each time BAM
  sends a transaction to the leader, you normally get one update: `DISPATCHED`, or
  `COMMITTED` when it was sent near the end of the leader's slot. To learn whether
  a dispatched transaction landed, check its signature on your RPC.
- **Deduplicate on the transaction signature.** BAM can send the same transaction
  to the leader again, which publishes another update.
- **Read promptly.** If you fall behind, the node drops updates for you.
- **No update is finality**, at either stage. The leader can still skip its slot or
  land on a fork.

## Service definition

Save this as `preconf.proto`:

```protobuf
syntax = "proto3";

package bam_preconf;

service PreconfStream {
  rpc Subscribe(PreconfSubscribeRequest) returns (stream PreconfUpdate);
}

message PreconfSubscribeRequest {
  uint64 slot = 1;
  // Ed25519 signature over the 8-byte little-endian encoding of slot.
  bytes signature = 2;
}

enum PreconfStage {
  PRECONF_STAGE_UNSPECIFIED = 0;
  PRECONF_STAGE_DISPATCHED = 1;
  PRECONF_STAGE_COMMITTED = 2;
}

message PreconfUpdate {
  uint64 slot = 1;
  uint32 sequence_id = 2;
  uint32 bundle_position = 3;
  bool is_revert_on_error = 4;
  bytes transaction = 5;
  optional bool execution_success = 6;
  PreconfStage stage = 7;
  uint32 bundle_length = 8;
}
```

## Rust example

This is a complete subscriber. Building it needs `protoc` installed. A longer
version is in
[jito-foundation/bam-plugins](https://github.com/jito-foundation/bam-plugins/blob/master/preconf/src/main.rs).

`Cargo.toml`:

```toml
[package]
name = "preconf-subscriber"
version = "0.1.0"
edition = "2021"

[dependencies]
anyhow = "1"
bs58 = "0.5"
ed25519-dalek = "2.2"
prost = "0.14"
serde_json = "1"
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
tonic = { version = "0.14", features = ["tls-ring", "tls-native-roots"] }
tonic-prost = "0.14"

[build-dependencies]
tonic-prost-build = "0.14"
```

`build.rs`, next to `preconf.proto`:

```rust
fn main() {
    tonic_prost_build::compile_protos("preconf.proto").expect("compile preconf.proto");
}
```

`src/main.rs`:

```rust
use anyhow::{Context, Result};
use ed25519_dalek::{Signer, SigningKey};
use tonic::{
    transport::{ClientTlsConfig, Endpoint},
    Request,
};

mod proto {
    tonic::include_proto!("bam_preconf");
}
use proto::{preconf_stream_client::PreconfStreamClient, PreconfStage, PreconfSubscribeRequest};

// Usage: preconf-subscriber https://<node-ip>:50062 <keypair.json> <recent-slot>
#[tokio::main]
async fn main() -> Result<()> {
    let args: Vec<String> = std::env::args().collect();
    let endpoint = args.get(1).context("missing endpoint")?.clone();
    let keypair_path = args.get(2).context("missing keypair path")?;
    let slot: u64 = args.get(3).context("missing slot")?.parse()?;

    // Solana CLI keypair file: a JSON array of 64 bytes, secret key first.
    let bytes: Vec<u8> = serde_json::from_str(&std::fs::read_to_string(keypair_path)?)?;
    let secret: [u8; 32] = bytes.get(..32).context("keypair too short")?.try_into()?;
    let key = SigningKey::from_bytes(&secret);
    let pubkey = bs58::encode(key.verifying_key().to_bytes()).into_string();

    // Without `with_enabled_roots`, tonic trusts no CA and every handshake fails.
    let channel = Endpoint::from_shared(endpoint)?
        .tls_config(ClientTlsConfig::new().with_enabled_roots())?
        .connect()
        .await?;

    let mut request = Request::new(PreconfSubscribeRequest {
        slot,
        signature: key.sign(&slot.to_le_bytes()).to_bytes().to_vec(),
    });
    request.metadata_mut().insert("x-bam-pubkey", pubkey.parse()?);

    let mut stream = PreconfStreamClient::new(channel)
        .subscribe(request)
        .await?
        .into_inner();

    while let Some(update) = stream.message().await? {
        let stage = match update.stage() {
            PreconfStage::Dispatched => "dispatched",
            PreconfStage::Committed => "committed",
            PreconfStage::Unspecified => "unspecified",
        };
        println!(
            "stage={stage} slot={} seq={} pos={} success={:?} bytes={}",
            update.slot,
            update.sequence_id,
            update.bundle_position,
            update.execution_success,
            update.transaction.len(),
        );
    }
    Ok(())
}
```

## Errors

| What you see | Cause and fix |
|---|---|
| `received fatal alert: AccessDenied` | A TLS error, not a problem with your key. You connected by hostname. Use the node's IP |
| `PERMISSION_DENIED` | Your key is not on the allowlist. If the stream was already open, access was removed |
| `UNAUTHENTICATED` | The `x-bam-pubkey` header is missing, the slot is too old or in the future, or the signature is wrong |
| `UNAVAILABLE` | The node is in maintenance. Use another node |
| Certificate or "unknown issuer" error in `tonic` | Root certificates are not enabled. Call `with_enabled_roots()` |
