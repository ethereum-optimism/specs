# OptimismPortal

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [Overview](#overview)
- [Definitions](#definitions)
  - [Bridge Hook Address](#bridge-hook-address)
  - [Unsafe Target](#unsafe-target)
  - [Deposit Counter](#deposit-counter)
- [IBridgeHook](#ibridgehook)
- [Item Construction](#item-construction)
- [Routing and Recognition](#routing-and-recognition)
- [Terms Commitment](#terms-commitment)
- [Withdrawals and When They Are Held](#withdrawals-and-when-they-are-held)
- [Function Specification](#function-specification)
  - [initialize](#initialize)
  - [bridgeHook](#bridgehook)
  - [removeHook](#removehook)
  - [depositTransaction](#deposittransaction)
  - [proveWithdrawalTransaction](#provewithdrawaltransaction)
  - [finalizeWithdrawalTransactionExternalProof](#finalizewithdrawaltransactionexternalproof)
  - [completeDepositTransaction](#completedeposittransaction)
  - [completeWithdrawalTransaction](#completewithdrawaltransaction)
- [Resource Metering](#resource-metering)
- [Invariants](#invariants)
  - [iCM-001: A held item executes only on its committed terms](#icm-001-a-held-item-executes-only-on-its-committed-terms)
    - [Impact](#impact)
  - [iCM-002: A held item completes at most once](#icm-002-a-held-item-completes-at-most-once)
    - [Impact](#impact-1)
  - [iCM-003: A hook can only delay or refuse an item](#icm-003-a-hook-can-only-delay-or-refuse-an-item)
    - [Impact](#impact-2)
  - [iCM-004: A chain with no hook configured is unaffected](#icm-004-a-chain-with-no-hook-configured-is-unaffected)
    - [Impact](#impact-3)
  - [iCM-005: A held withdrawal keeps its minimum gas guarantee](#icm-005-a-held-withdrawal-keeps-its-minimum-gas-guarantee)
    - [Impact](#impact-4)
- [Security Considerations](#security-considerations)
  - [Why the Bridge and the Hook Are Unsafe Targets](#why-the-bridge-and-the-hook-are-unsafe-targets)
  - [Changing the Hook](#changing-the-hook)
  - [Chains With Migrated Pre-Bedrock Withdrawals](#chains-with-migrated-pre-bedrock-withdrawals)
  - [Gas Headroom on the Deposit Path](#gas-headroom-on-the-deposit-path)
  - [Gas Headroom on the Withdrawal Path](#gas-headroom-on-the-withdrawal-path)
  - [Withdrawal Data a Hooked Chain Supports](#withdrawal-data-a-hooked-chain-supports)
  - [The Portal as the Screening Boundary](#the-portal-as-the-screening-boundary)
  - [Cost When No Hook Is Set](#cost-when-no-hook-is-set)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

> **Note:** This document is not finalized and should be considered experimental.

## Overview

This page specifies what the `OptimismPortal` gains when a chain enables a bridge hook. The model those changes
serve, and the vocabulary they use, are in the [Compliance Module overview](./overview.md).

The Portal is the only contract that asks the hook. It builds every [Item](./overview.md#item), offers it to the hook,
commits the terms of every item the hook defers, and runs a deferred item later on exactly those terms. Everything the
hook can do, it does through the four functions in [`IBridgeHook`](#ibridgehook).

## Definitions

### Bridge Hook Address

The **Bridge Hook Address** is network-specific state on the Portal. It is set only through
[`initialize`](#initialize), by the ProxyAdmin or its owner, and cleared only by [`removeHook`](#removehook). While it
is `address(0)`, the Portal behaves as on a default OP Stack chain.

The `L1StandardBridge` does not hold the hook address. The Portal is the contract that moves the bridge's escrow when
an ERC-20 deposit or withdrawal is held.

Removing the hook stops screening for new items and strands every item already held. Its commitment stays in the
Portal, and its value stays with the removed hook.

### Unsafe Target

An Unsafe Target is an address a withdrawal may not call. The default set is the `OptimismPortal` itself and the
`ETHLockbox`. While a hook is set, this page adds the `L1StandardBridge` and the
[Bridge Hook Address](#bridge-hook-address). See
[Why the Bridge and the Hook Are Unsafe Targets](#why-the-bridge-and-the-hook-are-unsafe-targets).

### Deposit Counter

The **Deposit Counter** is a counter the Portal assigns to a deposit when it screens it. A withdrawal carries its own
nonce, unique on L2, so it is already unique, but a deposit has no unique field of its own: two identical deposits in
the same block are otherwise indistinguishable. The counter is what makes a deposit's [Identifier](./overview.md#identifier)
name exactly one deposit, and the identifier exists only from the moment the counter is assigned. The counter MUST
be strictly increasing and MUST never be reused, including across hook changes and re-initialization.

## IBridgeHook

```solidity
interface IBridgeHook {
    function screenDeposit(Item calldata item) external returns (bool pass_);
    function holdDeposit(Item calldata item) external payable;
    function screenWithdrawal(Item calldata item, uint256 finalizableAt) external returns (bool pass_);
    function holdWithdrawal(Item calldata item) external payable;
}
```

`screenDeposit` and `screenWithdrawal` carry the [Screening Outcome](./overview.md#screening-outcome) in how they
return:

| Outcome | How the hook signals it | What the Portal does |
| --- | --- | --- |
| Proceed | returns `true` | the item takes the normal path, unchanged |
| Hold | returns `false` | the Portal commits the item's terms and moves its value to the hook |
| Reject | reverts | the whole transaction reverts and nothing is consumed |

`screenWithdrawal` also receives `finalizableAt`, the [Finalizable Time](./overview.md#finalizable-time) of the proof
being finalized, so a hook can reject an uncleared withdrawal until it is ready to hold it. See
[Withdrawals and When They Are Held](#withdrawals-and-when-they-are-held).

The Portal builds its own items and commits to their terms itself. It asks the hook only what to do with them.

## Item Construction

The Portal builds an item from what it sees: the sender, target, value and call. Token transfers are items too, since
the standard bridges send their messages through the Portal. When the Portal
[recognizes](#routing-and-recognition) a token transfer between the L1 and L2 standard bridges, in either direction, it
marks the item as one. The tokens and the amount stay in the item's data, where the bridge and the hook read them. The
sender and target stay the messengers, and the hook decodes the real [Parties](./overview.md#parties) for the policy.

An item's [Identifier](./overview.md#identifier) is `keccak256(abi.encode(item))`, computed the same way by the Portal
and the hook, so both agree on which item a verdict names and the verdict covers every term. The following shape
carries the fields the identifier must bind:

```solidity
enum Direction { Deposit, Withdrawal }
enum Asset { ETH, ERC20 }

struct Item {
    Direction direction;
    Asset     asset;       // ERC20 when the Portal recognizes a transfer between the standard bridges
    address   from;        // a deposit's sender stays aliased
    bool      aliased;
    address   to;
    uint256   ethAmount;   // a deposit's msg.value, or a withdrawal's value
    uint256   l2Value;     // deposits only
    uint256   gasLimit;
    bool      isCreation;  // deposits only
    bytes     data;        // for a token transfer, carries the tokens and the amount
    uint256   nonce;       // deposit counter, or withdrawal nonce
}
```

## Routing and Recognition

The Portal recognizes one shape: a message between the two canonical bridges.

- For a deposit, the envelope's sender is the messenger, which the Portal derives from its own caller, and the
  messenger stamps the `L1StandardBridge` as the inner sender.
- For a withdrawal, the proven sender is the L2 messenger and the inner sender is the `L2StandardBridge`.
- In both, the outer target is the other canonical messenger: the `L2CrossDomainMessenger` for a deposit and the
  `L1CrossDomainMessenger` for a withdrawal.
- In both, the inner call is `finalizeBridgeERC20`, and the inner target is the other canonical bridge: the
  `L2StandardBridge` for a deposit and the `L1StandardBridge` for a withdrawal.
- In both, the item carries no ETH.

Nobody can choose the senders, so a message that matches came from the bridge, addressing its counterpart. The Portal
marks such an item as a token transfer, and moves escrow only for it.

The bridge trusts the Portal on the envelope: who sent the message, through which messenger, to which bridge. It never
sees the envelope itself, only the inner `finalizeBridgeERC20` call, which it decodes on its own.

The recognition still has to be correct, because the bridge acts on it. It gives the Portal no new authority: the
messenger already accepts relays only from the Portal, with a sender the Portal supplies, so a faulty Portal can
already reach the bridge's escrow.

## Terms Commitment

```solidity
mapping(bytes32 => bool) public heldDeposits;    // keyed by the item's identifier
mapping(bytes32 => bool) public heldWithdrawals; // keyed by the item's identifier
```

One bit per deferred item, recording the exact terms the protocol agreed to defer, already validated on the way in.
When the hook asks to complete an item, the Portal rebuilds the key from the arguments it receives and requires the
matching bit.

The bridge keeps no commitments. It moves escrow only when the Portal calls, and only for a message the Portal has
committed to.

## Withdrawals and When They Are Held

A withdrawal is screened each time someone tries to finalize it.

- If the hook proceeds, the withdrawal pays out through the normal path. For tokens that is the messenger and the
  bridge, as on a default chain.
- If the hook rejects, the finalization reverts. The withdrawal can be finalized again later, for example once it
  clears.
- If the hook holds, the withdrawal is marked finalized and its value moves to the hook, ETH from the `ETHLockbox` and
  escrowed tokens from the bridge.

The protocol cannot force a hold, because the hook can always reject instead. How long flagged value stays in protocol
contracts is therefore the chain's commitment, not the protocol's. It is kept by finalizing flagged withdrawals once
the policy would hold them, which is an ordinary finalization that anyone can trigger through the existing
permissionless entry points.

## Function Specification

### initialize

Initializes the Portal. It is the only way to set the [Bridge Hook Address](#bridge-hook-address). Only the
`_bridgeHook` parameter is new, and the rest of the behavior is unchanged. A hook MUST NOT be set on a chain that
carries migrated pre-Bedrock withdrawals. See
[Chains With Migrated Pre-Bedrock Withdrawals](#chains-with-migrated-pre-bedrock-withdrawals).

**Parameters:**

- `_bridgeHook`: the contract implementing [`IBridgeHook`](#ibridgehook), or `address(0)` to keep the current hook.

**Behavior:**

- MUST revert if the caller is not the ProxyAdmin or its owner.
- MUST leave `bridgeHook` unchanged if `_bridgeHook` is `address(0)`.
- MUST otherwise set `bridgeHook` to `_bridgeHook`, replacing any hook already set, and emit `BridgeHookSet`.
- MUST leave `heldDeposits`, `heldWithdrawals` and the [Deposit Counter](#deposit-counter) unchanged.

### bridgeHook

Returns the [Bridge Hook Address](#bridge-hook-address).

- MUST return `address(0)` if the chain has not configured a hook.

### removeHook

Removes the [Bridge Hook Address](#bridge-hook-address).

**Behavior:**

- MUST revert if the caller is not the ProxyAdmin owner.
- MUST revert with `OptimismPortal_InvalidBridgeHookState` if `bridgeHook` is `address(0)`.
- MUST set `bridgeHook` to `address(0)` and emit `BridgeHookRemoved` with the removed hook.

### depositTransaction

Accepts deposits of ETH and data. Behavior must remain unchanged while `bridgeHook` is `address(0)`.

**Behavior, when `bridgeHook` is not `address(0)`:**

- MUST perform every check it performs on a default OP Stack chain before consulting the hook, apart from the
  resource meter, which runs after. See [Resource Metering](#resource-metering).
- MUST take today's normal path, unchanged, without consulting the hook, when the caller is the ProxyAdmin owner.
- MUST assign the [Deposit Counter](#deposit-counter) and build the item from it before calling the hook, so the
  identifier the hook screens is the identifier the Portal commits to if it holds.
- MUST call `bridgeHook.screenDeposit` with that item.
- MUST take today's normal path, unchanged, when `screenDeposit` returns `true`.
- MUST revert when `screenDeposit` reverts.
- When `screenDeposit` returns `false`, it MUST hold the deposit:
  - MUST run the resource meter before holding, so the L1 gas the hold spends, including in the token's code, is not
    credited against the charge.
  - MUST set `heldDeposits[identifier]` to `true` before moving any value.
  - MUST NOT emit a `TransactionDeposited` event.
  - MUST NOT lock the deposit's ETH in the `ETHLockbox`; the ETH goes to the hook instead.
  - MUST ask the `L1StandardBridge` to move its escrow for the item, if the item is identified as a
    [Token Bridge Message](./overview.md#token-bridge-message) by calling `holdERC20` on the `L1StandardBridge`.
  - MUST then move any ETH the deposit carries to the hook by calling `holdDeposit` with that value.
  - MUST emit `DepositHeld` with the item's identifier.

### proveWithdrawalTransaction

Proves a withdrawal transaction.

**Behavior:**

- MUST revert if the withdrawal target is an [Unsafe Target](#unsafe-target).
- MUST NOT consult the hook since a withdrawal is screened when it is finalized, not when it is proven.
- MUST otherwise behave as on a default OP Stack chain while `bridgeHook` is `address(0)`.

### finalizeWithdrawalTransactionExternalProof

Finalizes a withdrawal using a proof submitted by another address.

**Behavior:**

- MUST revert if the withdrawal target is an [Unsafe Target](#unsafe-target).
- MUST otherwise behave as on a default OP Stack chain while `bridgeHook` is `address(0)`.

**Behavior, when `bridgeHook` is not `address(0)`:**

- MUST perform every check it performs on a default OP Stack chain, including `checkWithdrawal`, before consulting the
  hook.
- MUST mark the withdrawal as finalized before calling the hook.
- MUST unlock the withdrawal's ETH from the `ETHLockbox` before consulting the hook, whether or not the withdrawal is
  held, since the Portal pays the hook from its own balance. A held withdrawal's ETH reaches the hook before the
  `L1CrossDomainMessenger` checks its message. See
  [Chains With Migrated Pre-Bedrock Withdrawals](#chains-with-migrated-pre-bedrock-withdrawals).
- MUST call `bridgeHook.screenWithdrawal` with the item and the [Finalizable Time](./overview.md#finalizable-time) of
  the proof it is finalizing, before forwarding the withdrawal call to the appropriate target.
- MUST take the normal path, unchanged, when `screenWithdrawal` returns `true`.
- MUST revert, consuming nothing and leaving the withdrawal finalizable, when `screenWithdrawal` reverts.
- When `screenWithdrawal` returns `false`, it MUST hold the withdrawal:
  - MUST set `heldWithdrawals[identifier]` to `true` before moving any of the item's value to the hook.
  - MUST NOT forward the withdrawal call to its target.
  - MUST NOT emit `WithdrawalFinalized`, so a held withdrawal is not reported as paid.
  - MUST ask the `L1StandardBridge` to move its escrow for the item, if the item is a recognized
    [Token Bridge Message](./overview.md#token-bridge-message) by calling `holdERC20` on the `L1StandardBridge`.
  - MUST then move the withdrawal's ETH to the hook by calling `holdWithdrawal` with that value.
  - MUST emit `WithdrawalHeld` with the item's identifier and the withdrawal hash.

### completeDepositTransaction

Executes a held deposit on the terms the Portal committed to. The [Bridge Hook Address](#bridge-hook-address) calls
this function when it is ready to release the deposit.

**Parameters:**

- `_item`: the item as it was held. The Portal rebuilds its identifier from this preimage.

**Behavior:**

- MUST revert if the caller is not the [Bridge Hook Address](#bridge-hook-address).
- MUST revert if `heldDeposits[identifier]` is not `true`.
- MUST revert if the ETH sent with the call does not match the item's committed value.
- MUST delete `heldDeposits[identifier]` before moving any value.
- MUST ask the `L1StandardBridge` to take its escrow back, if the item is a recognized
  [Token Bridge Message](./overview.md#token-bridge-message) by calling `restoreERC20` on the `L1StandardBridge`.
- MUST then lock the ETH sent with the call in the `ETHLockbox`, as on the normal deposit path.
- MUST emit a `TransactionDeposited` event with the committed terms, using the item's `from` unchanged.
- MUST NOT re-derive `from` from `msg.sender`, aliased or not: the caller is the hook, and the item's `from` already
  carries the aliasing applied when the deposit was submitted.
- MUST NOT run the resource meter again: a completion counts only against the per-block count in
  [Resource Metering](#resource-metering).
- MUST NOT revert if the system is paused, matching `depositTransaction` on a default OP Stack chain.

### completeWithdrawalTransaction

Runs a held withdrawal on the terms the Portal committed to. The [Bridge Hook Address](#bridge-hook-address) calls
this function when it is ready to release the withdrawal.

**Parameters:**

- `_item`: the item as it was held. The Portal rebuilds the item's identifier from this preimage.

**Behavior:**

- MUST revert if the caller is not the [Bridge Hook Address](#bridge-hook-address).
- MUST revert if the system is paused.
- MUST revert if the [L2 Withdrawal Sender](../../fault-proof/stage-one/optimism-portal.md#l2-withdrawal-sender) is
  not `DEFAULT_L2_SENDER`, so a completion cannot run inside another withdrawal's execution.
- MUST revert if `heldWithdrawals[identifier]` is not `true`.
- MUST revert if the ETH sent with the call does not match the item's committed value.
- MUST revert if the item's target is an [Unsafe Target](#unsafe-target) at the time of completion.
- MUST delete `heldWithdrawals[identifier]` before moving any value.
- MUST NOT unlock ETH from the `ETHLockbox`, since the withdrawal's ETH is the value sent with the call.
- MUST ask the `L1StandardBridge` to take its escrow back, if the item is a recognized
  [Token Bridge Message](./overview.md#token-bridge-message) by calling `restoreERC20` on the `L1StandardBridge`.
- MUST set the L2 Withdrawal Sender to the item's committed sender before forwarding the call.
- MUST forward the call to the target with `SafeCall.callWithMinGas` and the item's committed `gasLimit`.
- MUST unset the L2 Withdrawal Sender after the call returns.
- MUST revert if the forwarded call fails, so the withdrawal stays held and can be completed again later. This
  diverges from `finalizeWithdrawalTransaction`, which records the failure as finalized with `success = false`
  unless the withdrawal came from the `L2CrossDomainMessenger`. A withdrawal sent through the
  `L1CrossDomainMessenger` completes even when its message fails, because the messenger catches the failure. See
  [The Portal as the Screening Boundary](#the-portal-as-the-screening-boundary).
- MUST emit `WithdrawalFinalized` with `success` as `true`.

## Resource Metering

A held deposit is paid for once, at submission, like any other deposit. Its gas counts against the deposit limit of
the L1 block where it completes, since that is where it reaches L2. A completion that does not fit reverts and can be
sent again in the next block.

The meter's parameters and pricing are unchanged. A deposit is capped and priced at submission the same way as on a
default OP Stack chain, so the deposit fee still follows submissions. While a hook is set, the Portal also counts
the deposit gas published in each L1 block. Ordinary deposits and completions share that count, under the same max
resource limit.

What does change is when the charge happens. The meter runs after the hook is consulted, and a held deposit is
charged before it is held, so the L1 gas the hold spends, including in the token's code, is not credited against the
charge, while the L1 gas spent inside `screenDeposit` still is. A held deposit therefore costs more L1 gas in total
than the same deposit on a chain with no hook.
See [Gas Headroom on the Deposit Path](#gas-headroom-on-the-deposit-path).

Because the gas spent inside `screenDeposit` is credited, a hook MUST NOT make a deposit from it, directly or through
any code it calls, and MUST NOT call code a depositor or a token controls. A policy is bound by the same rule; see
[Requirements on a Policy](./policy.md#requirements-on-a-policy).

The count covers the whole L1 block in which a hook is set or removed. Setting a hook starts it from the gas the
block already bought, and removing the hook leaves it running until the block ends.

**A completion is never charged again.**

## Invariants

### iCM-001: A held item executes only on its committed terms

A protocol contract only ever executes terms it committed to. The Portal rebuilds the commitment key from the preimage
it is handed at completion and requires the matching bit, so an item that does not match a commitment cannot be
executed.

#### Impact

**Severity: Critical**

If violated, a hook could run an item the protocol never agreed to defer, or run a deferred item on altered terms,
redirecting value or changing what the item does on L2.

### iCM-002: A held item completes at most once

The Portal deletes the commitment registered in either `heldDeposits` or `heldWithdrawals` before any value moves.

#### Impact

**Severity: Critical**

If violated, a held item could be completed repeatedly, draining the Portal, the `ETHLockbox` or the bridge's escrow.

### iCM-003: A hook can only delay or refuse an item

The Portal builds every item and commits its terms. The hook chooses which item moves and when, never where the value
goes or what the item does.

#### Impact

**Severity: Critical**

If violated, the contract at the hook address could redirect user value or decide arbitrary execution on both L1 and
L2. That is far more authority than setting a hook is meant to grant to whoever can upgrade it.

### iCM-004: A chain with no hook configured is unaffected

While `bridgeHook` is `address(0)`, every entry point behaves exactly as on a default OP Stack chain, apart from the
[Resource Metering](#resource-metering) count in the block where a hook is removed.

#### Impact

**Severity: High**

If violated, chains that never opted in would change behavior on upgrade, which the feature exists to avoid.

### iCM-005: A held withdrawal keeps its minimum gas guarantee

A withdrawal carries a gas limit for the call it will make on L1. Holding splits that call into two transactions: the
finalization that defers it, and the completion that executes it. The gas limit has to survive this deferring.

A held withdrawal is recorded as finalized and its call does not execute. The commitment is what carries the guarantee
across. [`completeWithdrawalTransaction`](#completewithdrawaltransaction) forwards the call with
`SafeCall.callWithMinGas` and the committed `gasLimit`, and reverts if that call fails. The target receives the gas
limit the withdrawal carries, whether the withdrawal was held or not.

Without this, the withdrawal is consumed at finalization, and the gas limit set on L2 would apply to nothing.

#### Impact

**Severity: Critical**

If violated, a held withdrawal completes with less gas than its sender asked for. The target call might fail.
The commitment is already deleted and cannot be retried, leaving whichever value it carries stranded.

## Security Considerations

### Why the Bridge and the Hook Are Unsafe Targets

The Portal forwards a withdrawal's call itself, so the target sees the Portal as its caller, and that is what those
entry points authenticate. A withdrawal targeting the `L1StandardBridge` with a `holdERC20` call moves
escrow the Portal never committed to, and one targeting the hook with a `holdDeposit` call writes a record for an
item the Portal never held.

The bridge is unsafe only while a hook is set, because its new entry points revert until then. A withdrawal to the
bridge proven while `bridgeHook` is `address(0)` cannot be finalized while a hook is set.

The hook is an Unsafe Target only while it is set. After [`removeHook`](#removehook) or a replacement through
[`initialize`](#initialize), the former hook is an ordinary target, and a withdrawal can call it with the Portal as its
caller. A hook MUST therefore check that it is still the Portal's hook, with `bridgeHook() == address(this)`, and not
only that its caller is the Portal.

The address can also change after a withdrawal is proven or held, so the checks can disagree. Finalization decides
for a withdrawal that pays out directly, and completion decides for a held one.

### Changing the Hook

Replacing or removing a hook while items are held does not move their value, which stays with the former hook.

`initialize` is the only way to set a hook, so changing it also re-applies every other `initialize` argument: the
`SystemConfig`, the `AnchorStateRegistry` and the proof maturity delay. The operator must pass the current values. A
wrong proof maturity delay, for example, changes when every withdrawal already proven can be finalized. A zero
`ETHLockbox` keeps the current one, as a zero hook does.

### Chains With Migrated Pre-Bedrock Withdrawals

A hook MUST NOT be set on a chain that carries migrated pre-Bedrock withdrawals, such as OP Mainnet.

Those withdrawals include some that were already relayed before Bedrock, and they can still be proven. On a chain
with no hook, finalizing one reaches the `L1CrossDomainMessenger`, which rejects an already-relayed legacy message,
and the Portal reverts the whole finalization, so its ETH stays where it is. With a hook, the Portal unlocks the ETH
before screening, and a hold never calls the messenger. The ETH moves to the hook, where the same messenger check
makes every completion fail, leaving the ETH that backs other withdrawals short by that amount. Anyone can do this by
proving and finalizing such a withdrawal once the policy would hold it.

The restriction lasts until the Portal rejects already-relayed legacy withdrawals before screening. See
[ethereum-optimism/optimism#24397](https://github.com/ethereum-optimism/optimism/issues/24397).

### Gas Headroom on the Deposit Path

A held deposit pays for its hold on top of its resource charge, because the meter runs before the hold and credits only
the gas spent up to that point. Both have to fit in one L1 transaction.

When the deposit base fee is close to the L1 base fee or above it, the charge is large. The L1 transaction gas cap is
then reached before the max resource limit, so the highest L2 gas limit a held deposit can carry is lower than on a
chain with no hook. The gap grows with the deposit's data. When the L1 base fee is well above the deposit base fee, the
charge is small, and both kinds of chain are capped by the max resource limit instead.

In the first case, a deposit between the two limits succeeds while the policy lets it proceed, and runs out of gas when
the policy holds it. The deposit is not consumed, since the whole transaction reverts. It can be sent again with a lower
L2 gas limit, down to the `minimumGasLimit` its data requires.

### Gas Headroom on the Withdrawal Path

The hook runs before `SafeCall.callWithMinGas`, so finalizing a cleared withdrawal also pays for the hook. This cannot
brick a withdrawal, because `callWithMinGas` checks the remaining gas when it makes the call, so a finalization
without enough gas reverts, consumes nothing, and can be retried with more.

It does cost headroom. A withdrawal whose gas limit is close to the most gas an L1 transaction can use may no longer
fit in one transaction. Nothing runs inside the relay, so token withdrawals do not depend on the gas the user set on
L2.

### Withdrawal Data a Hooked Chain Supports

A hooked chain officially supports withdrawals whose `data` is at most 120,000 bytes, the same limit the Portal
enforces on a deposit's data. The limit counts the whole field the withdrawal **was proven with**, so for a token
withdrawal it includes the messenger's `relayMessage` envelope. Within the limit, an ETH or a token withdrawal can be
screened and then paid, or held and later completed, by an ordinary transaction that includes the data in its
calldata and stays within the L1 transaction gas cap.

The limit assumes the withdrawal's gas limit leaves room for the rest of the transaction. Paying or completing a
withdrawal forwards its own gas limit to the target, so a withdrawal within the limit whose gas limit is close to the
most gas an L1 transaction can use can be held and then fail to complete. See
[Gas Headroom on the Withdrawal Path](#gas-headroom-on-the-withdrawal-path).

Nothing enforces the limit: L2 does not cap a withdrawal's data and the Portal does not reject one that carries more,
so a user can initiate and prove a larger withdrawal like any other.

Above that size the hook cannot reliably move the withdrawal. Two things might fail.

The hold may not fit in one transaction. The finalization then reverts and consumes nothing, so the withdrawal's value
stays in the `ETHLockbox` or the Portal for ETH, and in the bridge's escrow for tokens. It is paid through the normal
path once the hook lets it proceed, for example after a clear verdict, as long as that path fits, since paying skips the
work of holding it. It is also paid without a verdict if the hook is removed, or if the hook stops screening it, as the
ComplianceModule's [Disable Switch](../contracts/L1/compliance-module.md#disable-switch) does for withdrawals initiated
at or after its cutoff. The sender chooses the data size, so a flagged sender can keep their withdrawal's value out of
the hook's custody this way, though not get it paid while it is screened.

Or the hold may fit and the completion not, leaving a cleared item with the hook until an upgrade moves it.

### The Portal as the Screening Boundary

The hook screens an item before the Portal hands it to its target. Once the Portal's call to a withdrawal's target
succeeds, whatever happens to its value is not a concern of the Portal or the hook.

For a withdrawal sent through the `L1CrossDomainMessenger`, that target is the messenger, which catches a failure of
the message it relays, records the message as failed and returns normally. A held withdrawal whose message fails
therefore completes without paying its recipient. The Portal deletes its commitment and emits `WithdrawalFinalized`
with `success` as `true`, while its ETH stays in the messenger and its escrowed tokens stay with the bridge. Anyone
can replay the message later through `relayMessage`, which never reaches the Portal, so neither the hook nor the
policy is consulted, and an expired verdict or a party denied since the completion does not stop it.

### Cost When No Hook Is Set

A chain that has not configured a hook pays one `SLOAD`, which short circuits the rest of the hook logic. A deposit
also reads the published-gas count from [Resource Metering](#resource-metering).
