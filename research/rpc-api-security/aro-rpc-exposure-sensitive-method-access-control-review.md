# Research 018 — ARO RPC Exposure and Sensitive Method Access-Control Review

**Project:** ARO Security Research Lab  
**Review type:** Public documentation and generated-interface review  
**Status:** Completed — deployed RPC configuration unverified  
**Date:** 1 January 2027

## 1. Objective

Review what public ARO documentation and generated SDK material disclose about RPC transport, endpoint binding, method exposure, and access controls for sensitive RPC methods.

This review follows Research 017, which identified keystore-related methods in the generated SDK interface. The goal is to distinguish SDK capability descriptions from evidence of actual RPC exposure in deployed ARO node software.

## 2. Scope and methodology

Reviewed:

- Public repository `aro-network/aro-chain-js-sdk`, revision `c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf`
- SDK `README.md`
- Generated `types/interfaces/augment-api-rpc.ts`, blob SHA `797772d173aef89a429491acf59b544f0bb90e4a`
- ARO Server Installation Guide in `aro-network/aro-docs`, revision `a91aa3f398744baeb4c918a512a637e45468bdda`

No RPC endpoint was contacted. No port scan, method enumeration, authentication test, credential attempt, or RPC request was performed. No ARO package was downloaded or executed.

## 3. Public evidence

### 3.1 SDK connection example

The SDK README demonstrates connecting with Polkadot.js using:

```javascript
new WsProvider("ws://localhost:9944")
```

The example uses a local WebSocket URL. It demonstrates how an SDK consumer may connect to a local node, but it does not establish the bind address, transport, authentication, or remote exposure of any ARO production or testnet node.

The README also shows a metadata retrieval example using `http://localhost:9944`. This is a local development example, not evidence that an ARO node exposes HTTP RPC on a public interface.

### 3.2 Generated RPC method definitions

The generated SDK interface includes standard Substrate/Polkadot RPC namespaces and methods, including:

- `author.hasKey`
- `author.hasSessionKeys`
- `author.insertKey`
- `author.rotateKeys`
- `author.pendingExtrinsics`
- `author.submitExtrinsic`
- `rpc.methods`, described as retrieving the list of RPC methods exposed by a node
- `system.health`, `system.peers`, and other node-information methods

The generated file is auto-generated and imports standard Polkadot RPC interface types. The presence of these declarations in the SDK does not prove that every method is registered, enabled, or reachable in a deployed ARO node. In particular, it does not establish that `author.insertKey` is enabled in any ARO product configuration.

The `rpc.methods` declaration describes a capability for a connected client to request the exposed-method list. This review did not call it against any node.

### 3.3 Documented Web Console

The ARO Server Installation Guide instructs operators to open the Web Console at `[Your IP:40001]` and gives an example using an IP address and port 40001. It says the console displays the node serial number and can be used to adjust network settings.

The reviewed guide does not specify whether the console binds to loopback, a private interface, or all interfaces; whether it uses HTTP or HTTPS; whether authentication is required; or whether firewall rules restrict access. The guide's example is not sufficient to conclude that the console is publicly exposed.

### 3.4 No public RPC security profile identified

The reviewed SDK README and installation guide do not provide a product-specific RPC security profile describing:

- Which RPC transports are enabled by default
- Which network interfaces RPC listeners bind to
- Whether HTTP and WebSocket RPC are both enabled
- Whether TLS is used directly or terminated by a proxy
- Whether authentication or authorization is required
- Which RPC namespaces and methods are allowlisted or disabled
- Whether sensitive authoring/keystore methods are disabled in production
- Whether CORS or origin checks are configured, and what security boundary they are intended to provide
- Whether rate limits or request-size limits apply
- How operators can verify their effective RPC configuration safely

These are public-documentation gaps, not proof that the controls are absent.

## 4. Security-relevant observations

| ID | Observation | Evidence boundary |
|---|---|---|
| O-01 | SDK connection examples use a local WebSocket endpoint at `ws://localhost:9944`. | Example only; no deployed listener or binding behaviour established. |
| O-02 | Generated SDK interfaces describe sensitive author/keystore RPC methods, including `author.insertKey`. | Generated standard interface only; method registration and deployment availability unknown. |
| O-03 | Generated interface includes `rpc.methods`, which can retrieve the method list from a connected node. | Interface declaration only; not invoked in this review. |
| O-04 | ARO Server docs describe a Web Console at an operator-supplied IP and port 40001. | Documented access path; binding, transport, authentication, and firewall controls unknown. |
| O-05 | Reviewed public sources do not define an ARO-specific RPC exposure and access-control baseline. | Documentation gap only. |

No observation above is a confirmed vulnerability.

## 5. Questions for ARO

1. What RPC transports are enabled by default in ARO Server, Desktop, and Pod?
2. Which interfaces do RPC listeners bind to by default: loopback, private network, or all interfaces?
3. Are HTTP and WebSocket RPC listeners separate from the Web Console on port 40001?
4. Are sensitive author/keystore methods such as `author.insertKey` and `author.rotateKeys` enabled in any deployed ARO node profile?
5. If enabled, what authentication, authorization, and network restrictions protect them?
6. Are RPC namespaces or methods explicitly allowlisted, with unsafe or key-management methods disabled by default?
7. Is TLS used for remote RPC, and where is TLS terminated if a reverse proxy is involved?
8. What is the intended security model for CORS and browser-origin access?
9. How can an operator verify the effective RPC method set and listener binding without making intrusive requests?
10. Is there a published hardening guide or supported secure RPC configuration for node operators?

## 6. Recommended documentation improvements

ARO could publish a concise RPC hardening guide covering:

- Default listener addresses and ports for each node product
- Supported HTTP/WebSocket transports and TLS requirements
- Authentication and authorization expectations
- Default enabled and disabled RPC namespaces/methods
- Explicit treatment of keystore and authoring methods
- Safe operator verification steps
- Firewall and reverse-proxy recommendations
- CORS/origin policy and its limitations
- Version-specific configuration changes and security advisories

A versioned table of default RPC methods and listener bindings would help node operators distinguish local development examples from supported deployment configurations.

## 7. Limitations

This review is based only on public documentation and generated SDK material. The generated SDK includes standard Substrate/Polkadot RPC declarations; it is not a runtime configuration export and does not prove that each declaration is implemented or exposed by ARO deployments.

No live endpoint was contacted. No RPC method was called. No ports were scanned. No authentication, CORS, TLS, or access-control behaviour was tested. No ARO node or package was inspected.

A missing public description must not be represented as proof that a security control is missing.

## 8. Conclusion

Public SDK examples show local WebSocket and HTTP RPC connection patterns, while the generated interface describes standard Substrate RPC methods that include keystore operations. ARO's public Server guide also documents a Web Console accessed through an operator-supplied IP and port 40001.

The reviewed sources do not establish the actual RPC listener bindings, enabled methods, authentication model, or access-control defaults of deployed ARO products. The principal result is an **RPC exposure and access-control documentation gap**, not a confirmed vulnerability.

Further assessment of deployed behaviour would require product-specific configuration information or a test environment with written authorization and a clearly defined scope.
