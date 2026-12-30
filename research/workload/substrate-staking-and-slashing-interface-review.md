# Research 008 — Substrate Staking and Slashing Interface Review

**Status:** Generated-interface review complete; connection to ARO's custom GPoS Keeper penalty rules remains unverified  
**Scope:** Public ARO documentation and the generated `aro-chain-js-sdk` staking, offences, session and custom-pallet interfaces  
**Testing:** No live chain connection, storage query, transaction, staking operation or validator interaction was performed

## 1. Objective

Determine what public ARO chain interfaces reveal about:

- Native staking and validator participation
- Reward accounting and payout
- Slashing records and execution interfaces
- Whether the public SDK exposes a direct mapping between Keeper identities, workload validation and staking penalties

This review follows Research 006 (workload reporting) and Research 007 (EVM reward distribution).

## 2. Sources

### Official ARO documentation

- [GPoS Consensus](https://docs.aro.network/aro-network/consensus/)
- [Network Topology](https://docs.aro.network/aro-network/network/)
- [ARO Tokenomics](https://docs.aro.network/aro-tokenomics/tokenomics/)

The public GPoS documentation says Keeper Nodes stake tokens as collateral; stake capacity is linked to workload capacity; rewards are related to validated workload and stake; and a Keeper may be partially or fully slashed for improper validation or fraudulent approval of invalid/fake proofs.

The tokenomics page also says Keeper operators and delegators stake $ARO and that Keepers receive rewards for task distribution, workload validation and consensus.

These are documented protocol claims. They do not establish the exact deployed runtime implementation.

### Public SDK

- Repository: [aro-network/aro-chain-js-sdk](https://github.com/aro-network/aro-chain-js-sdk)
- Reviewed SDK commit: `c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf`
- [README and runtime-source reference](https://github.com/aro-network/aro-chain-js-sdk/blob/c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf/README.md)
- [Staking storage/query interfaces](https://github.com/aro-network/aro-chain-js-sdk/blob/c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf/types/interfaces/augment-api-query.ts)
- [Staking events](https://github.com/aro-network/aro-chain-js-sdk/blob/c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf/types/interfaces/augment-api-events.ts)
- [Staking calls](https://github.com/aro-network/aro-chain-js-sdk/blob/c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf/types/interfaces/augment-api-tx.ts)
- [Staking constants](https://github.com/aro-network/aro-chain-js-sdk/blob/c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf/types/interfaces/augment-api-consts.ts)
- [Generated lookup types](https://github.com/aro-network/aro-chain-js-sdk/blob/c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf/types/interfaces/lookup.ts)
- [Generated runtime registry](https://github.com/aro-network/aro-chain-js-sdk/blob/c32b133fe45fa7b5b3d82f87aff6ea350e67e3bf/types/interfaces/registry.ts)

The SDK README says the interfaces are generated from ARO chain metadata and points to `AroNetwork/aro-chain` as the underlying runtime repository. A direct public read of that repository's README returned 404 during this review. This is a source-availability limitation, not proof that the repository does not exist or that the runtime has no additional controls.

## 3. Staking interface exposed by the SDK

The generated API exposes a standard Substrate `staking` pallet.

### Storage and query interfaces

The reviewed query interface includes:

- `bonded`: stash-to-controller association
- `ledger`: staking ledger for a stash
- `validators`: validator preferences
- `nominators`: nomination preferences
- `activeEra` and `bondedEras`
- `erasRewardPoints` and `erasValidatorReward`
- `unappliedSlashes`: queued slash records
- `slashingSpans` and `spanSlash`
- `validatorSlashInEra` and `nominatorSlashInEra`
- `slashRewardFraction`

Generated lookup types identify these structures as `pallet_staking` types, including `StakingLedger`, `UnappliedSlash`, `SlashingSpans` and `SpanRecord`.

The SDK also exposes the `session.validators` query for the current validator set.

### Staking calls

The generated call interface includes standard staking operations such as:

- `bond` and `bondExtra`
- `validate` and `nominate`
- `unbond`, `rebond` and `withdrawUnbonded`
- `chill` and `chillOther`
- `payoutStakers` and `payoutStakersByPage`
- `cancelDeferredSlash`
- `forceUnstake`

The generated documentation for `bond` says the stash account signs the call. The `validate` call is signed by the controller. `payoutStakers` can be called by any signed account, not only the staker.

The presence of these interfaces demonstrates that the SDK describes a staking and validator-reward interface. It does not by itself identify which ARO participant category is represented by each validator or stash account.

## 4. Reward and slash events

The generated staking event interface includes:

- `Bonded(stash, amount)`
- `EraPaid(eraIndex, validatorPayout, remainder)`
- `PayoutStarted(eraIndex, validatorStash, page, next)`
- `Rewarded(stash, destination, amount)`
- `SlashReported(validator, fraction, slashEra)`
- `Slashed(staker, amount)`
- `Unbonded(stash, amount)`
- `Chilled(stash)`

The event descriptions indicate that slash reports identify a validator, a slash fraction and the relevant era, while the `Slashed` event records the amount removed from a validator or nominator.

The SDK also exposes the `offences` pallet interface, including an event for an offence report and storage for offence reports. This is consistent with a standard Substrate offence-reporting path, but the generated types do not show which ARO-specific behaviour reports GPoS fraud as an offence.

## 5. What is not established

### 5.1 Keeper-to-validator identity mapping

The official documentation describes Keeper Nodes as maintaining the public ledger and participating in consensus. The SDK exposes a current session validator set and standard staking records.

However, the reviewed SDK does not expose an explicit mapping that says a given Keeper Node ID, Keeper public key, Checker account or Manager account is the same identity as a staking stash or session validator account.

Therefore, the public interface does not yet prove that every documented Keeper operator is represented directly by the standard staking validator account.

### 5.2 GPoS fraud-to-slash trigger

The SDK exposes generic slash storage, calls and events. It does not show the rule that converts a Keeper's incorrect workload validation, approval of a fraudulent proof, missed duty or collusion finding into a slash report.

No public interface reviewed here maps:

- a GPoW proof or workload report
- a Keeper validation decision
- a fraud finding or offence identifier
- a slash fraction or severity level
- the resulting staking slash

into one verifiable execution path.

A custom runtime hook, offence handler, privileged service or external security layer could provide this bridge. The generated SDK alone cannot confirm or rule out those possibilities.

### 5.3 Dynamic stake-cap enforcement

GPoS documentation describes a dynamic stake cap based on Keeper workload capacity. The generated staking interface exposes conventional staking configuration, including minimum bonds, validator/nominator limits, and a `maxStakedRewards` setting. It does not expose an explicitly named GPoS workload-capacity or Keeper stake-cap parameter in the reviewed staking API.

The dynamic cap could be calculated or enforced elsewhere, including in custom runtime logic or an off-chain process. Its implementation and enforcement point remain unknown.

### 5.4 Slash timing, appeals and governance

The standard staking API exposes a `slashDeferDuration` constant and an administrative `cancelDeferredSlash` call. The generated interface does not establish the actual configured value, who holds the configured admin origin, whether GPoS-related slashes use this deferred path, or what appeal and evidence-review process applies.

The interface also does not reveal whether a Keeper can be suspended, removed from the validator set, or prevented from rejoining following a GPoS penalty.

## 6. Important distinction: standard staking versus GPoS

The generated SDK clearly exposes standard Substrate staking machinery. That machinery can account for bonded stake, validator participation, era rewards, offences and slashes.

ARO's GPoS documentation describes a more specific economic guarantee: Keeper stake is linked to workload-validation capacity and can be penalized for incorrect or fraudulent validation.

These two layers may be integrated, but the reviewed public interfaces do not show the integration point. It would be inaccurate to claim that the generic `staking.Slashed` event alone proves the GPoS fraud-slashing mechanism is implemented and active.

## 7. Questions for ARO maintainers

1. Are Keeper Nodes the same on-chain identities as `session.validators` and `staking.validators`, or is there a separate Keeper/operator identity layer?
2. Which runtime pallet or service converts a GPoS fraud finding into an offence report or staking slash?
3. Which offence kinds, evidence requirements and slash fractions apply to incorrect validation, collusion, downtime or failure to perform duties?
4. Does the GPoS dynamic stake cap run in the runtime, in a Keeper manager/scheduler, or in an off-chain service? Which source file or public parameter defines it?
5. Are slashes immediate or deferred? What is the configured slash defer duration and who can cancel a pending slash?
6. What appeal, dispute or evidence-review process exists before a slash becomes final?
7. How are rewards computed from validated workload, stake and service quality, and where can operators verify the calculation?
8. Can ARO publish the relevant runtime source or provide a security-focused explanation of the Keeper staking and offence-handling path?

## 8. Limitations and safety

- Static review of public documentation and generated SDK interfaces only.
- No live chain endpoint was queried and no storage state was read.
- No transaction was submitted, and no stake, validator or slash operation was attempted.
- No live validator identity or deployment configuration was inspected.
- Runtime source implementation was not available through the public repository path reviewed.
- Generated SDK definitions expose interfaces and types, not the runtime dispatch logic, origin checks, hook implementations or deployed configuration.
- No vulnerability has been confirmed.

## 9. Conclusion

The public ARO chain SDK exposes standard Substrate staking, validator, reward and slashing interfaces, including queued slashes and slash events. This is meaningful evidence that staking and slashing interfaces exist in the chain metadata represented by the SDK.

The key security question remains unresolved: how ARO's documented GPoS rules — particularly workload-capacity-based stake limits and penalties for fraudulent Keeper validation — connect to the standard staking/offence system.

The next useful evidence is the runtime implementation or a maintainer explanation mapping Keeper identity, GPoS offence evidence, slash calculation, deferred execution and appeal handling.

**Assessment:** Staking and generic slashing interfaces are exposed in the generated SDK. The GPoS-specific fraud-to-slash implementation is not verified. No vulnerability confirmed.
