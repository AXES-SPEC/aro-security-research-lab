# Research 004 — On-Chain Node Identity and Registration Review

**Date:** 30 December 2026  
**Status:** Static review of public documentation and generated chain SDK types  
**Scope:** ARO-published documentation and `aro-chain-js-sdk` generated interfaces  
**Testing performed:** None; no chain queries or transactions submitted  
**Confirmed vulnerabilities:** None

## 1. Objective

Map the publicly visible data model and transaction interfaces related to Edge Node identity, account association, registration, binding, and status. Identify what these interfaces establish—and what they do not establish—about authentication and trust.

## 2. Sources reviewed

- [ARO Dashboard guide](https://docs.aro.network/node-operator-guide/become-operator/aro-dashboard/)
- [ARO Server installation guide](https://docs.aro.network/node-operator-guide/aro-server/aro-server-installation-guide/)
- [ARO Network Topology](https://docs.aro.network/aro-network/network/)
- [aro-chain-js-sdk — types/interfaces/types-lookup.ts](https://github.com/aro-network/aro-chain-js-sdk/blob/c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf/types/interfaces/types-lookup.ts)
- [aro-chain-js-sdk — types/interfaces/lookup.ts](https://github.com/aro-network/aro-chain-js-sdk/blob/c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf/types/interfaces/lookup.ts)
- [aro-chain-js-sdk — types/interfaces/augment-api-query.ts](https://github.com/aro-network/aro-chain-js-sdk/blob/c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf/types/interfaces/augment-api-query.ts)

The SDK files identify themselves as generated type definitions. They describe the chain interface exposed to SDK users; they are not the runtime pallet implementation and do not prove the full validation logic.

## 3. Documented onboarding flow

The ARO Dashboard guide says users create an ARO Account using email or Google sign-in, then manage the Edge Nodes linked to that account.

The ARO Server installation guide describes an activation flow in which an operator obtains a 19-digit serial number from the local Web Console and enters it in the Dashboard to have the software instance recognized.

This documents an account-and-device onboarding process. It does not disclose how the serial number is validated, whether it is cryptographically bound to a device, or how the Dashboard authenticates the node after activation.

## 4. On-chain data model exposed by the SDK

The generated SDK type `AroPrimitivesEdgenodeNode` exposes these fields:

| Field | SDK type | What can safely be said |
|---|---|---|
| `nodeId` | Bytes | Node identifier |
| `nodePubkey` | Bytes | Public-key field associated with the node |
| `userId` | Bytes | User identifier associated with the node |
| `deviceType` | Bytes | Device-type metadata |
| `regionCode` | Bytes | Region metadata |
| `trafficType` | u32 | Traffic-type value |
| `registerStatus` | Enum | Registration lifecycle state |
| `cheatStatus` | Enum | Anti-cheat/status classification |
| `reputationPoint` | i64 | Reputation value |
| `creator` / `updator` | AccountId32 | Accounts recorded as creator/updator |
| `createAt` / `updateAt` | u64 | Creation/update timestamps |

The same generated SDK exposes a user record with `userId`, optional `evmAccount`, and creator/updator account fields.

The `edgeNode.nodes` storage query is typed as a lookup by node ID returning an optional node record. The `user.users` query is typed as a lookup by user ID returning an optional user record.

## 5. Registration and binding calls

The generated `AroPalletEdgenodeCall` interface exposes calls named:

- `registerNode(nodeId, deviceType)`
- `bindNode(nodeId, userId, nodePubkey, regionCode)`
- `unbindNode(nodeId, userId)`
- `resetNodePubkey(nodeId, nodePubkey)`

It also exposes batch variants for registration, binding, and unbinding.

The generated `AroPalletUserCall` interface exposes:

- `createUser(userId)`
- `bindEvmAccount(userId, evmAccount, evmSignature)`

The presence of `evmSignature` in the account-binding call indicates that the interface accepts a signature parameter for that operation. The generated type alone does not reveal the exact message format, domain separation, signer-recovery rules, nonce handling, or replay protections.

## 6. Registration and status values

The SDK represents Edge Node registration status using three enum values:

1. `RsPendingBind`
2. `RsPendingActivate`
3. `RsActivate`

It also represents a separate node cheat-status enum:

- `CsNormal`
- `CsSuspicious`
- `CsBlacklist`

These are distinct fields in the node record. The SDK types do not explain the transitions between these states, the actors authorized to trigger them, or whether a blacklisted node can be reactivated.

## 7. Security interpretation and evidence limits

The public SDK interfaces expose a useful identity relationship:

**Node ID → node public-key field + user ID + region + lifecycle/status metadata**

They also expose an account relationship:

**User ID → optional EVM account + chain account metadata**

This is an interface-level data model, not proof that the node proves possession of the corresponding private key during network authentication.

The following security properties remain unverified:

1. **Key ownership:** Does the node prove possession of the private key corresponding to `nodePubkey` during binding or every network session?
2. **Key validation:** What key algorithm and encoding are accepted, and how are invalid or weak keys rejected?
3. **Binding authorization:** Which signed origin or privileged role may call `bindNode`, `unbindNode`, and `resetNodePubkey`?
4. **Account-binding signatures:** What exact message is signed by `evmSignature`, and how are chain/domain separation, freshness, and replay protection implemented?
5. **Lifecycle transitions:** What conditions and permissions govern PendingBind, PendingActivate, and Activate?
6. **Revocation:** What does unbinding do to active sessions, cached credentials, and node assignments?
7. **Device serial number:** How is the 19-digit serial number generated, protected, validated, and prevented from being reused or copied?
8. **Identity separation:** Is the on-chain node public key also the key used for PeerDTS or Edge-to-Keeper authentication, or are separate keys used?

These are questions for source-level review or official technical clarification, not claims of missing controls.

## 8. Safe next steps

1. Obtain the runtime pallet source corresponding to the SDK types, if publicly available.
2. Trace the dispatch logic and authorization checks for register, bind, unbind, and key-reset calls.
3. Locate the signature verification implementation for EVM account binding.
4. Request an official explanation of how node key possession is proved during network sessions.
5. Do not submit test transactions, query private interfaces, or test production services as part of this review.

## 9. Conclusion

Public ARO SDK types expose a structured Edge Node record, a separate user record, node registration/binding calls, an EVM-account binding call with a signature parameter, and distinct registration and anti-cheat status enums.

This is enough to map the public identity data model and define the next source-review questions. It is not enough to conclude that the node authentication implementation is secure or insecure.

**No vulnerability has been demonstrated.**


## 10. Follow-up — authorization interface review (30 December 2026)

A second pass examined the generated transaction and error definitions in the same SDK snapshot, and checked the public ARO GitHub organization for a corresponding runtime implementation.

### 10.1 What the generated SDK adds

The SDK's `augment-api-errors.ts` describes these Edge Node pallet errors:

- `IllegalSuperior`: “Tx caller is not superior”
- `UserIdNotMatch`: the supplied user ID does not match the node's currently bound user ID
- `NodeAlreadyBound`, `NodeNotBoundYet`, `NodeNotFound`, and `UserNotFound`
- length and batch-limit errors for node IDs, public keys, user IDs, region codes, and batches

The User pallet error list includes:

- `IllegalSuperior`: “Tx caller is not superior”
- `InvalidSignature`: “Invalid EVM signature”
- `InvalidEvmAddress`, `InvalidUserId`, and existence/lookup errors

These descriptions are useful evidence that the Edge Node and User pallets distinguish a privileged “superior” transaction caller, and that the EVM-account binding path has a signature-validation error. They do not reveal how the superior is selected, what account is configured as superior, or the exact signature verification algorithm.

### 10.2 What the call interfaces do — and do not — expose

The generated Edge Node calls take these explicit parameters:

- `bindNode(nodeId, userId, nodePubkey, regionCode)`
- `unbindNode(nodeId, userId)`
- `resetNodePubkey(nodeId, nodePubkey)`

There is no separate node-private-key signature or proof-of-possession parameter in these call signatures. The calls are submitted as ordinary chain extrinsics, which are signed by a chain account through the SDK.

This means the public interface does **not expose an explicit node-key possession proof as a call argument** for binding or resetting the key. It does not prove that no such check exists elsewhere: runtime code could derive or validate additional properties, and node authentication may occur in a separate off-chain protocol. The generated interface cannot settle that question.

The `UserIdNotMatch` error suggests that at least one Edge Node operation checks consistency between a supplied user ID and the node's currently bound user ID. The SDK metadata does not identify which calls use that check or show the complete authorization flow.

### 10.3 Public runtime-source availability

The SDK README identifies the underlying chain repository as `AroNetwork/aro-chain` and explains that generated types are produced from chain metadata obtained through `state_getMetadata`. However, the runtime source repository was not available in the public ARO organization repository listing reviewed for this follow-up. The accessible public SDK is therefore an interface/metadata artifact, not the Rust dispatch implementation needed to inspect origin checks and key validation directly.

This is a public-visibility limitation, not evidence that the runtime source is absent internally or that the implementation lacks controls.

### 10.4 Updated assessment

| Question | Evidence-based status |
|---|---|
| Are node binding operations protected by a privileged caller check? | The SDK error metadata documents an `IllegalSuperior` error for the Edge Node pallet. This strongly indicates a superior-role authorization check exists in at least one Edge Node dispatch path; the exact calls and role configuration remain unknown. |
| Is the EVM-account binding signature validated? | The User pallet exposes an `InvalidSignature` error and a `bindEvmAccount` call with an `evmSignature` parameter. Exact message, signer, freshness, and replay protections remain unknown. |
| Does `bindNode` prove possession of the node private key? | Not established. No explicit node-key proof parameter appears in the generated call signature; runtime and off-chain authentication code are unavailable in this review. |
| Is `resetNodePubkey` restricted to an authorized actor? | The Edge Node pallet exposes `IllegalSuperior`, but the generated SDK does not map that error to a specific call. Exact reset authorization remains unverified. |
| Can a bound user's identity be checked? | The pallet defines `UserIdNotMatch` with a description referring to the node's current bound user ID. The precise call path is not exposed by the generated error metadata. |

### 10.5 Next questions for ARO

1. Does the `superior` role authorize `registerNode`, `bindNode`, `unbindNode`, and `resetNodePubkey`, and how is that role controlled and audited?
2. Does the node prove possession of its new private key when `bindNode` or `resetNodePubkey` is called, or is possession first checked during a separate network handshake?
3. Are node keys distinct from chain-account keys and EVM-account signatures?
4. Can ARO provide the public runtime pallet source or a security-focused explanation of the relevant dispatch checks?

No transactions were submitted, no chain endpoint was queried, and no live system was tested. No vulnerability has been demonstrated.
