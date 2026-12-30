# Research 010 — Checker Task Execution and Evidence Validation

**Status:** Public documentation and source-index review only  
**Scope:** Checker task dispatch, Edge Node responses, task evidence, and the path into uptime/workload scoring  
**Assessment:** Operational task protocol not established from reviewed public sources; no vulnerability confirmed

## 1. Objective

Continue Research 009 by tracing the public evidence for the following lifecycle:

1. A Scheduler or other coordinator selects a Checker and Edge Node.
2. A Checker dispatches a task or challenge.
3. The Edge Node returns a response.
4. The response is authenticated and evaluated.
5. The result is collected, cross-validated, and reflected in uptime or workload scoring.

The review asks which of these steps are described by official documentation, which are represented in public chain metadata, and which implementation details remain unavailable.

This is a static public-source review. No production endpoint was contacted, no chain query or transaction was made, and no Checker, Scheduler, or Edge Node service was tested.

## 2. Sources and revisions

### Official documentation

Reviewed in the public `aro-network/aro-docs` repository at commit `a91aa3f398744baeb4c918a512a637e45468bdda`:

- [Node Quantification](https://docs.aro.network/node-operator-guide/improve-performance/node-quantification/)
- [Network Topology](https://docs.aro.network/aro-network/network/)
- [Work Proof](https://docs.aro.network/aro-network/work-proof/)
- [Peer Edge](https://docs.aro.network/aro-network/peer-edge/)

### Public chain SDK

- Repository: [aro-network/aro-chain-js-sdk](https://github.com/aro-network/aro-chain-js-sdk)
- Reviewed revision: `c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf`
- Relevant generated files: `augment-api-query.ts`, `augment-api-tx.ts`, `augment-api-events.ts`, `augment-api-errors.ts`, `types-lookup.ts`, `lookup.ts`, and `README.md`.

The SDK README states that its interfaces are generated from ARO chain metadata. The SDK describes exposed metadata interfaces, not the underlying runtime or off-chain service implementations.

### Public repository search

A scoped search of the public `aro-network` GitHub organization for Checker/task/Scheduler-related terms returned relevant material in the documentation and chain SDK. It did not surface a public Checker task execution service or a task-result API implementation in the reviewed search results.

This is a search-scope limitation, not proof that no such code exists. Repositories may be unindexed, private, distributed under another organization, or implemented in binaries/services not represented in the reviewed sources.

## 3. Documented task lifecycle

### 3.1 Checker task dispatch

The Node Quantification document describes a task-based uptime model. Checker Nodes periodically and randomly send specific tasks to Edge Nodes. A successful completion counts toward effective online time; missed tasks affect the uptime calculation.

The document characterizes tasks as relatively simple connectivity, stability, and prompt-response checks. It does not specify the task schema, wire protocol, request authentication, response format, timeout values, or task identifiers.

### 3.2 Keeper cross-validation

The Network Topology document says Edge Nodes generate periodic Work Reports and that multiple Keeper Nodes cross-validate them using multiple sources, including heartbeats, network traffic tracking, and random challenges.

It also describes Edge Nodes connecting to a randomly assigned set of Keeper Nodes refreshed each epoch. This describes a broader validation process; it does not explicitly say that every Checker task result is independently signed, stored, or submitted directly to the chain.

### 3.3 GPoW proofs

The Work Proof document describes TEE-generated signed/encrypted workload proofs, ZK proofs for certain computations, and random challenges as GPoW mechanisms. It describes proof verification and settlement through GPoS.

The documentation does not map the simple Checker uptime task protocol to a particular TEE/ZK proof format. We should not assume that every Checker connectivity task uses the same proof mechanism as a compute/storage workload proof.

## 4. What the generated SDK exposes

### 4.1 Checker registration is a registry/control interface

At the reviewed SDK revision, the custom `checker` pallet exposes:

- `checkers(checkerAccount)` and `checkersCount` storage;
- `schedulerDB` storage;
- `registerChecker(checkerPubkey, regionCode, hostAddress, httpPort, perfPorts)`;
- `activateChecker(checkerAccount)` and `deactivateChecker(checkerAccount)`;
- `setScheduler(...)`, `updateSchedulerConnParams(...)`, and `setSuperior(...)`.

The Checker record contains an account, a fixed-size public key, region, host address, HTTP port, performance-port list, registration status, and creator/updator metadata.

The Scheduler record contains a Scheduler account, fixed-size public key, host address, HTTP port, and creator/updator metadata.

These fields establish that the SDK can represent registered Checker and Scheduler identities and connection metadata. They do not establish the authentication handshake used by the running services.

### 4.2 No explicit task-result interface in the custom Checker pallet

The reviewed generated Checker pallet calls and events concern registration, activation/deactivation, Scheduler configuration, connection-parameter updates, and superior configuration.

The reviewed Checker pallet interface does not expose an explicitly named call or event for:

- assigning a task to a Checker;
- dispatching a task to an Edge Node;
- submitting a task response or result;
- recording a missed or completed Checker task;
- attaching a task transcript, response signature, or challenge proof;
- approving a Checker result for uptime scoring.

This is a narrow statement about the generated Checker pallet interface. It does not rule out off-chain APIs, another chain pallet, a different SDK version, or private service code.

### 4.3 Workload pallet is a separate visible interface

The generated SDK's workload pallet exposes aggregate/reporting interfaces such as:

- `submitWorkreports(epoch, nodeScores)`;
- `submitReputationPoints(era, nodePoints)`;
- `submitCheatStatus(era, nodeDatas)`.

The associated generated storage includes work reports, reputation-point change requests, cheat-status change requests, processing data, and processed results.

These interfaces were reviewed in Research 006. They do not expose a Checker task transcript or a direct Checker-result parameter in the reviewed call shapes. A service or runtime component could aggregate and validate Checker evidence before a manager-attributed workload submission, but that path is not established by the SDK alone.

### 4.4 Do not conflate the two Scheduler concepts

The SDK also includes the generic Substrate `pallet_scheduler`, which is a runtime mechanism for scheduling on-chain calls. ARO's custom `checker.schedulerDB` and `checker.setScheduler` represent a separate Checker-pallet Scheduler record/configuration interface.

The presence of generic Substrate scheduled-call types does not show that this pallet dispatches Checker tasks to Edge Nodes.

## 5. Evidence pipeline: what is and is not established

| Lifecycle step | Public evidence | Status |
|---|---|---|
| Checker identity registration | Custom Checker pallet and Checker record | Exposed in SDK |
| Scheduler identity/configuration | Custom Scheduler record and calls | Exposed in SDK |
| Random Checker task dispatch | Node Quantification documentation | Documented intent |
| Edge Node task response format | No protocol/schema identified | Unknown |
| Checker request/response authentication | Public key fields exist; handshake not identified | Unknown |
| Replay/duplicate protection | No task nonce or transcript format identified | Unknown |
| Checker result persistence | No task-result storage identified in reviewed Checker pallet | Unknown |
| Keeper/Monitoring Node validation of Checker evidence | General cross-validation documented | Exact evidence path unknown |
| Conversion into uptime score | Scoring formula and task-based uptime described | Formula documented; implementation path unknown |
| On-chain settlement of Checker task evidence | No direct Checker task-result call identified | Unknown |

## 6. Security properties that require implementation evidence

The following are questions, not findings:

1. **Identity binding:** Is the Checker public key cryptographically bound to its on-chain account, and does registration or activation prove possession of the corresponding private key?
2. **Transport authentication:** Does the Checker authenticate the Edge Node, and does the Edge Node authenticate the Checker? Is TLS used end-to-end or terminated at a proxy?
3. **Task freshness:** Does each task include a unique unpredictable identifier, nonce, deadline, or epoch binding?
4. **Response integrity:** Are task responses signed or otherwise protected against modification in transit?
5. **Replay and duplication:** How are replayed, duplicated, delayed, or stale responses detected?
6. **Scheduler integrity:** How are task assignments selected, authenticated, and audited? Can Checkers or Edge Nodes predict or influence assignments?
7. **Independent validation:** Can Monitoring Nodes verify a Checker result independently, or do they rely on the Checker/Scheduler's assertion?
8. **Scoring provenance:** Is there an auditable link from a specific task and response to the uptime value and final contribution score?
9. **Fault handling:** How are network outages, Checker downtime, regional partitions, and conflicting observations distinguished from Edge Node failures?
10. **Accountability:** Is there a dispute, appeal, or accountability mechanism for demonstrably incorrect Checker reports?

## 7. Preliminary assessment

Public documentation describes a Checker-driven, randomized task model for measuring Edge Node uptime. The public chain SDK exposes Checker and Scheduler identity/configuration records, while the separate workload pallet exposes aggregate work-report and reputation interfaces.

The reviewed public sources do not establish the operational protocol connecting those layers. In particular, they do not show the exact Checker request/response format, authentication and replay protections, evidence storage, or the validation path by which a Checker observation affects a final uptime score.

This is an implementation-visibility gap, not a confirmed security weakness. No vulnerability is asserted.

## 8. Recommended clarification questions for ARO

1. Is there a public or shareable technical specification for Checker task requests and Edge Node responses?
2. Which service dispatches tasks, and is the on-chain Scheduler record the production task allocator or only a service registry?
3. How are Checker and Edge Node identities mutually authenticated for each task?
4. What fields provide task freshness and replay protection?
5. Where are Checker task results stored, and how are they independently validated by Monitoring Nodes?
6. What is the exact mapping from successful/missed tasks to the uptime and contribution-score calculation?
7. Is there a sanctioned test environment and responsible-disclosure channel for any future dynamic assessment?

## 9. Safety and limitations

- Public documentation, public generated SDK metadata, and scoped public repository search only.
- No production endpoint or infrastructure contacted.
- No chain queries, transactions, or wallet interactions.
- No task dispatch, replay, spoofing, scanning, or load testing performed.
- No private source, credentials, or non-public configuration accessed.
- No vulnerability confirmed.

Any future dynamic testing should require explicit written authorization, a defined test environment, and agreed test boundaries. Potentially sensitive findings should remain private until ARO confirms its disclosure process.
