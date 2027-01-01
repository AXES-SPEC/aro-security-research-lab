# Research 019 — ARO RPC Configuration and Default Security Settings Review

**Project:** ARO Security Research Lab  
**Review type:** Public repository and configuration-source availability review  
**Status:** Completed — product defaults not verifiable from reviewed public sources  
**Date:** 1 January 2027

## 1. Objective

Determine whether publicly available ARO source repositories or operator documentation expose product-specific RPC configuration defaults, including listener addresses, ports, transports, enabled namespaces, authentication, and restrictions on sensitive methods.

This review follows Research 018. It does not repeat the generated RPC method inventory; it focuses on whether public configuration evidence exists to establish actual defaults.

## 2. Scope and methodology

Reviewed public repository listings and relevant files in the ARO GitHub organization, including:

- `aro-network/aro-chain-js-sdk`
- `aro-network/aro-docs`
- `aro-network/aro-ext-signal-server` (previously reviewed in Research 002; not assumed to be the chain node runtime)
- Public repository listings returned for the ARO organization

Reviewed SDK documentation and generated RPC interfaces at revision `c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf`, and ARO documentation at revision `a91aa3f398744baeb4c918a512a637e45468bdda`.

Searches covered common configuration terms such as `rpc-port`, `ws-port`, `rpc-cors`, `rpc-methods`, `rpc-external`, and related RPC listener/configuration terminology.

No endpoint was contacted. No ports were scanned. No node process, package, container, or deployment was inspected or executed. No configuration was changed.

## 3. Public evidence

### 3.1 SDK examples describe local development connections

The SDK README demonstrates a Polkadot.js WebSocket provider using `ws://localhost:9944` and a metadata retrieval example using `http://localhost:9944`.

These examples show how a developer may connect to a local node. They do not define ARO Server, Desktop, or Pod product defaults, and they do not establish a remote listener or production exposure.

### 3.2 Generated interfaces do not contain deployment defaults

The generated SDK RPC interface defines method types, including standard `author`, `system`, `state`, `chain`, and `rpc` namespaces. It does not provide a product deployment profile showing which methods are registered or enabled, or the network interface and port on which a node listens.

The SDK README says its types are generated from ARO chain metadata. The reviewed generated RPC file is not a node launch configuration, service unit, container manifest, or production configuration export.

### 3.3 Public operator documentation describes a Web Console

The ARO Server Installation Guide documents access to the Web Console using an operator-supplied IP and port 40001. It describes retrieving the serial number and adjusting network settings.

The reviewed guide does not state the console's default bind address, protocol, authentication mechanism, or firewall policy. It also does not establish whether the console listener is the same service as chain RPC. The Web Console port must not be treated as proof of an RPC listener port.

### 3.4 No product-specific node configuration source was identified in the reviewed material

The reviewed public material did not provide a verified ARO node launch command, service definition, container manifest, or product configuration file from which RPC defaults could be established.

The public SDK and documentation repositories are not sufficient substitutes for the node runtime and deployment configuration. ARO may maintain relevant implementation or deployment materials elsewhere, including private repositories, packaged software, or infrastructure configuration not represented in the reviewed public sources.

This is a bounded public-source visibility result, not proof that the configuration does not exist.

## 4. Configuration questions that remain unresolved

| Area | What is not established |
|---|---|
| Listener binding | Whether RPC binds to loopback, a private interface, or all interfaces |
| Transport | Whether HTTP, WebSocket, or both are enabled by default |
| Ports | Product-specific RPC ports for Server, Desktop, and Pod |
| Method policy | Which namespaces and methods are enabled or disabled |
| Sensitive methods | Whether keystore and authoring methods are disabled or access-controlled |
| Authentication | Whether RPC requests require authentication or another authorization layer |
| TLS | Whether remote RPC uses TLS directly or through a reverse proxy |
| CORS | Default origin policy and whether it is relied on as a security boundary |
| Network policy | Firewall, private-network, or allowlist defaults |
| Product differences | Whether defaults vary across Server, Desktop, Pod, and node software versions |

## 5. Recommended questions for ARO

1. Is there a public or operator-accessible repository containing the ARO node launch configuration or service definitions?
2. Can ARO publish default RPC listener addresses, transports, and ports for each supported node product?
3. Which RPC namespaces are enabled in the standard production profile?
4. Are key-management and authoring RPC methods disabled by default?
5. What authentication, TLS, and network restrictions apply when remote RPC access is supported?
6. Is the Web Console on port 40001 a separate service from chain RPC?
7. Is there a supported way for operators to inspect their own effective configuration locally?
8. Are configuration defaults versioned and documented in release notes?

## 6. Recommended documentation improvements

A product-specific configuration reference should publish:

- Default listener address and port for each service
- HTTP and WebSocket transport settings
- RPC namespace/method allowlist
- Sensitive method restrictions
- Authentication and TLS requirements
- Firewall and reverse-proxy guidance
- Whether the Web Console is separate from chain RPC
- Safe local verification steps
- Changes to defaults across product versions

Where configuration details are intentionally withheld, ARO could still publish a security baseline and operator-facing verification guide.

## 7. Limitations and safety

This review is limited to publicly accessible repositories and documentation found through the reviewed GitHub organization material. It does not establish that all ARO source repositories or deployment files are public or indexed.

No live infrastructure was contacted. No RPC method was invoked. No port scan, configuration probe, credential test, package inspection, or runtime analysis was performed.

The absence of a public configuration file in the reviewed material is not evidence that deployed nodes have insecure defaults.

## 8. Conclusion

The public SDK provides local development connection examples and generated RPC method types, while the ARO Server guide documents a Web Console at an operator-supplied IP and port 40001. The reviewed sources do not provide a verified product-specific node configuration from which RPC listener bindings, enabled methods, or access-control defaults can be determined.

Research 019 therefore establishes a **public configuration visibility gap**, not a confirmed RPC exposure or vulnerability.

The next useful evidence would be an official product hardening guide, a redacted default configuration, or a maintainer-provided test environment and written scope for safe configuration validation.
