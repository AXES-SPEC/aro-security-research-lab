# Research 003 — Edge-to-Keeper WebSocket Security Review

**Date:** 30 December 2026  
**Status:** Public-documentation and public-repository review  
**Scope:** ARO-published documentation and publicly indexed ARO GitHub source  
**Testing performed:** None  
**Confirmed vulnerabilities:** None

## 1. Objective

Examine the documented Edge Node to Keeper Node WebSocket relationship and determine whether publicly available source code identifies the implementation, authentication flow, or transport-security controls.

## 2. Documentation evidence

The official [ARO Network Topology](https://docs.aro.network/aro-network/network/) documentation states that:

- Edge Nodes maintain long-lasting WebSocket connections with multiple Keeper Nodes in their region.
- Connections are periodically rotated based on an on-chain random function.
- Edge Nodes are assigned a set of Keeper Nodes that is refreshed each epoch.
- Keeper Nodes collect monitoring information and work reports from Edge Nodes.

The [ARO PeerEdge](https://docs.aro.network/aro-network/peer-edge/) and [ARO Architecture](https://docs.aro.network/aro-network/architecture/) pages describe PeerDTS as the peer-to-peer transmission protocol used for Edge Node communication.

These are documented design statements. They do not identify the exact deployed WebSocket service or prove how authentication and transport security are implemented.

## 3. Public repository review

A search of the public `aro-network` GitHub organization for terms including `websocket`, `Keeper`, `EdgeNode`, and `PeerDTS` returned documentation matches and generated chain SDK type definitions, but did not identify an implementation of the documented Edge-to-Keeper WebSocket client/server flow.

The public repository [aro-ext-signal-server](https://github.com/aro-network/aro-ext-signal-server) was reviewed separately in Research 002. It is described by the organization as a PeerJS signal server. The available evidence does not establish that it implements the documented Edge-to-Keeper monitoring connections or PeerDTS.

**Limitation:** A search result not exposing implementation code is not proof that the implementation is absent. It may be in private repositories, unpublished components, binaries, or repositories not indexed by the search.

## 4. Security properties that remain unverified

The reviewed public material does not answer:

1. What service accepts the Edge-to-Keeper WebSocket connections?
2. Is the connection always protected by TLS from the Edge Node to the service, including any trusted proxy termination?
3. How does an Edge Node authenticate a Keeper Node and verify that it is connecting to an assigned Keeper?
4. How does a Keeper authenticate an Edge Node and validate its authorization for that epoch?
5. How are credentials issued, scoped, rotated, expired, and revoked?
6. Are messages authenticated and protected against replay, tampering, and cross-session confusion?
7. What happens when a Keeper is replaced, becomes unavailable, or is removed from an assignment?

These are open research questions, not claims that controls are missing.

## 5. Responsible next steps

- Wait for the ARO technical team's clarification about the signal server and the appropriate disclosure channel.
- Request the relevant public specification or source repository for the Edge-to-Keeper connection flow, if available.
- Continue static review only when the relevant source becomes available.
- Do not connect to, scan, fuzz, or otherwise test ARO-operated endpoints without explicit written authorization.
- Keep potentially sensitive observations private until the team provides disclosure guidance.

## 6. Conclusion

ARO's documentation describes long-lived, periodically rotated WebSocket connections between Edge Nodes and multiple Keeper Nodes. The public source review performed for this report has not identified the implementation of that specific connection path.

No vulnerability has been demonstrated. The next useful evidence is an official explanation or source reference from ARO's technical team.
