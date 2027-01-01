# Research 017 — ARO Node Local Data Storage and Secrets-Handling Review

**Project:** ARO Security Research Lab  
**Review type:** Public documentation and generated-interface review  
**Status:** Completed — local implementation and deployed configuration unverified  
**Date:** 1 January 2027

## 1. Objective

Review what public ARO documentation and public generated SDK interfaces reveal about local node data, identity material, and secrets handling.

The review focuses on documented onboarding data, key-management interfaces exposed by the public chain SDK, and whether public materials explain storage protection, access boundaries, backup, rotation, and deletion.

This is not a review of the user's machine or a live ARO node.

## 2. Scope and methodology

Reviewed:

- ARO Server Installation Guide
- ARO Desktop Installation Guide
- ARO Server and Desktop FAQ documentation
- Public repository `aro-network/aro-chain-js-sdk`, revision `c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf`
- Generated RPC interface file `types/interfaces/augment-api-rpc.ts`

The SDK file was reviewed as a generated interface description, not as proof that a particular RPC is enabled, remotely reachable, or callable by an untrusted party.

No local ARO installation, configuration directory, process environment, key store, wallet, or host filesystem was inspected. No secret, token, serial number, or private key was collected. No RPC endpoint was contacted and no key-management method was invoked.

## 3. Publicly documented data and identity workflow

### 3.1 Node serial number

ARO Server documentation says a 19-digit serial number is displayed in the local Web Console and entered in the ARO Dashboard as part of node activation. ARO Desktop documentation says the app generates a serial number after the operator starts the node, then the operator enters it in the Dashboard to complete first-time binding.

The public guides do not describe whether the serial number is a secret, a public identifier, a one-time enrollment code, or a value protected by an additional proof-of-possession step. Research 014 separately reviews the serial-number/device-binding lifecycle.

### 3.2 Chain identity and key registration

The public chain SDK's generated node interfaces include a node public key field and a `resetNodePubkey(nodeId,nodePubkey)` call. The manager and checker interfaces also expose public-key fields and registration/configuration calls.

These interfaces establish that public-key identity material is part of the chain's generated data model. They do not document where corresponding private keys are stored on a node, how they are generated, whether they are hardware-backed, or how key replacement is authorized in the deployed runtime.

### 3.3 Generated keystore RPC interface

At the reviewed SDK revision, `types/interfaces/augment-api-rpc.ts` describes an `author` RPC namespace with methods including:

- `hasKey(publicKey,keyType)` — documented as checking whether the keystore has a private key for a public key and key type.
- `hasSessionKeys(sessionKeys)` — documented as checking whether the keystore has private keys for supplied session public keys.
- `insertKey(keyType,suri,publicKey)` — documented as inserting a key into the keystore.

The `insertKey` method accepts a `suri` parameter in the generated interface. The interface alone does not establish the exact accepted secret format, whether the method is enabled in ARO deployments, which RPC transports expose it, or which authentication/authorization controls protect it.

This is a security-relevant interface to document, not evidence of an exposed vulnerability. No such method was invoked.

## 4. Storage and secrets-handling questions not answered by reviewed sources

The reviewed public materials do not establish:

- The filesystem paths used for node configuration, identity keys, credentials, or application state
- Whether secrets are encrypted at rest and, if so, how encryption keys are protected
- Whether private keys are stored in a Substrate keystore, OS credential store, hardware security module, TPM, or another mechanism in each ARO node product
- Which local users, processes, services, or containers can read key material
- Whether RPC access is local-only or remotely reachable, and how sensitive authoring/key-management RPC methods are restricted
- Whether RPC methods are disabled, allowlisted, authenticated, or protected by origin/network controls
- Whether secrets are redacted from logs, crash reports, diagnostic bundles, and support exports
- How keys and credentials are rotated, revoked, backed up, restored, or securely deleted
- Whether Desktop, Server, and Pod use the same key-storage and privilege model

These are documentation and implementation-visibility gaps. They do not demonstrate that the controls are absent.

## 5. Security-relevant observations

| ID | Observation | Evidence boundary |
|---|---|---|
| O-01 | Public onboarding guides describe serial-number-based node activation. | Documented workflow; serial-number secrecy and authorization properties unknown. |
| O-02 | Generated chain SDK node interfaces include public-key identity fields and a node public-key reset call. | Generated interface only; private-key storage and runtime authorization unknown. |
| O-03 | Generated SDK RPC definitions include keystore query methods and an `author.insertKey` method accepting a `suri` parameter. | Interface description only; deployment availability and RPC access controls unknown. |
| O-04 | Reviewed ARO guides do not describe local secret-storage paths, encryption-at-rest, key backup, or key-rotation procedures. | Documentation gap only. |

No observation above is a confirmed vulnerability.

## 6. Questions for ARO

1. Which key-management and keystore implementation is used by ARO Server, Desktop, and Pod?
2. Where are node identity private keys stored, and are they encrypted or protected by OS/hardware facilities?
3. Which process and operating-system account can access the keys?
4. Are authoring and keystore RPC methods such as `author.insertKey` enabled in any ARO node deployment?
5. If enabled, are these methods restricted to a local interface and protected by explicit authentication or authorization?
6. Are sensitive RPC methods disabled by default in production node configurations?
7. Are serial numbers treated as public identifiers or secrets, and what additional proof is required during binding?
8. What are the documented procedures for key rotation, revocation, backup, recovery, and secure deletion?
9. Are credentials and key material excluded or redacted from logs, diagnostics, crash reports, and support bundles?

## 7. Recommended documentation improvements

ARO could publish a product-specific secrets-handling guide covering:

- Key and credential inventory by node product
- Key generation, storage location, encryption, and access permissions
- RPC exposure defaults and sensitive-method restrictions
- Key rotation, revocation, recovery, and secure deletion
- Logging and diagnostic redaction
- Secure backup and restore guidance
- Differences between Desktop, Server, and Pod security boundaries

A machine-readable list of enabled RPC methods and their default network binding would also help operators verify that sensitive key-management interfaces are not unintentionally exposed.

## 8. Limitations

This review uses public documentation and generated SDK interfaces only. It does not establish the behaviour of a deployed node, a specific package version, or a production RPC configuration.

No user device or ARO node was inspected. No local files, environment variables, logs, keys, credentials, or serial numbers were read. No network endpoint or RPC method was accessed. No secret was generated, inserted, exported, or modified.

Generated SDK interfaces may describe capabilities that are disabled, restricted, or differently configured in deployed systems. A documentation gap must not be represented as proof that a control is missing.

## 9. Conclusion

Public ARO materials describe serial-number onboarding and expose public-key identity fields in generated chain interfaces. The public chain SDK also describes keystore-related RPC methods, including `author.insertKey`, but the reviewed sources do not explain whether these methods are enabled in ARO node deployments or how access is restricted.

The main result is a **secrets-handling and key-management documentation gap**. The available evidence is insufficient to determine how local node secrets are stored or protected in deployed ARO software. No vulnerability has been confirmed.

Further assessment would require product-specific implementation details or a test environment and written authorization from ARO defining the permitted scope.
