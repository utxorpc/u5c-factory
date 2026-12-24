# Server conformance suite: architecture

Status: **draft for discussion.** Nothing here is built yet. This document proposes how
the server half of the conformance suite tracked in
[spec#198](https://github.com/utxorpc/spec/issues/198) is structured, so the layout, case
format and tooling can be agreed before cases are written.

## 1. Scope

The suite checks that a UTxO RPC **server** answers the `v1beta` services as the spec says:
SyncService, QueryService, SubmitService and WatchService. It complements the decoding
[vectors](vectors/README.md), which check that SDKs read the same bytes and say nothing
about servers.

Goals:

- One suite that any server can run, such as Dolos, Dingo or cardano-node's UTxO RPC
  endpoint, with no implementation treated as the reference.
- Exact, repeatable answers wherever the chain can be fixed in advance, including
  rollbacks.
- Checks that also run against a live network where exact answers are impossible.
- Every check traceable to spec text. Where the spec is silent, the suite reports the
  difference instead of deciding the answer, and the question goes back to the spec.

Non-goals:

- Testing SDKs. The vectors cover decoding. SDK client behaviour stays in each SDK.
- Benchmarking. Latency is checked only where the spec makes timing part of the
  behaviour, such as a stream delivering an event at all.
- Replacing implementations' own tests. The suite tests the contract at the gRPC
  boundary, not internals.

## 2. Overview

```
 conformance/
 ├── cases/      language-neutral test cases
 ├── fixtures/   frozen test chains: blocks, genesis, keys, known facts, golden answers
 ├── rules/      allowed differences, each tied to spec text
 ├── targets/    how to start each implementation, and what it supports
 ├── runner/     loads cases, drives the target, writes the report
 ├── replayer/   serves a fixture chain to the target, scripts forks
 └── vectors/    existing decoding vectors, unchanged

   runner ──starts──▶ replayer ──node-to-node──▶ target server
     │                (fixture chain,             (implementation under test)
     │                 scripted forks)                     ▲
     └──────────────── UTxO RPC over gRPC ─────────────────┘
                              │
                              ▼
           report.json, report.md ──▶ reference/server-conformance.md
```

A run starts the replayer with a fixture, starts the target pointed at the replayer as its
only peer, waits until the target reports the fixture's tip, then runs the cases. Scenario
cases tell the replayer to release blocks or switch branches while the case observes the
target.

## 3. Modes

| Mode | Chain | Checks available |
|---|---|---|
| `replay` | A fixture served by the replayer | Exact answers, invariants, status codes, scripted forks |
| `devnet` | A small live devnet that produces blocks | Submission, evaluation, mempool and transaction lifecycle |
| `external` | Any network, through an endpoint the user supplies | Invariants and status codes only |
| `diff` | Two endpoints on the same network | Differences reported as leads, never as pass or fail |

`replay` is the main mode. `devnet` exists because a frozen chain cannot confirm a newly
submitted transaction. `external` lets an operator check a production endpoint. `diff` is
for investigating differences against another implementation, and its output never
counts as conformance.

## 4. Cases

### 4.1 Layout

One YAML file per case, grouped by ledger scope, service and method:

```
cases/core/sync/follow_tip/rollback_depth1.yaml
cases/core/query/search_utxos/paging_complete.yaml
cases/cardano/query/read_utxos/inline_datum.yaml
cases/cardano/submit/eval_tx/plutus_v3_budget.yaml
```

`core/` holds cases that hold for any ledger, expressed through ledger hooks (§8). A
ledger directory holds cases that need that ledger's message types, matching the
per-ledger layout of `vectors/`.

### 4.2 Fields

| Field | Meaning |
|---|---|
| `id` | Stable identifier, equal to the file path without the extension |
| `spec` | The spec text the case checks: a proto comment or a spec#198 section |
| `strength` | `MUST`, `SHOULD` or `INFO` (§4.4) |
| `since` | First spec version the case applies to |
| `modes` | Modes the case can run in |
| `needs` | Methods and features the target must declare, otherwise the case is skipped |
| `fixture` | Fixture name, for `replay` and `devnet` |
| `scenario` | Optional replayer script to run during the case (§6.2) |
| `request` | Fully qualified method, and the request body as proto3 JSON |
| `expect` | Exactly one expectation (§4.3) |

Requests refer to fixture values through placeholders such as
`{{fixture.points.babbage_inline_datum}}`, so cases never hard-code hashes and a rebuilt
fixture does not mean rewriting cases.

### 4.3 Expectations

| Kind | Passes when |
|---|---|
| `exact` | The response equals a stored golden answer, after the allowed-difference rules |
| `subset` | The listed fields have the listed values. Other fields are not checked |
| `status` | The call fails with the given gRPC code |
| `invariant` | A named property holds over one or more calls (§5) |
| `stream` | A server stream produces the given sequence of events, optionally within a time limit |

Exact answer:

```yaml
id: cardano/sync/fetch_block/inline_datum
spec: "sync.proto FetchBlock; spec#198 §4.1"
strength: MUST
since: v1beta
modes: [replay]
needs: [sync.FetchBlock]
fixture: cardano/basic
request:
  method: utxorpc.v1beta.sync.SyncService/FetchBlock
  body:
    ref: ["{{fixture.points.babbage_inline_datum}}"]
expect:
  exact: golden/fetch_block/inline_datum.json
  rules: [cardano/witness-map-order, cardano/constr-form]
```

Invariant:

```yaml
id: core/query/search_utxos/paging_complete
spec: "spec#198 §2.2 SearchUtxos: pagination exhaustiveness"
strength: MUST
since: v1beta
modes: [replay, external]
needs: [query.SearchUtxos]
fixture: cardano/basic
request:
  method: utxorpc.v1beta.query.QueryService/SearchUtxos
  body:
    predicate: "{{fixture.predicates.address_many_utxos}}"
expect:
  invariant: paging-complete
  args: { page_sizes: [1, 7, 100] }
```

Stream across a scripted fork:

```yaml
id: core/sync/follow_tip/rollback_depth1
spec: "sync.proto FollowTipResponse; spec#198 §2.1 FollowTip"
strength: MUST
since: v1beta
modes: [replay]
needs: [sync.FollowTip]
fixture: cardano/basic
scenario: fork-depth-1
request:
  method: utxorpc.v1beta.sync.SyncService/FollowTip
  body:
    intersect: ["{{fixture.points.before_fork}}"]
expect:
  stream:
    - apply: "{{fixture.branches.a.1}}"
    - rollback_to: "{{fixture.points.before_fork}}"
    - apply: "{{fixture.branches.b.1}}"
    - apply: "{{fixture.branches.b.2}}"
  within: 30s
```

A stream expectation matches events in order and ignores a leading `reset` to the
intersect point. `rollback_to` accepts an `undo` of every orphaned block or one `reset` to
the fork point, because the spec does not yet say which a rollback uses. The report
records which one the target sent (§4.4).

### 4.4 Strength and outcomes

- `MUST`: stated in the spec. A failure is non-conformance.
- `SHOULD`: expected by convention, such as standard gRPC status codes, but not stated
  in the spec. A failure is reported, not counted against conformance.
- `INFO`: behaviour the spec leaves open. The report records what the target does.

A case ends as `pass`, `fail`, `skip` (the target does not declare the method or
feature), `unspecified` (the answer differs in a way no rule allows and the spec does
not decide) or `error` (the harness failed). Each `unspecified` result names the spec
question it raises, and each question is tracked against the spec until it is decided
and the case becomes `MUST`.

### 4.5 Golden answers

Golden answers are produced when a fixture is built, from the chain data and the ledger
state of the devnet that built it, not from any implementation under test. Each golden
file records its provenance. A golden answer that came from an implementation, as a
stopgap, is marked so and reviewed before the case can be `MUST`.

## 5. Invariants

Invariants are named properties the runner implements once. A case invokes one by name
and passes arguments. The first set, mapped to spec#198:

| Name | Property | spec#198 |
|---|---|---|
| `fetch-ref-match` | Each block from FetchBlock has the slot and hash of a requested ref. An unknown ref fails the call | §2.1 |
| `dump-paging-complete` | DumpHistory pages chain together with no gaps or duplicates, and each `next_token` is the next block | §2.1 |
| `follow-continuity` | Every applied block extends the previous one, and after a rollback the next applied block extends the rollback point | §2.1 |
| `follow-tip-field` | `FollowTipResponse.tip` is never behind the block just applied | §2.1 |
| `read-tip-not-older` | ReadTip during an active FollowTip returns a tip no older than the stream's latest action | §2.1 |
| `paging-complete` | The union of SearchUtxos pages equals the result of one large page, with no duplicates | §2.2 |
| `predicate-algebra` | Results for `all_of`, `any_of` and `not` equal the matching set operations on the results of the sub-predicates | §2.2 |
| `ledger-tip-consistent` | Items in a ReadUtxos or SearchUtxos response reflect the state at the response's `ledger_tip`: nothing created after it, nothing spent at or before it | §2.2 |
| `tip-monotonic` | Across reads, `ledger_tip` never moves to an ancestor of an earlier tip unless a rollback was reported meanwhile | §2.1, §2.2 |
| `mask-projection` | A response with a field mask equals the unmasked response with only the masked fields kept | §3.2 |
| `native-bytes-consistent` | Parsed fields agree with `native_bytes`, through the ledger hook | §1.3, §3.1 |
| `txo-resolvable` | Every TxoRef a response returns as unspent resolves through ReadUtxos at the same tip | §4.2 |
| `watch-complete` | WatchTx returns exactly the transactions of each block that match the predicate, evaluated locally, and `idle` for blocks without a match | §2.4 |
| `mempool-watch-complete` | Every transaction submitted during a WatchMempool stream that matches the predicate appears on it | §2.3 |
| `stage-valid` | WaitForTx sends only defined stages, and a rejection ends the stream with a gRPC status instead of `STAGE_UNSPECIFIED` | §2.3 |

Invariants need no golden answers, which is why `external` mode can run them on any
network.

## 6. Fixtures and the replayer

### 6.1 Fixtures

```
fixtures/cardano/basic/
├── manifest.yaml     network magic, era history, points, branches, placeholders
├── genesis/          the genesis files every target is configured with
├── chain/main.blocks the main chain, block CBOR in order
├── chain/branches/   alternative branches for fork scenarios
├── keys/             fixture payment, stake and pool keys
├── facts.json        known values at named points: UTxO sets, parameters, tips
├── golden/           golden answers for exact cases
└── build/            the script that built the fixture
```

A fixture is stored data, rebuilt only on purpose. The build script runs a private devnet
from fixed genesis and keys and submits a fixed plan of transactions, so the chain
contains what the cases need:

- every era transition the ledger supports, at known points;
- outputs with multiple assets, datum hashes, inline datums and reference scripts;
- spends under every script language version, including a failing script with
  collateral;
- certificates, withdrawals, governance actions and votes;
- addresses and assets with enough outputs to page through;
- competing branches built by splitting the devnet's block producers for a few slots,
  so a fork can be switched to at a known point.

The genesis start time lies in the past, so a target accepts every block as soon as it
arrives and all targets reach the same tip.

### 6.2 Replayer

The replayer is a minimal node-to-node peer that serves chain-sync and block-fetch from
a fixture. It holds the target at a chosen point, and scenario scripts tell it what to
do next:

```yaml
name: fork-depth-1
steps:
  - serve: { to: before_fork }
  - wait_target_tip: before_fork
  - serve: { branch: a, blocks: 1 }
  - wait_target_tip: a.1
  - switch: { branch: b, blocks: 2 }
  - wait_target_tip: b.2
```

The replayer validates nothing and produces nothing. The fork comes from the fixture's
own branches, so the target's chain selection makes the switch as it would on a real
network.

### 6.3 Devnet mode

Submission cases need a chain that grows. In `devnet` mode the runner starts a small
devnet from the same fixture genesis and keys and connects the target to it. Cases
build transactions from fixture keys, so evaluation results, fees and confirmations are
predictable within the slot timing of the devnet.

## 7. Targets

```
targets/<implementation>/
├── target.yaml       image, ports, readiness check, declared capabilities
├── compose.yaml      starts the target against the replayer or devnet
└── config/           configuration templates for genesis, peers and ledger options
```

```yaml
name: example-server
image: ghcr.io/example/server:1.2.3
endpoint: { address: "127.0.0.1:50051", transport: grpc }
ready: { method: utxorpc.v1beta.sync.SyncService/ReadTip, tip: "{{fixture.tip}}" }
capabilities:
  methods: [sync.FetchBlock, sync.FollowTip, sync.ReadTip, query.ReadUtxos, query.SearchUtxos, query.ReadParams]
  features: [field-mask, history-full]
```

Each implementation team maintains its own target directory. A method the target does
not declare is skipped. A declared method that returns `UNIMPLEMENTED` fails.

## 8. Allowed differences and ledger hooks

`rules/` lists the differences the spec permits, each with the spec text that permits
it, so cases do not each re-implement tolerance. Candidates for Cardano, each pending a
spec decision: the order of redeemers, witness datums and metadata entries, which the
chain encodes as maps, and the form used for Plutus constructor tags. A rule is added
only when the spec permits the difference, and removed when the spec narrows it.

The core cases stay ledger-agnostic through a small set of ledger hooks implemented per
ledger in the runner: block parent reference, block number, transaction identifiers in
a block, local evaluation of a predicate against an output, and native bytes to parsed
fields. Cardano is the first implementation, built on the same mapping as the vectors.

## 9. Runner

```
u5c-conformance run  --target targets/<impl> --fixture cardano/basic [--cases core,cardano]
u5c-conformance run  --endpoint host:port --mode external
u5c-conformance diff --a host:port --b host:port --cases core/query
u5c-conformance list --strength MUST
```

The runner reads cases, resolves placeholders, starts the replayer or devnet and the
target, waits for readiness, runs cases with scenarios in sequence and the rest in
parallel, and writes:

- `report.json`: one entry per case with outcome, timing, the request, a response
  digest and, for failures, the difference;
- `report.md`: a summary by service and strength, failures first.

## 10. Reporting and CI

- A workflow in this repository runs the suite against every target directory on pull
  requests that touch `conformance/`, and nightly. Each target's job is independent, so
  one broken image does not hide another's results.
- `reference/server-conformance.md` is re-derived from the latest reports: the matrix of
  implementations against cases by service and strength, like `sdk-parity.md`.
- The runner and replayer are published as container images. An implementation can run
  the same suite in its own CI against a pinned suite version.
- The suite is tagged with the spec version it covers. A case's `since` decides whether
  it runs against a target that declares an older spec version.

## 11. Coverage of spec#198

| spec#198 section | Mechanism | Phase |
|---|---|---|
| §1 Data encoding | Vectors; `exact` reads on fixtures; `native-bytes-consistent` | P1 |
| §2.1 SyncService | `fetch-ref-match`, `dump-paging-complete`, `follow-continuity`, `follow-tip-field`, `read-tip-not-older`; fork scenarios | P0, P2 |
| §2.2 QueryService | `paging-complete`, `predicate-algebra`, `ledger-tip-consistent`, `tip-monotonic`; `exact` reads | P0, P1 |
| §2.3 SubmitService | `devnet` cases; `stage-valid`, `mempool-watch-complete` | P3 |
| §2.4 WatchService | `watch-complete`; fork scenarios for undo | P1, P2 |
| §3.1 Chain polymorphism | `exact` cases per ledger; `native-bytes-consistent` | P1 |
| §3.2 FieldMask | `mask-projection` on every method that accepts a mask | P0 |
| §3.3 Message shape divergences | `subset` cases per service shape | P1 |
| §4 Data integrity | `txo-resolvable`; `exact` cases against fixture facts | P1 |
| §5.1, §5.2 Boundaries and invalid input | `status` cases: malformed refs, wrong hash lengths, unknown points, out-of-range values | P0 |
| §5.3 Forward compatibility | Requests carrying unknown fields and enum values | P1 |
| Appendix A Cardano | `cases/cardano/`, `rules/cardano`, the Cardano ledger hooks | P1 to P3 |

## 12. Phases

| Phase | Delivers |
|---|---|
| P0 | Case format, runner, `external` mode, invariant and status cases |
| P1 | Fixture builder, first Cardano fixture, replayer, `exact` and `subset` cases |
| P2 | Fork scenarios: streams, reads during a branch switch, orphaned points |
| P3 | `devnet` mode: submission, evaluation, mempool, transaction lifecycle |
| P4 | A second ledger, reusing the core cases with its own hooks and fixtures |

P0 needs no fixture, so it can run against existing endpoints while the fixture work
proceeds.

## 13. Open questions

1. **Runner and replayer language.** Rust matches the vector generator and Pallas,
   which has node-to-node and mapping code. Go has a complete node-to-node server
   implementation and the Go SDK. Both could share the YAML cases.
2. **Where the tooling lives.** In this repository beside the cases, or in its own
   repository with this one holding cases, fixtures and reports.
3. **Fixture builder.** Which devnet tooling builds Cardano fixtures, and who rebuilds
   them when an era or protocol version is added.
4. **Unspecified behaviour.** Whether the spec is tightened as the suite finds open
   questions, such as undo or reset on rollback, ordering of returned items and status
   codes per method, or whether those cases stay `INFO`.
5. **Diff results.** Whether `diff` mode output is published or stays a local tool.
6. **Targets in CI.** Which implementations run in this repository's CI, and who owns
   a failing target.

## 14. Risks

- **Fixture drift.** Eras and protocol versions change. Fixtures are versioned, and a
  case names the fixture it needs, so old fixtures stay valid while new ones are added.
- **Syncing from an old chain.** Some servers treat a chain whose tip is far in the past
  as not yet synced, or change chain-selection rules while syncing. Target
  configuration must put them into the normal mode for a trusted peer, and the readiness
  check confirms the target has reached the fixture tip before any case runs.
- **Timing in streams.** Stream cases allow generous limits and wait for state, not for
  fixed delays, so slow CI runners do not fail them.
- **Cost of CI.** A full matrix of targets and fixtures is heavy. Pull requests can run
  P0 cases and one fixture, and the nightly run covers the rest.
