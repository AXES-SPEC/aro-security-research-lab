# Research 012 — Static Review of ARO EVM Contracts

**Review date:** 2026-12-31  
**Repository reviewed:** [aro-network/aro-evm-contract](https://github.com/aro-network/aro-evm-contract)  
**Branch:** `main`  
**Reviewed source revision:** `d3d6112eb10f60a8355d7e869f5106c5ba929dc6`  
**Review type:** Public-source static review only

## 1. Scope and limitations

This review examined publicly accessible Solidity source, supporting TypeScript scripts, and tests in the repository above. The main areas inspected were:

- `contracts/rewards/MerkleDistributor.sol`
- `contracts/rewards/RewardsDistributor.sol`
- `contracts/settings/ProtocolSettings.sol`
- `contracts/settings/ProtocolOwner.sol`
- `contracts/tokens/EnReachToken.sol`
- `contracts/libs/TokensTransfer.sol`
- Relevant interfaces, deployment scripts, and reward-distributor tests

No contracts were deployed, no transactions were sent, and no live chain, production endpoint, private repository, or deployed contract configuration was tested. The repository's relationship to currently deployed ARO infrastructure has not been independently established. These observations therefore describe the reviewed source revision only.

## 2. Executive summary

One clear functional correctness issue was identified in the owner-only withdrawal function of `MerkleDistributor.sol`: the function accepts and emits a `recipient` address but transfers tokens to the caller instead. A second low-severity event-consistency issue was observed in `RewardsDistributor.sol`: an over-balance withdrawal request can emit a successful-looking withdrawal event without transferring tokens.

Neither observation provides evidence of an unauthorised fund withdrawal or a vulnerability in a deployed ARO contract. Both require maintainer confirmation and, if appropriate, a local test or code correction.

## 3. Finding F-01 — MerkleDistributor withdrawal ignores the recipient parameter

**Classification:** Functional correctness / withdrawal destination mismatch  
**Suggested severity:** Low  
**Confidence in source-level behaviour:** High  
**Affected file:** [MerkleDistributor.sol, withdraw()](https://github.com/aro-network/aro-evm-contract/blob/d3d6112eb10f60a8355d7e869f5106c5ba929dc6/contracts/rewards/MerkleDistributor.sol#L54-L63)

### Evidence

The function accepts a `recipient` argument and checks that it is not the zero address. However, the transfer call uses `_msgSender()` as the destination, while the emitted `Withdrawn` event records the supplied `recipient`.

Relevant logic:

```solidity
function withdraw(address recipient, uint256 amount) external onlyOwner {
    require(recipient != address(0), "Invalid recipient");
    require(amount > 0, "Invalid amount");

    uint256 balance = IERC20(token).balanceOf(address(this));
    if (amount <= balance) {
      TokensTransfer.transferTokens(token, address(this), _msgSender(), amount);
    }

    emit Withdrawn(_msgSender(), recipient, amount);
}
```

### Expected versus observed behaviour

- **Expected from the function signature and event:** tokens are sent to the supplied `recipient`.
- **Observed in the reviewed code:** tokens are sent to the owner who called the function; the event records the different, supplied recipient.

### Potential impact

An owner who intends to withdraw tokens directly to another treasury or destination address cannot do so through this function as written. The owner receives the tokens instead. This is an owner-operated functional issue, not evidence that an unauthorised account can withdraw funds.

### Recommended correction for maintainers

If the intended behaviour is to pay the supplied recipient, pass `recipient` to `transferTokens`. Add a regression test that calls `withdraw(recipient, amount)` and verifies that the recipient's balance increases by the requested amount while the caller's balance does not.

## 4. Finding F-02 — RewardsDistributor may emit Withdrawn when no transfer occurs

**Classification:** Event consistency / operational observability  
**Suggested severity:** Low  
**Confidence in source-level behaviour:** High  
**Affected file:** [RewardsDistributor.sol, withdraw()](https://github.com/aro-network/aro-evm-contract/blob/d3d6112eb10f60a8355d7e869f5106c5ba929dc6/contracts/rewards/RewardsDistributor.sol#L103-L115)

### Evidence

The function transfers tokens only when `amount <= balance`. If the requested amount exceeds the contract balance, the transfer branch is skipped, but execution continues to emit `Withdrawn` with the originally requested amount.

### Potential impact

Off-chain event consumers, dashboards, or operators may interpret the event as a completed withdrawal even though no token transfer occurred. This can create incorrect operational records or reconciliation results.

### Recommended correction for maintainers

Prefer reverting when `amount > balance`, for example with an explicit insufficient-balance requirement before the transfer. Alternatively, emit an event only when a transfer actually succeeds and make the event semantics explicit.

## 5. Additional review notes

- `RewardsDistributor.claim()` uses a non-reentrancy guard, verifies the selected Merkle root and proof, and updates cumulative claimed rewards before transferring tokens.
- `MerkleDistributor.claim()` marks the index claimed before making the token transfer. A failed transfer reverts the transaction, including the state update.
- `ProtocolSettings` restricts treasury and parameter updates to the protocol owner.
- The deployment script defaults the treasury to the deployer address if `TREASURY_ADDRESS` is not supplied. This is a deployment-configuration consideration; the actual deployment value was not verified.
- The repository's `package.json` defines an `npm test` placeholder that exits with an error, while the README instructs users to run the Hardhat test runner directly. This is a test-workflow/documentation inconsistency, not a smart-contract vulnerability.
- The source reviewed is pinned to the revision above. Confirm whether this repository and revision correspond to any current deployment before drawing conclusions about live ARO systems.

## 6. Questions for the ARO maintainers

1. Is `aro-evm-contract` used by any current ARO production or testnet deployment?
2. Is `MerkleDistributor.withdraw()` intended to transfer funds to the supplied `recipient`, or is the owner-only self-withdrawal behaviour intentional?
3. Should `RewardsDistributor.withdraw()` revert when the requested amount exceeds the available balance?
4. Are there newer or private contract repositories that supersede this public source?

## 7. Responsible research statement

This report documents source-level observations for maintainer review. It does not claim that a deployed contract is vulnerable, and it does not establish exploitability or impact on live funds. No live testing was performed. Any further testing should be limited to a local development environment or conducted only with explicit written authorization.

---
Prepared as part of the independent ARO Security Research Lab.
