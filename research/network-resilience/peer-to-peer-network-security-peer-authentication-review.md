# Research 020 — ARO Peer-to-Peer Network Security and Peer Authentication Review

**Date:** 1 January 2027  
**Status:** Public-documentation and public-source review  
**Scope:** ARO-published PeerEdge, architecture and network-topology documentation; prior public signal-server review  
**Testing performed:** None  
**Confirmed vulnerabilities:** None

## 1. Objective

Review what ARO publicly documents about Edge Node peer-to-peer communication and identify which security properties of peer discovery, identity, authentication, session establishment and data integrity can be verified from public materials.

This report extends Research 002 (public signal-server source review) and Research 003 (Edge-to-Keeper WebSocket review). It does not repeat their detailed code observations.

## 2. Sources reviewed

The following official documentation was reviewed:

- [PeerEdge](https://docs.aro.network/aro-network/peer-edge/)
- [Architecture](https://docs.aro.network/aro-network/architecture/)
- [Network Topology](https://docs.aro.network/aro-network/network/)

The corresponding public documentation source was reviewed in the `aro-network/aro-docs` repository at revision `a91aa3f398744baeb4c918a512a637e45468bdda`:

- `docs/aro-network/peer-edge.md`
- `docs/aro-network/architecture.md`
- `docs/aro-network/network.md`

The earlier Research 002 review of `aro-network/aro-ext-signal-server` was considered as related evidence, but its relationship to PeerDTS remains unconfirmed.

## 3. Documented network architecture

### 3.1 Edge Node peer connectivity

ARO's Network Topology documentation states that Edge Nodes connect with each other using PeerDTS. The PeerEdge documentation describes PeerDTS as ARO's proprietary P2P transmission protocol, designed for edge environments and large-scale data transfer.

The PeerEdge page describes several data-transfer characteristics:

- multi-channel transmission;
- custom erasure encoding;
- content chunking and recovery markers;
- adaptive transmission mechanisms.

These descriptions explain intended transmission capabilities. They do not specify the security protocol used to establish peer trust or authenticate individual data-transfer sessions.

### 3.2 PeerEdge component boundaries

ARO documents PeerEdge as comprising:

1. **PeerHVM** — abstracts heterogeneous hardware and system resources into standardized service interfaces.
2. **PeerDTS** — provides P2P content transmission.
3. **PeerRouting** — matches resources to user demand and manages transmission-channel scheduling.

The reviewed documentation does not provide a detailed trust boundary or message-flow diagram showing which component performs peer identity verification, credential exchange, session authorization or cryptographic integrity checks.

### 3.3 Distinction from Edge-to-Keeper monitoring

The Network Topology documentation describes Edge Nodes connecting to multiple Keeper Nodes through long-lasting WebSocket connections, with periodic rotation based on an on-chain random function. This is a separate documented relationship from Edge Node-to-Edge Node PeerDTS data transmission.

The documentation does not establish that PeerDTS uses the same WebSocket service or authentication mechanism described in the separate Edge-to-Keeper monitoring path. These paths should not be conflated.

## 4. Peer identity and authentication evidence

The reviewed PeerEdge, Architecture and Network Topology pages do not specify:

- the canonical peer identity used during a PeerDTS handshake;
- how a connecting peer proves possession of its registered node key;
- whether peers mutually authenticate before exchanging content;
- how peer identity is bound to an on-chain node record or authorized network membership;
- how credentials or session keys are issued, rotated, expired and revoked;
- how a peer verifies that a discovered address belongs to the expected node.

Research 004 previously identified node public-key fields and node-binding calls in generated chain SDK interfaces. Those interface definitions do not by themselves demonstrate that PeerDTS uses the registered public key during connection establishment.

Research 002 identified query parameters and Redis-backed authorization checks in the public signal-server code. However, available evidence does not establish that this signal server implements PeerDTS or the complete Edge Node peer-authentication flow.

**Assessment:** The public evidence reviewed does not establish the PeerDTS peer-authentication mechanism. This is an implementation visibility gap, not evidence that authentication is absent.

## 5. Data integrity, confidentiality and replay resistance

PeerDTS documentation discusses multi-channel transfer, chunking, erasure encoding and recovery. These mechanisms may improve performance and resilience, but the reviewed descriptions do not establish cryptographic security properties.

The reviewed public material does not specify:

1. whether data chunks are cryptographically authenticated;
2. whether integrity checks are end-to-end between the originating and receiving peer;
3. whether sessions use authenticated encryption;
4. how nonces, sequence numbers or equivalent freshness values prevent replay;
5. how chunk identifiers and transfer metadata are bound to a session and content object;
6. how a receiver handles duplicate, reordered, substituted or stale chunks;
7. whether peers can verify content provenance independently of the transmitting peer.

Erasure encoding and error recovery should not be treated as substitutes for cryptographic integrity or peer authentication.

No attempt was made to construct malformed traffic, replay messages, intercept sessions or test live PeerDTS behavior.

## 6. Discovery, routing and authorization boundaries

ARO's documentation describes geographically segmented nodes and PeerRouting's role in resource matching and transmission-channel scheduling. It does not provide a complete public specification for:

- peer discovery and the trustworthiness of discovery responses;
- authorization checks before a discovered peer can exchange data;
- binding between routing decisions and verified node identities;
- protection against stale or substituted peer records;
- handling of revoked, offline or misbehaving peers;
- limits and abuse controls for peer connection attempts.

The public signal-server repository reviewed in Research 002 exposes an optional peer-discovery endpoint, but its deployment relationship to PeerDTS remains unknown. It would be incorrect to treat that endpoint as the confirmed PeerDTS discovery mechanism.

## 7. Questions for ARO's technical team

The following questions would materially improve independent review:

1. Is PeerDTS implemented in a public repository or documented protocol specification?
2. What identity does a PeerDTS peer present during handshake?
3. Does the handshake verify possession of the node public key registered on-chain?
4. Is peer authentication mutual, and how is authorization for network membership checked?
5. Which cryptographic protocol protects session confidentiality and message integrity?
6. How are replay, stale-session and cross-session message substitution prevented?
7. Are chunk hashes or authenticated content manifests used, and are they bound to the session and content identity?
8. What component performs peer discovery, and how are discovery results authenticated?
9. Is `aro-ext-signal-server` part of PeerDTS, a separate signaling feature, or unrelated to the production P2P data path?
10. What is the approved process for privately reporting any reproducible security issue?

## 8. Limitations and safe methodology

- Reviewed only public documentation and the identified public documentation source revision.
- Considered prior public signal-server observations only as contextual evidence.
- Did not access ARO production or testnet endpoints.
- Did not scan, probe, fuzz, intercept, replay or generate traffic against ARO infrastructure.
- Did not download or reverse-engineer ARO node packages or binaries.
- Did not inspect private repositories, deployment configuration, credentials or runtime logs.
- Did not perform chain queries, transactions or wallet interactions.
- Did not infer deployed behavior from documentation statements or generated SDK interfaces.

Any future dynamic assessment requires explicit written authorization, a defined target scope, permitted methods and a disclosure contact.

## 9. Conclusion

ARO publicly documents PeerDTS as its Edge Node-to-Edge Node P2P transmission protocol and describes performance-oriented mechanisms such as multi-channel transfer and erasure encoding. The reviewed materials do not disclose enough detail to verify peer authentication, cryptographic session protection, replay resistance, content integrity or discovery authorization.

No vulnerability has been confirmed. The most useful next evidence would be an official PeerDTS protocol specification or relevant public implementation source, together with clarification of whether the public signal-server repository participates in the PeerDTS data path.

Until that evidence is available, this report records specific verification questions rather than alleging missing security controls.
