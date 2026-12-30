# Research 011 — Public Edge Node Software and Checker Task-Response Review

**Status:** Public-source review completed; implementation visibility gap documented  
**Scope:** Public ARO documentation, public ARO GitHub repositories, and generated public chain SDK interfaces  
**Testing:** Static review only. No production endpoints, node software, wallets, or live chain were contacted.

## 1. Objective

Research 010 found that ARO documentation describes randomized Checker tasks as part of effective Edge Node uptime, but the public chain SDK did not expose an obvious Checker task dispatch or response-submission interface.

This review follows the other side of that process: the Edge Node software expected to receive and answer those tasks. The goal is to determine whether public source code documents the task-response protocol, node authentication, freshness/replay controls, and the connection between a successful response and uptime scoring.

## 2. Sources reviewed

### Official ARO documentation

- [Network Topology](https://docs.aro.network/aro-network/network/)
- [Node Quantification](https://docs.aro.network/node-operator-guide/improve-performance/node-quantification/)
- [Get ARO Lite](https://docs.aro.network/node-operator-guide/aro-lite/get-aro-lite/)
- [ARO Lite Installation Guide](https://docs.aro.network/node-operator-guide/aro-lite/aro-lite-installation-guide/)
- [Get ARO Server](https://docs.aro.network/node-operator-guide/aro-server/get-aro-server/)
- [ARO Server Installation Guide](https://docs.aro.network/node-operator-guide/aro-server/aro-server-installation-guide/)
- [Developer Guide Overview](https://docs.aro.network/developer-guide/overview/)

### Public GitHub material

- [ARO Network organization](https://github.com/aro-network)
- [ARO documentation repository](https://github.com/aro-network/aro-docs)
- [ARO chain JavaScript SDK](https://github.com/aro-network/aro-chain-js-sdk), reviewed at the previously pinned revision `c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf`
- [ARO official website repository](https://github.com/aro-network/aro-official-website)

Search terms included Checker, task, heartbeat, Edge Node, WebSocket, ARO Lite, serial number, and node/client terminology. Search results surfaced documentation, website code, and generated SDK interfaces, but did not identify a public Edge Node runtime repository or task-response client implementation. This is a bounded search result, not proof that no such repository exists.

## 3. What the documentation establishes

### Checker task purpose

ARO's Node Quantification documentation says uptime is task-based rather than a simple process-online check. Checker Nodes periodically and randomly send tasks to Edge Nodes. Successful completion counts as effective online time; tasks require basic connectivity, stable networking, and prompt responses.

The documentation does not specify:
- The task request schema or transport.
- How an Edge Node identifies or authenticates the Checker.
- How the Edge Node authenticates the task as legitimate.
- The response schema, signature, or integrity protection.
- A nonce, sequence number, timestamp window, or other freshness mechanism.
- How retries, timeouts, duplicate responses, and late responses are handled.
- How a Checker result becomes an uptime record or score.

### Network-level context

The Network Topology documentation separately describes:
- Edge Node-to-Edge Node communication through PeerDTS.
- Long-lasting WebSocket connections between Edge Nodes and multiple Keeper Nodes, rotated periodically using an on-chain random function.
- Keeper cross-validation of work reports using heartbeats, network traffic tracking, and random challenges.
- Checker Nodes as distributed participants that test nearby Edge Node behaviour and resource capabilities.

These descriptions establish intended architecture, not the deployed message-level implementation. The docs do not explicitly say that the Checker task protocol uses PeerDTS or the Edge-to-Keeper WebSocket channel. Those paths must remain distinct unless ARO confirms their relationship.

## 4. What public node distribution material establishes

### ARO Lite

ARO documentation describes ARO Lite as a lightweight browser extension and says it helps establish a distributed population of Checker Nodes. Its installation guide describes dashboard pairing using a serial number. Current documentation also says ARO Lite is no longer actively provided to new users and recommends ARO Desktop for supported desktop platforms.

The public material reviewed does not expose ARO Lite source code for the task execution/response path. The Chrome Web Store listing provides product-level description and metadata, not auditable source for the protocol.

### ARO Server

The ARO Server installation guide provides a downloadable Debian package and describes initialization using a 19-digit serial number from the local Web Console, followed by dashboard activation. The public guide therefore documents a distribution and registration workflow, but not the Edge Node task-response implementation.

The downloadable package is a binary distribution artifact, not source code. This review did not download, execute, unpack, or reverse engineer it. No assumptions are made about its internal design.

## 5. SDK cross-check

The pinned generated SDK revision exposes the custom Checker pallet's public interface:

- Storage: `checkers`, `checkersCount`, `schedulerDB`, and `superior`.
- Calls: `registerChecker`, `activateChecker`, `deactivateChecker`, `setScheduler`, `updateSchedulerConnParams`, and `setSuperior`.
- Events: Checker registration/activation/deactivation and Scheduler configuration changes.

In the reviewed Checker pallet interfaces, no explicitly named task assignment, task response, task-result submission, challenge transcript, or Checker-derived uptime scoring call/event/storage item was identified.

Two SDK search results require careful separation from ARO's Checker protocol:

1. The standard Substrate `pallet_scheduler` exposes generic on-chain scheduled-call and retry types. These are not evidence of ARO Checker task scheduling or Edge Node task dispatch.
2. The standard Substrate `imOnline` heartbeat interface is associated with validator availability. Its existence does not establish that Edge Nodes submit Checker task responses through it.

The SDK is generated metadata, not the chain runtime source. Missing interfaces in this SDK review do not prove that an off-chain service, private runtime component, or other unreviewed repository does not implement the workflow.

## 6. Security questions that remain unanswered

| Area | Evidence needed |
|---|---|
| Checker identity | How does an Edge Node verify that a task came from an authorized Checker? |
| Edge Node identity | How does the Checker bind a response to the registered Edge Node and its current session? |
| Message integrity | Are requests and responses authenticated and integrity-protected end-to-end? |
| Freshness | Are unpredictable task IDs/nonces, expiry windows, or sequence checks used to reject replay? |
| Task authorization | Can a node distinguish a valid assigned task from an unsolicited request? |
| Response validation | What exactly constitutes success, and is the response cryptographically bound to the task? |
| Retry handling | How are duplicate, delayed, retried, and out-of-order messages treated? |
| Score attribution | Which service or on-chain/off-chain process records successful tasks and updates effective uptime? |
| Regional assignment | How are Checker-to-Edge-Node assignments authorized and refreshed? |
| Failure handling | How are Checker outages, network partitions, and disputed results handled? |

These are unanswered design questions, not confirmed weaknesses.

## 7. Assessment

The public documentation describes the purpose of Checker tasks and their relationship to effective uptime. Public node installation material documents how ARO Lite and ARO Server are distributed and registered. The public generated SDK exposes Checker registration and Scheduler configuration.

However, the public material reviewed does not reveal the Edge Node runtime source or the message-level task-response protocol. It is therefore not possible to verify from these sources how task requests are authenticated, how responses are bound to node identity, how replay is prevented, or how the result is committed to uptime scoring.

**Conclusion:** This is an implementation-visibility gap in the reviewed public materials. It is not evidence of a vulnerability. No vulnerability is claimed.

## 8. Questions for ARO

1. Is there a public repository or source release for the current ARO Desktop/Server Edge Node runtime, or a supported source-level client that can be reviewed?
2. Is there a protocol specification for Checker task requests and Edge Node responses?
3. How does an Edge Node authenticate a Checker and verify that a task is authorized for it?
4. How are responses authenticated and bound to a registered Edge Node identity?
5. What freshness/replay protections are used for task IDs, nonces, timestamps, or sequence numbers?
6. Which service or runtime component records successful Checker tasks and translates them into effective uptime?
7. Is there a sanctioned test harness or staging environment for reviewing this protocol, and what is the approved responsible-disclosure channel?

## 9. Methodology and safety boundary

- Public documentation and public repository material only.
- No production endpoint contacted.
- No ARO Server or ARO Lite package downloaded, executed, unpacked, or reverse engineered.
- No node registration, wallet interaction, chain query, or transaction.
- No task spoofing, replay attempts, scanning, fuzzing, or load testing.
- No credentials, private repositories, or private infrastructure accessed.
- Any dynamic testing requires explicit written authorization and a defined test scope.

## 10. Next step

Request the public Edge Node source repository or protocol specification from ARO. If source cannot be shared, ask for a documented test harness and a written scope for a controlled review. Continue with public-only research until that boundary is clarified.
