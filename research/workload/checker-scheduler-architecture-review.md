# Research 009 — Checker and Scheduler Architecture Review

**Status:** Public documentation and generated-SDK review only  
**Scope:** Checker identity/registration, Scheduler configuration, task assignment, and the relationship between Checker observations and workload scoring  
**Assessment:** No vulnerability confirmed; key implementation details remain unavailable in the reviewed public sources

## 1. Objective

Determine what can be established from ARO's public documentation and public chain SDK about:

- Checker registration and identity;
- Scheduler configuration and task assignment;
- How Checker-generated observations affect Edge Node uptime/workload scoring;
- Whether Checker reports are independently authenticated or cross-validated before affecting rewards or reputation.

This is a static review. No chain queries, transactions, endpoint probing, production testing, or interaction with Checker/Scheduler infrastructure was performed.

## 2. Sources and revisions

### Official ARO documentation

- [Network Topology](https://docs.aro.network/aro-network/network/)
- [How Node Performance Are Quantified?](https://docs.aro.network/node-operator-guide/improve-performance/node-quantification/)
- [Work Proof](https://docs.aro.network/aro-network/work-proof/)
- [ARO Lite](https://docs.aro.network/node-operator-guide/aro-lite/get-aro-lite/)

The corresponding public documentation repository revision reviewed was `aro-network/aro-docs` commit `a91aa3f398744baeb4c918a512a637e45468bdda`.

### Public chain SDK

Repository: [aro-network/aro-chain-js-sdk](https://github.com/aro-network/aro-chain-js-sdk)  
Reviewed revision: `c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf`

Relevant generated interface files:

- `types/interfaces/augment-api-query.ts`
- `types/interfaces/augment-api-tx.ts`
- `types/interfaces/augment-api-events.ts`
- `types/interfaces/augment-api-errors.ts`
- `types/interfaces/types-lookup.ts`
- `types/interfaces/lookup.ts`

These are generated chain metadata interfaces. They describe exposed types and call/query/event shapes; they do not provide the underlying runtime implementation or prove how production services use them.

## 3. What the documentation says

### Checker responsibilities

The Network Topology documentation describes Checker Nodes as smaller, numerous Keeper Nodes that randomly test nearby Edge Node behaviour and resource capabilities. Monitoring Nodes perform more comprehensive validation and act as the ultimate arbiters.

The same document says Edge Nodes submit periodic Work Reports and that multiple Keeper Nodes make final decisions using cross-validation inputs including heartbeats, network traffic tracking, and random challenges.

### Task-based uptime

The Node Quantification documentation states that Checker Nodes periodically and randomly send tasks to Edge Nodes. Successful task completion contributes to effective uptime; missed tasks reduce the uptime measure. It also describes stability multipliers based on consecutive scoring periods with very few missed tasks.

### GPoW proof claims

The Work Proof documentation describes TEE-generated proofs, zero-knowledge proofs, and random challenges as elements of GPoW. It describes proofs being submitted for GPoS validation.

These documents describe the intended design and scoring model. They do not identify the production task protocol, message formats, Scheduler algorithm, Checker-to-Edge authentication handshake, or exact data path from a Checker observation to a final score.

## 4. Public SDK findings

### 4.1 Dedicated Checker pallet exists in the generated SDK

The generated SDK exposes a `checker` pallet with these storage interfaces:

- `checkers(checkerAccount)` — optional Checker record keyed by account;
- `checkersCount` — Checker count;
- `schedulerDB` — optional Scheduler record;
- `superior` — optional superior account.

The Checker record type contains:

- `checkerAccount`;
- `checkerPubkey` (fixed 32-byte value);
- `regionCode`;
- `hostAddress`;
- `httpPort`;
- `perfPorts`;
- registration status;
- creator/updator accounts and timestamps.

The Checker registration status variants are `RsPendingActivate` and `RsActivate`.

### 4.2 Checker and Scheduler calls

The generated transaction interface exposes:

- `registerChecker(checkerPubkey, regionCode, hostAddress, httpPort, perfPorts)`;
- `activateChecker(checkerAccount)`;
- `deactivateChecker(checkerAccount)`;
- `setScheduler(schedulerAccount, schedulerPubkey, hostAddress, httpPort)`;
- `updateSchedulerConnParams(schedulerAccount, hostAddress, httpPort)`;
- `setSuperior(newSuperior)`.

The Scheduler record contains:

- `schedulerAccount`;
- `schedulerPubkey` (fixed 32-byte value);
- `hostAddress`;
- `httpPort`;
- creator/updator accounts and timestamps.

The singular `schedulerDB` query returns an optional Scheduler record. This suggests the SDK exposes a single configured Scheduler record in this pallet's storage interface. It does not establish whether task allocation is centralized, replicated, delegated, or performed by other off-chain services.

### 4.3 Events

The Checker pallet event interface exposes:

- `CheckerRegistered(checkerAccount, regionCode, creator, createAt)`;
- `CheckerActivated(checkerAccount, updator, updateAt)`;
- `CheckerDeactivated(checkerAccount, updator, updateAt)`;
- `SchedulerSet(schedulerAccount, updator, updateAt)`;
- `SchedulerConnParamsUpdated(schedulerAccount, hostAddress, httpPort, updator, updateAt)`;
- `SuperiorSet(account)`.

The registration event does not include the Checker public key, host address, HTTP port, or performance ports. This is an observation about the event interface only; those values may still be retrievable from storage or other sources.

### 4.4 Errors and authorization boundary

The generated Checker pallet errors include:

- `SuperiorNotSet`;
- `IllegalSuperior`;
- `InvalidHostAddress`;
- `InvalidPort`;
- `InvalidRegionCode`;
- `CheckerAlreadyExists`;
- `CheckerNotFound`;
- `CheckerAlreadyActivate`;
- `CheckerNotActivateYet`;
- `SchedulerNotSet`;
- performance-port list validation errors.

The `IllegalSuperior` and `SuperiorNotSet` errors indicate a superior-authority control boundary exists in the exposed interface. The generated SDK does not establish who controls that superior account, how it is appointed, or what governance safeguards protect it.

### 4.5 No Checker task/report call is exposed in this pallet interface

The generated Checker transaction section exposes registration, activation/deactivation, Scheduler configuration, connection-parameter updates, and superior configuration. It does not expose a call explicitly named for:

- assigning an Edge Node task to a Checker;
- submitting a Checker task result;
- recording a challenge response;
- attesting to an Edge Node's successful or missed task;
- forwarding Checker evidence to a Monitoring Node.

This is a bounded observation about the reviewed generated Checker pallet interface. Task execution or report submission may occur through off-chain services, another pallet, an RPC/API, or code not represented in this SDK revision.

### 4.6 Do not confuse the two Scheduler references

The SDK also contains the standard Substrate `pallet_scheduler` interface, which schedules on-chain calls for future blocks. That generic runtime pallet is distinct from ARO's custom `checker.schedulerDB` record and `checker.setScheduler` call. The presence of the generic Substrate scheduler does not show that it allocates Checker tasks.

## 5. Security questions and unresolved implementation details

The public sources reviewed do not establish:

1. Whether the registered `checkerPubkey` is cryptographically bound to `checkerAccount`, and what proof-of-possession is required.
2. Whether Checker-to-Edge requests and responses use mutually authenticated transport, signed messages, or another authenticated channel.
3. How Checker task selection is randomized, whether the randomness is unpredictable before assignment, and how assignment diversity is enforced.
4. Whether the Scheduler is a single logical service, a replicated service, or merely a registry/coordination endpoint.
5. Whether Scheduler decisions are auditable and whether Checkers can independently verify task assignments.
6. How task IDs, nonces, deadlines, replay protection, duplicate reports, and stale responses are handled.
7. Whether Checker results are signed, stored, and independently cross-validated by Monitoring Nodes before affecting uptime or rewards.
8. How Checker compromise, collusion, false negatives, false positives, and regional concentration are detected and appealed.
9. Whether Checker status, Scheduler configuration, or task assignments are linked to on-chain Keeper staking/slashing or another accountability mechanism.

## 6. Preliminary assessment

The generated SDK confirms that ARO exposes a dedicated Checker registry/control pallet and a separately represented Scheduler identity/configuration record. It also exposes Checker activation state and superior-controlled administrative operations.

The reviewed SDK does not expose the operational task-assignment or task-result submission path in the Checker pallet interface. Public documentation describes random task-based uptime measurement and Keeper cross-validation, but does not specify the cryptographic protocol or evidence pipeline that makes those results trustworthy.

This is an implementation-visibility gap, not evidence of a vulnerability. No finding is being asserted about the live network.

## 7. Recommended clarification questions for ARO

1. Is the Scheduler represented by `checker.schedulerDB` the production task allocator, or is it only a registration/connection record?
2. How is a Checker public key bound to its on-chain account, and what proof-of-possession is checked during registration or activation?
3. What protocol authenticates Checker-to-Edge task requests and Edge-to-Checker responses?
4. How are tasks assigned and randomized, and can an Edge Node or Checker predict or influence assignments?
5. Are Checker results signed and submitted on-chain, or collected off-chain by Monitoring Nodes? What exact validation and cross-checks occur before scoring?
6. How are replayed, delayed, duplicate, missing, or conflicting task results handled?
7. What is the official responsible-disclosure channel for any future confirmed issue?

## 8. Safety and limitations

- Public documentation and generated SDK only.
- No production endpoints contacted.
- No live chain queries or transactions.
- No Checker or Scheduler infrastructure tested.
- No private source, credentials, or non-public configuration accessed.
- No vulnerability confirmed.

Any future dynamic testing should require explicit written authorization and a defined test environment and scope. Potentially sensitive findings should remain private until ARO confirms its disclosure process.
