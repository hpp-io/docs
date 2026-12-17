---
description: Sovereign rollups for SQLite applications — the center of the HPP Stack
---

# HPPLite

> **Experimental.** HPPLite is available on an experimental basis through [somaro](https://somaro.ai),
> and its code is in a [public GitHub repository](https://github.com/hpp-io/hpplite/tree/hpplite/ext/hpplite). The current target
> for the official release is **Q1 2027**.

Most web services run on a database, and SQLite is the most widely deployed database engine of all.
**HPPLite** is an extension that turns a SQLite application into a **sovereign rollup** without code
changes. The application keeps using SQLite as it always has; HPPLite records every write, posts it in
encrypted batches, and anchors a state root of the whole database on the HPP network at a fixed
cadence.

HPPLite is the **state layer** and the center of the HPP Stack: an agent pays through [x402](/x402),
runs inference through [HPP Router](/hpp-router), reaches off-chain compute through
[Noösphere](/noosphere), and records its state through HPPLite.

### A rollup per application

Each application gets **its own sovereign rollup contract**, the equivalent of an app-specific chain
(AppChain), without building an independent chain or running a separate node. To users it looks like an
ordinary web service; onchain it is an independent entity with an ordered, verifiable state history.

Connecting takes one parameter on the database connection string, and HPPLite is designed to work as is
with the SQLite drivers and ORMs of major languages such as Python, Node.js and Ruby.

### Try it today

The simplest way to run an app on HPPLite now is to deploy it with somaro. Give a coding agent such as
Claude Code or Codex this line:

```text
Read https://somaro.ai/skill.md and deploy this app.
```

Apps on somaro run on HPPLite with nothing extra to configure. See the
[somaro guide](https://guides.somaro.ai/en.html) for details.

### How it works

HPPLite applies the shape of an L2 rollup to a database: a single sequencer orders writes, data is
posted in batches, and state is committed periodically.

* **Sequencer** — runs inside the application process or beside it as a sidecar. It groups writes into
  batches and posts them. An onchain lease guarantees that only one instance posts at a time.
* **Write capture** — after each commit, the database pages the transaction wrote are captured from
  SQLite's write-ahead log (WAL). A transaction that rolls back leaves nothing to capture.
* **State commitment** — the state root is a Merkle root over the database file's pages. Only changed
  pages are recomputed, so cost tracks the volume of change, not the size of the database.
* **Rebuild and verify** — a key holder can rebuild the entire database from the published records
  alone, starting from an empty file, and compare it against the posted state roots.

### Data availability

Batches are compressed, encrypted with ChaCha20-Poly1305, and written to the **HPPLite store**, the data
availability (DA) layer HPP provides. The store holds only ciphertext.

At a regular interval, the application's rollup contract anchors one commitment covering every batch
since the previous anchor, and the chain holds only these commitments. Every batch is checked against
them during a rebuild, so integrity does not depend on trusting the store.

### Trust model

HPPLite is a sovereign rollup: the chain acts as a **witness** that holds ordered commitments, rather
than a settlement layer that adjudicates state transitions. Verification is performed by whoever
rebuilds the database.

* **Tampering** surfaces as a state root mismatch during a rebuild.
* **A lost server disk** can be recovered from the records published to the DA layer.
* **Viewing keys** can rebuild and audit a database without the power to post to it.
* **The sequencer key is separate from the owner key.**

### Networks

HPPLite anchors to **HPP Mainnet** today, with gas paid in ETH. The same method works on other
EVM-compatible chains, and the current target for HPPLite support on **Base** is Q1 2027.

_For the full design, see the_ [_**HPP Whitepaper v2.1**_](https://paper.hpp.io/HPP_Whitepaper_v2.1_EN.pdf)_._
