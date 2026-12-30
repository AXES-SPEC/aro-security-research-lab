# Research 005 — Privileged Control-Plane and Manager Authentication Interface Review

**Date:** 30 December 2026  
**Status:** Static review of public generated chain SDK types  
**Scope:** Manager, operator, and superior-role interfaces in `aro-chain-js-sdk`  
**Testing performed:** None; no chain queries or transactions submitted  
**Confirmed vulnerabilities:** None

## 1. Objective

Extend the node-identity review by mapping the public SDK interfaces for privileged administration, manager registration, operator association, manager authentication, and role-related events. The goal is to identify what the public interface reveals about the control plane and what still requires runtime-source or maintainer confirmation.

## 2. Sources reviewed

- [ARO chain JavaScript SDK repository](https://github.com/aro-network/aro-chain-js-sdk)
- [Generated transaction definitions — augment-api-tx.ts](https://github.com/aro-network/aro-chain-js-sdk/blob/c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf/types/interfaces/augment-api-tx.ts)
- [Generated error definitions — augment-api-errors.ts](https://github.com/aro-network/aro-chain-js-sdk/blob/c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf/types/interfaces/augment-api-errors.ts)
- [Generated lookup definitions — lookup.ts](https://github.com/aro-network/aro-chain-js-sdk/blob/c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf/types/interfaces/lookup.ts)
- [Generated event definitions — augment-api-events.ts](https://github.com/aro-network/aro-chain-js-sdk/blob/c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf/types/interfaces/augment-api-events.ts)

These are generated SDK/metadata definitions. They describe calls, data structures, errors, and events exposed to SDK users. They do not reveal the complete runtime dispatch implementation, origin checks, signature payload construction, or deployment configuration.

## 3. Superior-role pattern

The generated SDK exposes a `setSuperior(newSuperior)` call in multiple ARO pallets, including the Edge Node, User, Manager, and other modules. Their error definitions include:

- `SuperiorNotSet`: superior account has not been configured.
- `IllegalSuperior`: transaction caller is not superior.

The relevant pallets also expose a `SuperiorSet` event carrying an `AccountId32`.

### What this establishes

The public interface consistently models a privileged account called a **superior** and documents a caller-authorization error in several modules. This is stronger evidence of a role-based administrative control plane than the Edge Node error alone.

### What it does not establish

The generated SDK does not tell us:
- who can initially set the superior;
- whether superior changes require Root, governance, a multisig, or another origin;
- whether all pallets use the same superior account;
- whether changing the superior is delayed, announced, or constrained;
- whether the current superior is protected by hardware-backed key custody or operational controls.

The existence of a `setSuperior` call must not be interpreted as proof that any ordinary account can change the role. The actual origin filter is defined in runtime code, which was not available in this review.

## 4. Manager and operator relationship

The generated manager data structure exposes:

- `managerAccount`
- optional `operatorAccount`
- host address and HTTP/WebSocket/chain API/RPC ports
- `regionCode`
- registration and working status
- creator/updator account metadata and timestamps

The operator structure exposes:

- `operatorAccount`
- optional `managerAccount`
- optional `evmAccount`
- name, description, and website
- creator/updator account metadata and timestamps

The SDK therefore exposes a structured relationship between a manager account, an operator account, network endpoint metadata, and a region. This is an interface-level map only; it does not prove whether endpoint values are reachable, trusted, or used by a particular production service.

## 5. Manager authentication interfaces

The generated Manager pallet exposes these relevant calls:

- `registerManager(hostAddress, managerHttpPort, managerWsPort, chainApiPort, chainRpcPort)`
- `bindManager(managerAccount, managerSignature, forceUnbind)`
- `bindOperatorEvmAccount(evmAccount, signature)`
- `activateManager(license)`
- `setManagerRegion(regionCode)`
- `updateManagerConnParams(...)`
- `setSuperior(newSuperior)`

The `managerSignature` field is a fixed 64-byte value in the generated type definitions. The Manager pallet also defines an `InvalidManagerSignature` error. The operator EVM-binding call accepts a signature parameter.

These interfaces indicate signature checks are part of at least some manager/operator association flows. The SDK does not reveal:
- the exact bytes signed;
- which key must sign;
- whether signatures include chain ID, genesis hash, account IDs, nonce, expiry, or purpose/domain separation;
- whether signatures are one-time or replayable;
- whether `forceUnbind` has additional restrictions;
- whether the manager signature is verified against a registered manager key or another identity.

The `activateManager(license)` call and corresponding invalid-license errors also indicate a license-validation path. The license format and validation mechanism are not visible in these generated definitions.

## 6. Lifecycle and audit metadata

The Manager registration status enum contains:

1. `RsPendingBind`
2. `RsPendingConfig`
3. `RsPendingActivate`
4. `RsActivate`

The working-status enum contains:

- `WsWorking`
- `WsOffline`
- `WsBlock`

The generated events include manager registration, operator creation, operator-manager binding, manager region assignment, connection-parameter updates, manager activation, operator EVM-account binding, and working-status changes. Several events include a `creator` or `updator` account and timestamp.

This provides an auditable event vocabulary in the public interface. It does not prove that events are emitted for every security-relevant state change or that off-chain consumers correctly verify them.

## 7. Security questions and evidence status

| Question | Current evidence-based status |
|---|---|
| Is there a privileged administrative role? | Yes, the SDK repeatedly exposes a `superior` account concept, `SuperiorSet` events, and `IllegalSuperior` errors. |
| Who can appoint or replace the superior? | Unknown; requires runtime origin/dispatch logic. |
| Is manager binding signature-protected? | The call accepts a fixed 64-byte `managerSignature` and the pallet defines `InvalidManagerSignature`. The signing and verification rules remain unknown. |
| Is operator EVM binding signature-protected? | The call accepts a signature parameter. Exact validation rules remain unknown. |
| Are manager endpoints stored on-chain? | Endpoint address and port fields appear in the manager record and registration/update calls. This does not establish the security of the endpoint or its transport. |
| Is manager activation gated? | The interface includes an activation call, license-related errors, and lifecycle states. The exact validation and authorization logic remain unknown. |
| Is the manager/operator relationship auditable? | The SDK exposes relevant events with account identifiers and timestamps. Completeness and off-chain monitoring are not assessed. |

## 8. Safe next steps

1. Ask ARO how superior accounts are initially appointed, rotated, and protected.
2. Request the exact signing-message specification and replay-protection rules for `bindManager` and `bindOperatorEvmAccount`.
3. Ask whether manager connection endpoints are protected by TLS and how endpoint changes are authenticated.
4. Obtain the runtime pallet source or an official security explanation for manager/operator authorization and license validation.
5. Keep any sensitive deployment details private and follow ARO's disclosure guidance.

No chain endpoint was queried, no transaction was submitted, no signature was generated or tested, and no live manager endpoint was contacted.

## 9. Conclusion

The public SDK reveals a consistent superior-role pattern across multiple pallets and a manager/operator control plane with explicit account relationships, signature-bearing association calls, license-gated activation interfaces, lifecycle states, and audit-oriented events.

This is useful architecture evidence and provides specific questions for the ARO technical team. It is not evidence of a vulnerability or proof that the underlying implementation is secure.

**No vulnerability has been demonstrated.**
