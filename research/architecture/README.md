# Research 001 — ARO Network Architecture and Security Review

**Status:** Initial desk review  
**Research type:** Public-documentation review  
**Scope:** Public ARO Network documentation only  
**Testing performed:** None  
**Security findings:** None established

## 1. Objective

Build an evidence-based map of ARO's documented architecture and identify security questions that can be investigated through public source review or explicitly authorized testing.

## 2. Sources reviewed

- [ARO Network Architecture](https://docs.aro.network/aro-network/architecture/)
- [ARO Network Topology](https://docs.aro.network/aro-network/network/)
- [ARO Work Proof](https://docs.aro.network/aro-network/work-proof/)
- [ARO Consensus](https://docs.aro.network/aro-network/consensus/)
- [ARO PeerEdge](https://docs.aro.network/aro-network/peer-edge/)
- [ARO Developer Guide Overview](https://docs.aro.network/developer-guide/overview/)

These are ARO-published documentation pages. They describe intended design; they do not independently prove that every described control is implemented or operating as intended.

## 3. Documented architecture

### Resource and edge layer

ARO describes Edge Nodes as distributed devices that contribute network, compute, and storage resources. Nodes are organized into geographic regions and connect to one another using the PeerDTS protocol.

### Keeper layer

ARO describes Keeper Nodes as validators and monitors. The documentation distinguishes Monitoring Nodes and Checker Nodes. Their stated responsibilities include ledger maintenance, contract execution checks, monitoring Edge Nodes, collecting work reports, and issuing challenges.

### Workload verification

ARO describes GPoW as the mechanism for producing workload proofs. The topology documentation says work reports are cross-validated using signals such as heartbeats, network traffic tracks, and random challenges.

### Consensus and settlement

ARO describes GPoS as the consensus and staking mechanism through which Keeper Nodes validate workload proofs and support network-wide consensus.

### PeerEdge middleware

ARO documents PeerHVM, PeerDTS, and PeerRouting as middleware components for resource abstraction, peer-to-peer data transmission, and resource matching/routing.

## 4. Security review questions

These are research questions, not vulnerability claims.

1. **Node identity and trust:** How are Edge Nodes and Keeper Nodes authenticated, and how are identities provisioned, rotated, and revoked?
2. **Peer connections:** What authentication, encryption, replay protection, and connection authorization are used for node-to-node and node-to-Keeper communication?
3. **Work reports:** How are reports authenticated, timestamped, deduplicated, and protected against replay or manipulation?
4. **Random challenges:** How are challenges generated, assigned, verified, and protected against prediction or collusion?
5. **Keeper security:** What prevents a compromised or colluding Keeper group from accepting invalid workload proofs?
6. **Updates and integrity:** How are node software releases authenticated, delivered, and rolled back safely?
7. **RPC and APIs:** Which interfaces are public, what authentication and rate controls apply, and what information do they expose?

## 5. Evidence gaps

The documentation reviewed at this stage does not provide enough implementation detail to answer the questions above conclusively. We need to locate public source code, protocol specifications, or official technical explanations before asserting how individual controls work.

The developer guide currently describes the application platform, SDKs, and APIs as not yet available to third-party developers. Therefore, this review will not assume that undocumented public APIs exist or probe them.

## 6. Safe next steps

1. Identify ARO-published source repositories and protocol specifications.
2. Map each security question to an exact source file, specification section, or official explanation.
3. Record unanswered questions separately from confirmed weaknesses.
4. Request written authorization before any testing against ARO-operated infrastructure.
5. Publish a finding only when evidence supports it and disclosure is safe.

## 7. Current conclusion

ARO's public documentation identifies several security-critical trust boundaries: Edge Node to Keeper communication, peer-to-peer data transfer, workload-proof generation and validation, and Keeper consensus. These are appropriate areas for further study.

**No vulnerability has been demonstrated by this desk review.**
