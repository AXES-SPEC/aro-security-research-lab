# Research 007 — EVM Reward Distribution and Slashing Interface Review

**Status:** Public-source review complete; implementation linkage to ARO node workload and Keeper consensus remains unverified  
**Scope:** Static review of the public `aro-network/aro-evm-contract` repository and comparison with current official ARO tokenomics documentation  
**Testing:** No live contract calls, chain queries, transactions, deployments, or wallet interactions were performed

## 1. Objective

Trace the publicly visible EVM reward-distribution path and determine whether it exposes a verifiable connection to:

- Edge Node workload scores and work reports
- Keeper Node validation and consensus
- Reputation-point changes and cheat-status decisions
- Keeper staking, rewards, or slashing

This review follows Research 006, which examined the workload-reporting and reputation interfaces exposed by the generated ARO chain SDK.

## 2. Sources reviewed

Public repository: [aro-network/aro-evm-contract](https://github.com/aro-network/aro-evm-contract)

Files reviewed:

- [RewardsDistributor.sol](https://github.com/aro-network/aro-evm-contract/blob/main/contracts/rewards/RewardsDistributor.sol)
- [IRewardsDistributor.sol](https://github.com/aro-network/aro-evm-contract/blob/main/contracts/interfaces/IRewardsDistributor.sol)
- [ProtocolSettings.sol](https://github.com/aro-network/aro-evm-contract/blob/main/contracts/settings/ProtocolSettings.sol)
- [ProtocolOwner.sol](https://github.com/aro-network/aro-evm-contract/blob/main/contracts/settings/ProtocolOwner.sol)
- [EnReachToken.sol](https://github.com/aro-network/aro-evm-contract/blob/main/contracts/tokens/EnReachToken.sol)
- [EnReachProtocol.sol](https://github.com/aro-network/aro-evm-contract/blob/main/contracts/EnReachProtocol.sol)
- [Deployment script](https://github.com/aro-network/aro-evm-contract/blob/main/scripts/1-deploy.ts)
- [Reward distributor tests](https://github.com/aro-network/aro-evm-contract/blob/main/test/2-rewards-distributor.ts)
- [Balance-map parser](https://github.com/aro-network/aro-evm-contract/blob/main/src/parse-balance-map.ts)
- [Holesky deployment configuration](https://github.com/aro-network/aro-evm-contract/blob/main/json/holesky.json)

Official context:

- [ARO tokenomics](https://docs.aro.network/aro-tokenomics/tokenomics/)
- [EnReach is now ARO Network](https://medium.com/aronetwork/enreach-is-now-aro-network-a-new-era-of-edge-intelligence-begins-6adb5138c45d)

The June 2025 rebrand announcement confirms that EnReach Network became ARO Network. This makes the older EnReach naming in the repository historically relevant, but does not by itself establish that every contract in the repository is currently deployed or used by the live ARO network.

## 3. Contract architecture observed

### 3.1 RewardsDistributor

The contract stores a sequence of reward distribution roots. Each root contains:

- Merkle root
- Reward-calculation end epoch
- Reward-calculation end timestamp
- Activation timestamp
- Disabled status

An owner or approved rewarder can submit a root through `submitRewardsDistributionRoot`. The submitted calculation-end timestamp must be earlier than the current block timestamp. The activation time is calculated using the `RewardsActivationDelay` setting.

The default setting in `ProtocolSettings` is one day. The protocol owner can update parameter values, so the default is not proof of the value in any deployed environment.

### 3.2 Reward claims

A claimant supplies the root index, root, account index, account address, cumulative amount and Merkle proof.

The contract reconstructs a leaf from the account index, address and amount, then verifies it against the stored Merkle root. It tracks cumulative claimed rewards per account and transfers only the difference between the newly proven cumulative amount and the amount already claimed.

This is a distribution-and-claim mechanism. The contract verifies inclusion in a submitted Merkle tree; it does not calculate an individual's workload score or independently determine their reward entitlement.

### 3.3 Rewarder and owner permissions

The owner can add or remove rewarders. Owners and rewarders can submit distribution roots and enable or disable a pending root before its activation. The owner alone can withdraw tokens from the distributor and update protocol settings through the owner-restricted settings contract.

The reviewed code does not reveal the off-chain process by which reward data is calculated, reviewed, approved or converted into a Merkle tree. The security of the entitlement list therefore depends on controls outside the claim-verification function as well as on the on-chain root-submission permissions.

### 3.4 Token contract

`EnReachToken` defines a total supply of one billion tokens and mints that supply to the treasury address read from `ProtocolSettings` during construction. The deployment script names the token “EnReach Token” with symbol `REACH`.

The source does not establish that this older token is the current native `$ARO` asset, nor that the reviewed deployment configuration corresponds to a current production deployment.

## 4. Connection to ARO workload and Keeper security

No direct connection was identified in the reviewed EVM contract source to:

- Edge Node IDs or registered node public keys
- Keeper Node identities or Keeper assignments
- Workload-report submissions
- Reputation-point changes
- Cheat-status values such as Suspicious or Blacklist
- GPoW proof objects, TEE attestations or ZK/zkVM verification
- Keeper staking positions, validator duties or slashing events

The contract's reward leaf is based on an account index, account address and cumulative token amount. It does not include a node ID, workload epoch evidence, manager identity or validation transcript.

This does **not** prove that no integration exists elsewhere. An off-chain reward calculation service could consume chain workload data, calculate allocations and submit a Merkle root through an authorized rewarder account. That pipeline is not present in the reviewed contract files and could not be independently verified from this repository.

## 5. Slashing and penalties

The reviewed EVM repository search and inspected files did not expose a slashing or penalty mechanism. No staking balance, validator collateral, slash amount, offence record, or slashing event was found in the inspected contract path.

However, current official ARO tokenomics documentation states that Keeper Node operators and delegators stake $ARO as collateral, receive rewards for network duties, and are subject to a slashing mechanism. The documentation statement is a protocol-level description; the implementation of staking and slashing was not located in this EVM repository review.

Research 006 separately found workload-pallet SDK interfaces for reputation and cheat-status requests and processed results. Those generated interfaces do not expose the runtime implementation that would show whether a processed status or reputation change triggers a slash, reward reduction, suspension or another consequence.

## 6. Security-relevant observations

These are design and assurance observations, not confirmed vulnerabilities.

1. **Reward-root authority is a critical trust boundary.** The contract accepts roots from the owner or configured rewarders. A compromised or improperly authorized rewarder could submit an incorrect distribution root. The claim proof would still verify correctly against that root.
2. **The claim contract verifies inclusion, not correctness of the allocation.** Correctness depends on the integrity of the upstream reward calculation, review and root-submission process.
3. **Root activation delay provides a limited review window.** The contract allows a pending root to be disabled or re-enabled before activation. Once activated, these functions reject changes. The practical value of this window depends on monitoring and response procedures.
4. **Owner privileges are significant.** The owner can manage rewarders, change settings through the settings contract and withdraw tokens. The reviewed source does not establish whether deployed ownership is held by a multisig, timelock or another governance control.
5. **No workload-to-reward evidence is committed by the contract.** The Merkle leaf proves that an account and amount were included in a root; it does not prove why the account earned that amount.

None of these observations demonstrates that an unauthorized root was submitted, that a deployed owner or rewarder key was compromised, or that a user received an incorrect allocation.

## 7. Questions for ARO maintainers

1. Is `aro-evm-contract` still part of the current ARO token/reward architecture, or is it a legacy EnReach-era distribution component?
2. Which current contract or runtime module handles Keeper staking, validator rewards and slashing?
3. What is the documented pipeline from Edge Node workload reports and Keeper validation to final reward allocation?
4. Who calculates and reviews the reward Merkle tree before a root is submitted?
5. Are rewarder accounts controlled by a multisig, timelock, automated service, or another approval process?
6. Can operators independently verify the inputs and calculation behind a reward distribution root?
7. How do processed reputation changes and Suspicious/Blacklist statuses affect rewards, node eligibility or Keeper collateral?
8. Where can researchers review the relevant runtime source or an official security-focused description of these mechanisms?

## 8. Limitations

- Static review of public repository source only.
- No live chain or deployed contract was queried.
- No wallet was connected and no transaction was submitted.
- No deployed owner, rewarder, treasury or contract state was verified.
- No off-chain reward calculation service, private repository, production configuration or internal operational process was available.
- The repository's historical EnReach naming and rebrand context do not prove current deployment or integration.
- Absence of a mechanism in this repository does not prove it is absent from ARO's chain runtime or other services.

## 9. Conclusion

The public EVM contract source exposes a Merkle-based token distribution mechanism with owner/rewarder-controlled root submission and user-side proof verification. It does not itself calculate node workload rewards, validate Keeper work, process reputation, or implement slashing.

ARO's current tokenomics documentation describes Keeper staking, rewards and slashing, but the implementation path for those mechanisms was not established in this review. The most important unresolved boundary is the off-chain or runtime process that connects verified workload/consensus outcomes to reward allocations and any penalties.

**Assessment:** No vulnerability confirmed. The reward calculation, approval and Keeper slashing paths require further source access or maintainer clarification.
