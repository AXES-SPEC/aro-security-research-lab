# Research 002 — Public Signal Server Code Review

**Status:** Preliminary source review  
**Review date:** 2026-12-30  
**Scope:** Public source code in `aro-network/aro-ext-signal-server` default branch (`master`)  
**Testing performed:** Static reading only; no live endpoint contacted  
**Security findings:** No confirmed vulnerability established

## 1. Objective

Review the public signal-server repository for identity and connection-authentication design clues, then identify questions that require deployment configuration or maintainer clarification.

## 2. Repository context

ARO's official GitHub organization links to this public repository:

- Repository: https://github.com/aro-network/aro-ext-signal-server
- Default branch reviewed: `master`
- Relevant source files:
  - `src/config/index.ts`
  - `src/index.ts`
  - `src/services/webSocketServer/index.ts`
  - `src/messageHandler/index.ts`
  - `src/messageHandler/handlers/transmission/index.ts`
  - `src/api/v1/public/index.ts`
  - `src/db/redis.ts`

The repository's README and package metadata still describe the PeerJS PeerServer project and retain upstream PeerJS references. The repository contains additional ARO-specific logic, but the documentation does not clearly explain the relationship between the upstream project and ARO's modifications. We should therefore avoid assuming this repository represents the complete ARO PeerDTS implementation.

## 3. Observed implementation details

### 3.1 WebSocket connection parameters

In `src/services/webSocketServer/index.ts`, a new WebSocket connection is expected to supply query parameters named `id`, `token`, and `key`. Missing values are rejected, and the supplied key is compared with the server's configured key.

### 3.2 Token contents and server-side checks

The same file decodes the token from Base64 and parses JSON fields named `userId`, `nodeId`, and `uuid`. It then queries Redis-backed cache methods to:
- resolve the user UUID,
- validate the client/node/IP association,
- retrieve a tap node list,
- check whether the node is permitted in that list or is the initiating node.

This is evidence of application-level authorization checks in the reviewed code path. Base64 is an encoding, not encryption; the security properties depend on token generation, transport protection, secrecy, expiry, and the server-side validation behind the cache methods.

### 3.3 WebSocket message routing

After a connection is accepted, the server assigns the authenticated client's ID as the message source before emitting the message. The transmission handler looks up the destination client in the local realm and forwards the message to that client's socket.

### 3.4 HTTP discovery endpoint

The public API exposes an `/id` endpoint that generates a client ID. The `/peers` endpoint returns connected peer IDs only when the `allow_discovery` configuration is enabled; otherwise it returns HTTP 401.

### 3.5 Configuration points requiring clarification

The reviewed configuration file sets:
- `CONCURRENT_TEST` default to the string `true`;
- the default signal-server key to `peerjs`;
- a default concurrent connection limit of 5,000.

The `isPublicIP` function in `src/services/webSocketServer/index.ts` accepts an address if it passes the public IPv4/IPv6 checks **or** if `CONFIGS.common.concurrent_test === 'true'`. Since the configuration default is `true`, the public-IP restriction is bypassed when the environment variable is not explicitly set to a non-true value.

This is a configuration-dependent code observation, not a confirmed production vulnerability. We do not know the deployed value of `CONCURRENT_TEST`, the actual deployment environment, or whether this path is reachable in production.

The Express wrapper also installs CORS middleware with `origin: true` and `credentials: true` in `src/index.ts`, rather than using the configured `corsOptions` at that point. The security impact depends on deployment, browser usage, and whether other layers enforce origin policy. This needs maintainer clarification and must not be reported as a vulnerability without further evidence.

## 4. Questions that remain unanswered

1. Is this repository currently deployed as part of ARO's production or testnet node connectivity?
2. What value is set for `CONCURRENT_TEST` in each deployed environment?
3. How are the Base64 token payloads generated, signed or otherwise protected against tampering?
4. What are the token expiry, rotation, and revocation rules?
5. Is the WebSocket transport always terminated with TLS at the service or trusted reverse proxy?
6. Is the `peerjs` key overridden in deployment, and what security role does it play in addition to the token checks?
7. Is the CORS policy intentionally permissive, and where is the effective origin policy enforced?
8. Is this signal server used by PeerDTS itself, or only by a separate extension/client connectivity feature?

## 5. Limitations

- This review covers only the public repository and default branch as retrieved on the review date.
- No production configuration, Redis contents, secrets, runtime logs, deployment manifests, or private repositories were available.
- No live ARO infrastructure was scanned or tested.
- The reviewed repository may be a supporting signaling service rather than the proprietary PeerDTS data-transfer protocol.
- Static code observations do not prove deployed behavior.

## 6. Preliminary conclusion

The public signal-server code contains an identity and authorization flow involving a Base64-encoded token payload and Redis-backed checks for user, node, IP, and tap-session membership. It also contains configuration-dependent behavior around public-IP validation and CORS that deserves clarification.

**No confirmed security vulnerability has been established.** The next responsible step is to map the repository's deployment role and obtain clarification about production configuration and token lifecycle before any further security testing.


## Additional report

- [Research 004 — On-Chain Node Identity and Registration Review](./on-chain-node-identity-review.md)

- [Research 005 — Privileged Control-Plane and Manager Authentication Interface Review](./privileged-control-plane-review.md)
