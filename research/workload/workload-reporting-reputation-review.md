# Research 006 — Workload Reporting, Reputation, and Cheat-Status Review

**Review date:** 30 December 2026  
**Status:** Public documentation and generated-SDK static review  
**Scope:** Workload submission, manager attribution, processing state, reputation deltas, and cheat-status records  
**Testing performed:** No chain endpoint queries, no transactions, no live Keeper/Manager testing  
**Confirmed vulnerabilities:** None

## 1. Objective

Map the publicly documented workload-validation design against the on-chain interfaces exposed by ARO's public JavaScript SDK. Determine what can be established about report submission, manager attribution, batch processing, reputation changes, and suspicious/blacklist status. Identify the missing implementation evidence needed to assess integrity and authorization.

This is a static interface review, not a runtime audit. Generated SDK types reveal callable methods, storage shapes, events, and error names, but not the complete Rust dispatch logic or off-chain validation pipeline.

## 2. Sources and reproducibility

### Official ARO documentation

- [Network Topology](https://docs.aro.network/aro-network/network/)
- [Work Proof (GPoW)](https://docs.aro.network/aro-network/work-proof/)
- [Consensus (GPoS)](https://docs.aro.network/aro-network/consensus/)

### Public chain SDK

- [aro-chain-js-sdk repository](https://github.com/aro-network/aro-chain-js-sdk)
- [SDK README](https://github.com/aro-network/aro-chain-js-sdk/blob/c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf/README.md)
- [Workload call definitions](https://github.com/aro-network/aro-chain-js-sdk/blob/c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf/types/interfaces/augment-api-tx.ts)
- [Workload storage/query definitions](https://github.com/aro-network/aro-chain-js-sdk/blob/c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf/types/interfaces/augment-api-query.ts)
- [Workload data structures and call metadata](https://github.com/aro-network/aro-chain-js-sdk/blob/c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf/types/interfaces/lookup.ts)
- [Workload events](https://github.com/aro-network/aro-chain-js-sdk/blob/c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf/types/interfaces/augment-api-events.ts)
- [Workload errors](https://github.com/aro-network/aro-chain-js-sdk/blob/c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf/types/interfaces/augment-api-errors.ts)
- [Generated type declarations](https://github.com/aro-network/aro-chain-js-sdk/blob/c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf/types/interfaces/types-lookup.ts)

The SDK default-branch files retrieved for this review match the reviewed generated interface definitions. The SDK README says its types are generated from ARO chain metadata and identifies `AroNetwork/aro-chain` as the underlying chain repository. A direct repository lookup for that runtime repository was unavailable to this review (GitHub returned 404). This does not establish whether the source is private, renamed, or otherwise inaccessible.

## 3. What ARO documentation says

The Network Topology documentation describes Edge Nodes generating work reports on a recurring report epoch. It says multiple Keeper Nodes cross-validate reports using multiple sources, including heartbeats, network-traffic tracking, and random challenges. Edge Nodes are assigned a changing set of Keeper Nodes each epoch.

The same documentation distinguishes:
- Monitoring Nodes, described as capable nodes that perform comprehensive validation and act as ultimate arbiters;
- Checker Nodes, described as smaller, distributed nodes that randomly test nearby Edge Node behavior and resource capabilities.

The GPoW documentation describes TEE-backed proof generation, ZK/zkVM proof verification, and random challenges. It says workload proofs are submitted to the GPoS module for validation and that verified work is rewarded while fraudulent or delayed proofs may be penalized.

The GPoS documentation describes Keeper validation, cross-validation, consensus, staking collateral, and slashing for improper validation or fraudulent approval.

**Interpretation:** These are the published protocol design claims. Documentation alone does not show the exact deployed implementation, which components produce each input, or how the proof-verification result is connected to the workload records exposed in the chain SDK.

## 4. Workload pallet: exposed submission interface

The generated SDK exposes these workload extrinsics:

| Extrinsic | Inputs exposed by SDK | What the interface indicates |
|---|---|---|
| `submitWorkreports` | `epoch`, vector of `(nodeId, u64 score)` | A batch of per-node workload scores for an epoch |
| `submitReputationPoints` | `era`, vector of `(nodeId, i64 delta)` | A batch of signed reputation-point changes for an era |
| `submitCheatStatus` | `era`, vector of `(nodeId, cheatStatus)` | A batch of node-status changes for an era |
| `updateParam` | parameter key and `u32` value | Administrative configuration of workload timing, batch sizes, and history/window depths |
| `setSuperior` | new superior account | Sets the pallet's privileged superior account |

The public call signatures contain node IDs and scores/deltas/status values. They do not include a TEE attestation, ZK proof, Keeper vote set, heartbeat evidence, traffic measurement, challenge transcript, or proof hash as an argument to these three workload submission calls.

This is an interface-level observation only. Proofs or validation evidence may be checked off-chain, in another pallet, in a separate transaction, or by a runtime hook before these aggregate values are submitted. The SDK cannot answer that question.

## 5. Manager attribution and multi-source records

The workload storage interface exposes the following structures:

- `workreports(epoch, nodeId)` returns an optional map from `AccountId32` manager accounts to workreport records.
- `reputationPointChangeRequests(era, nodeId)` returns an optional map from manager accounts to signed reputation deltas.
- `cheatStatusChangeRequests(era, nodeId)` returns an optional map from manager accounts to requested cheat statuses.
- `cheatStatusResults(era, nodeId)` exposes a processed cheat-status result.
- `reputationDeltaPoints(era, nodeId)` exposes a processed reputation delta.
- `nodeWorkloads(epoch, nodeId)` exposes a node workload score.

The stored `Workreport` record contains a score and creation/update timestamps. A node-workload record contains a score and creation timestamp. Manager-level workload summaries also exist:
- `managerWRWorkloads(epoch, managerAccount)`
- `managerRPWorkloads(era, managerAccount)`
- `managerCSWorkloads(era, managerAccount)`

Each manager summary includes the period, manager account, number of nodes reported, a score, and timestamps.

### Security significance

The storage shape is consistent with per-manager submissions being retained for a node and period, rather than only a single anonymous value. That could support comparison between managers or sources.

However, the interface does not reveal:
- whether multiple managers must report the same node before processing;
- whether managers are independent Keeper operators or can share ownership/control;
- how conflicting manager values are reconciled;
- whether reports are weighted, thresholded, averaged, or decided by a quorum;
- how a manager is authorized to report for a given region or assigned Edge Node;
- whether the submitted manager identity is tied to a specific Checker/Monitoring Node identity;
- how duplicate, late, missing, or corrected reports are handled.

The presence of a map keyed by manager account is not proof that independent cross-validation is enforced.

## 6. Batch processing and timing controls

The SDK exposes separate processing-history storage for work reports, reputation points, and cheat status. Each process record includes:
- epoch or era;
- total node count;
- processed node count;
- start and update timestamps;
- a status enum: `Init`, `Processing`, or `Done`;
- an optional `pageNextKey` used for pagination.

The workload pallet exposes parameters:
- `EpochLength`
- `EraLength`
- `WorkreportProcessBatchSize`
- `ReputationPointProcessBatchSize`
- `CheatStatusProcessBatchSize`
- `HistoryEpochDataDepth`
- `HistoryEraDataDepth`
- `EpochDataSubmitWindowLength`
- `EraDataSubmitWindowLength`

The SDK also exposes current and pending epoch/era data and historical epoch/era records.

### Security significance

The separate processing pipelines and pagination fields suggest the workload system is designed to process records in bounded batches rather than necessarily updating all nodes in one transaction. This is relevant to availability, completion monitoring, and consistency across large datasets.

The SDK does not reveal the actual parameter values, allowed ranges, who can change them, how processing resumes after failure, whether a partially processed batch can be replayed safely, or whether consumers can distinguish stale/incomplete results from final results without checking all relevant state.

## 7. Reputation system

The reputation submission call accepts signed `i64` deltas for node IDs and an era. The corresponding request record stores the delta and timestamps. The processed reputation delta record stores the delta and creation timestamp. A per-manager reputation workload summary tracks the number of nodes reported and a score.

The Edge Node record exposed elsewhere in the SDK includes a `reputationPoint: i64` field. This provides an interface-level link between reputation processing and a persistent node reputation value.

### What is established

- Reputation changes are represented as signed deltas, so the data model supports increases and decreases.
- Requests are associated with an era, node ID, and manager account.
- The SDK exposes both submitted request data and processed delta data.
- Processing has its own batch history and completion state.

### What remains unknown

- The formula used to derive reputation changes.
- Whether reputation changes are based on uptime, workload quality, challenge success, reports, penalties, or a combination.
- Whether multiple manager requests are aggregated, voted on, or selected by another rule.
- Whether there are upper/lower bounds, decay, cooldowns, appeal/reversal paths, or anti-griefing protections.
- Whether a manager can submit a large positive or negative delta and what prevents abuse.
- Whether changes are idempotent and how duplicate era/node submissions are rejected.
- Whether a node can inspect the evidence and manager attribution behind its own reputation change.

No conclusion about the fairness or correctness of the reputation algorithm can be made from the public SDK types.

## 8. Cheat-status system

The SDK defines three states:
- `CsNormal`
- `CsSuspicious`
- `CsBlacklist`

The submission call accepts an era and a vector of node ID/status pairs. The corresponding change-request storage is keyed by era and node ID and contains a map of manager accounts to requested statuses. A separate result storage item exposes the processed result. A dedicated processing-history item tracks progress.

### Security significance

The model separates manager-submitted status requests from a processed result. That distinction is important: the final status need not be identical to any single manager's request.

But the SDK does not show how disagreement is resolved, what evidence is required, whether blacklisting needs a higher threshold than suspicious status, whether a node is notified, or whether there is an appeal/review mechanism. It also does not expose the reason, evidence reference, or adjudicator in the final status record.

The labels are status names only; they do not reveal the consequences of each state. For example, the interface alone does not prove that `CsBlacklist` automatically disables a node or forfeits rewards.

## 9. Authorization and input constraints exposed by errors

The workload pallet's generated error definitions include:

- `SuperiorNotSet`
- `IllegalSuperior`
- `ManagerNotFound`
- `ManagerNotActivate`
- `ManagerBlocked`
- `InvalidCurrentEpoch` / `InvalidCurrentEra`
- `InvalidSubmitEpoch` / `InvalidSubmitEra`
- `GenesisEpochNotAllowed` / `GenesisEraNotAllowed`
- `ManagerLimitExceeded`
- `NodeScoresCountExceedPerReqLimit`
- `NodePointsCountExceedPerReqLimit`
- `NodeDatasCountExceedPerReqLimit`
- `InvalidParamValueRange`
- `InvalidPageNextKey`

The generated descriptions state that only the previous epoch or previous era may be submitted, and that the genesis epoch/era is not accepted for these submissions. They also indicate a privileged superior check, manager activation/block status checks, per-request count limits, and parameter-range validation.

### Important limitation

The SDK exposes the error vocabulary, but it does not map each error to a specific extrinsic or reveal the order and completeness of checks. For example, the presence of `IllegalSuperior` does not by itself prove which of the four workload calls require superior origin. Likewise, a per-request count error does not reveal the numeric maximum or whether the limit is consistently enforced in every path.

## 10. Events and auditability

The workload pallet exposes events for:
- `WorkreportsSubmitted(manager, epoch, nodesCount, submittedAt)`
- `ReputationPointChangeRequestsSubmitted(manager, era, nodesCount, submittedAt)`
- `CheatStatusChangeRequestsSubmitted(manager, era, nodesCount, submittedAt)`
- processing start/end for each pipeline;
- epoch and era start/end;
- parameter changes, including old/new values, updater account, and timestamp;
- superior-account changes.

These events provide a useful public audit trail for batch submission, processing progress, configuration changes, and privileged-role changes.

They do not necessarily expose every node-level value or the evidence supporting it. A robust independent monitor would need to correlate events with storage snapshots and relevant node/manager lifecycle events, and would need to know whether event retention and history-depth settings permit complete reconstruction.

## 11. Preliminary trust-boundary assessment

| Trust boundary | Public evidence | What still needs verification |
|---|---|---|
| Edge Node proof generation → Keeper validation | Docs describe TEE, ZK, heartbeats, traffic tracking, and random challenges | Proof formats, attestation roots, challenge generation, verifier implementation |
| Keeper validation → manager submission | SDK shows manager-attributed score/status/delta submissions | How Keeper consensus results are converted into manager submissions; manager-to-Keeper identity mapping |
| Manager submission → on-chain storage | SDK shows manager-keyed requests and batch events | Exact origin checks, manager eligibility, duplicate handling, per-node constraints |
| Submitted requests → processed results | Separate request/result storage and batch histories | Aggregation/quorum algorithm, deterministic processing, replay/recovery behavior |
| Processed reputation/status → node state and rewards | Edge Node record has reputation and cheat-status fields; docs describe incentives/penalties | Exact state transition, reward impact, slashing/appeal rules, timing consistency |

## 12. Priority questions for ARO maintainers

1. Which runtime implementation receives GPoW proofs, and where are TEE attestations and ZK proofs actually verified?
2. Are the workload extrinsics submitted only by a configured superior/authorized scheduler, or can activated managers submit directly? Which origin check applies to each extrinsic?
3. What is the mapping between Manager accounts, Monitoring Nodes, Checker Nodes, and Keeper identities?
4. How are reports from multiple managers combined? Is there a quorum, threshold, weighted vote, or other deterministic rule?
5. How are duplicate, conflicting, missing, late, and corrected reports handled?
6. What are the exact reputation formula, delta bounds, decay rules, and reversal/appeal process?
7. What evidence and thresholds are required for `CsSuspicious` versus `CsBlacklist`, and what operational consequences follow?
8. What are the configured batch sizes, submit windows, history depths, and maximum per-request counts on each network?
9. How does processing recover after interrupted batches, and how can an external observer verify that all records were processed exactly once?
10. Is the runtime pallet source available for an independent read-only review, or can ARO provide a security-focused explanation of the dispatch and processing logic?

## 13. Limitations and safety

- This review used public ARO documentation and generated SDK definitions only.
- The SDK README identifies an underlying `AroNetwork/aro-chain` repository, but that repository was not accessible through the available public GitHub lookup during this review.
- No RPC endpoint or live chain was queried.
- No transactions, test submissions, random challenges, or signatures were generated.
- No production deployment configuration, Keeper logs, TEE attestation material, ZK verifier code, private runtime source, or reward-calculation backend was available.
- Absence of a field from the SDK submission interface does not prove the corresponding check is absent from the system.
- No vulnerability has been reproduced or confirmed.

## 14. Conclusion

The public interface exposes a structured workload pipeline: manager-attributed per-node reports, separate reputation and cheat-status requests, processed results, paginated batch-processing state, configurable timing and batch controls, authorization-related errors, and events that support partial auditability.

The most important unresolved security question is the **bridge between Keeper/GPoW validation and manager-attributed on-chain submissions**. The public documentation describes cross-validation and cryptographic proof checks, while the public workload extrinsics accept aggregate scores, deltas, and status labels rather than proof objects. That may be an intentional architecture in which proofs are verified before aggregation, but the available public source does not let us verify that link.

This is a documentation/source visibility gap and a set of concrete review questions—not a confirmed vulnerability. Further work should wait for runtime-source access or a maintainer explanation, and any sensitive details should remain private until ARO confirms its disclosure process.
