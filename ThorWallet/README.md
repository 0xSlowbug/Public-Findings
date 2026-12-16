# THORWallet – Security Review

## Protocol Overview

THORWallet is a cross-chain DeFi ecosystem that provides users with access to cryptocurrency swaps, bridging, and other decentralized financial services.

This review covers a vulnerability in the Bridged TITN token implementation, where users can bypass intended transfer restrictions by exploiting cross-chain bridging functionality powered by LayerZero.

## Audit Details

| Field | Details |
|---|---|
| Protocol | THORWallet |
| Audit Type | Competitive Audit |
| Finding ID | F-9 / S-401 |
| Severity | High |
| Researcher | 0xSlowbug |
| Status | Reported |

---

## Findings

### [H-1] Bridged TITN Tokens Enable Indirect Trading Between Users Despite Transfer Restrictions

**Severity:** High

**Researcher:** 0xSlowbug

#### Summary

The Bridged TITN token is designed to restrict transfers until the admin unlocks trading. While transfers are limited to predefined contracts, such as the staking contract and LayerZero endpoint, users can bypass these restrictions by transferring tokens indirectly through cross-chain bridging.

An attacker can bridge TITN tokens from one chain to another using a different user's address as the recipient. The recipient can subsequently bridge the tokens back to the original chain, effectively transferring ownership without performing a direct token transfer.

This defeats the intended transfer restrictions and enables users to trade TITN tokens before official trading is enabled.

Furthermore, malicious users can accumulate TITN tokens at artificially low prices through off-chain arrangements before the restrictions are lifted. Once trading is enabled on Uniswap or other liquidity pools, these accumulated tokens can be sold at a premium, potentially causing a significant price drop.

#### Root Cause

The vulnerability originates from insufficient recipient validation in the cross-chain bridging mechanism.

Two key functions contribute to the issue:

1. **`_validateTransfer()`**

   This function correctly restricts direct transfers to arbitrary addresses on the same chain. However, the restriction does not prevent users from transferring tokens indirectly through cross-chain bridging.

2. **`_credit()`**

   The LayerZero receiver's `_credit()` function mints tokens to the recipient specified in the cross-chain message without verifying that the destination recipient corresponds to the original sender.

   Consequently, users can bridge tokens directly to another user's address on a different chain, bypassing the intended transfer restrictions.

#### Internal Preconditions

- TITN transfers are restricted through `isBridgedTokensTransferLocked`.
- Cross-chain bridging through LayerZero remains enabled.
- The `_credit()` function allows tokens to be minted to arbitrary destination addresses without validating the original sender.

#### External Preconditions

- Two users are willing to exchange TITN tokens through cross-chain bridging.
- The destination chain supports the bridged TITN token.

#### Attack Path

1. User A acquires TITN tokens on Arbitrum.
2. User A initiates a cross-chain bridge transaction, specifying User B's address as the recipient on Base.
3. LayerZero processes the cross-chain message.
4. The destination contract executes `_credit()` and mints the bridged TITN tokens directly to User B on Base.
5. User B now controls the tokens despite the protocol's same-chain transfer restrictions.
6. User B initiates another bridge transaction, sending the tokens from Base back to their own address on Arbitrum.
7. The destination contract executes `_credit()` again, minting the tokens to User B on Arbitrum.

**Result:** User A has effectively transferred TITN tokens to User B without executing a direct token transfer.

This mechanism enables indirect peer-to-peer trading while the protocol's transfer restrictions are still active.

#### Impact

The vulnerability defeats the protocol's intended restriction on TITN token transfers and enables unauthorized trading before the official trading unlock.

Potential consequences include:

- **Restriction bypass:** Users can transfer ownership of TITN tokens despite the transfer lock.
- **Premature trading:** Users can conduct off-chain agreements and exchange tokens through cross-chain bridging before official trading begins.
- **Market manipulation:** Malicious users can accumulate large token positions at artificially low prices.
- **Price instability:** Once transfers are unlocked and liquidity pools become available, accumulated tokens can be sold into the market, potentially causing significant downward price pressure.

#### Proof of Concept

The following test demonstrates how User A can bridge TITN from Arbitrum to User B on Base, after which User B bridges the tokens back to their own address on Arbitrum.

```javascript
it.only('should let a user bridge TITN to BASE and back to ARBITRUM to another user', async function () {
  // Step 1: User1 gets ARB.TITN by converting TGT
  await tgt.connect(user1).approve(
    mergeTgt.address,
    ethers.utils.parseUnits('100', 18)
  )

  await tgt.connect(user1).transferAndCall(
    mergeTgt.address,
    ethers.utils.parseUnits('100', 18),
    '0x'
  )

  // Claim TITN
  const claimableAmount = await mergeTgt.claimableTitnPerUser(user1.address)
  await mergeTgt.connect(user1).claimTitn(claimableAmount)

  // Step 2: Record initial balances on both chains
  const initialArbBalanceUser1 = await arbTITN.balanceOf(user1.address)
  const initialBaseBalanceUser2 = await baseTITN.balanceOf(user2.address)

  // Step 3: Bridge ARB.TITN from User1 to User2 on BASE
  const options = Options.newOptions()
    .addExecutorLzReceiveOption(200000, 0)
    .toHex()
    .toString()

  const sendParam = [
    eidA,
    ethers.utils.zeroPad(user2.address, 32),
    claimableAmount.toString(),
    claimableAmount.toString(),
    options,
    '0x',
    '0x',
  ]

  const [nativeFee] = await arbTITN.quoteSend(sendParam, false)

  await arbTITN.connect(user1).send(
    sendParam,
    [nativeFee, 0],
    user1.address,
    { value: nativeFee }
  )

  // Step 4: Validate balances after bridging
  const balanceArbUser1After = await arbTITN.balanceOf(user1.address)
  const balanceBaseUser2After = await baseTITN.balanceOf(user2.address)

  expect(balanceArbUser1After).to.be.eql(
    ethers.utils.parseUnits('0', 18)
  )

  expect(balanceBaseUser2After).to.be.eql(claimableAmount)

  // Step 5: User2 bridges tokens back to their own address on Arbitrum
  const sendParamBack = [
    eidB,
    ethers.utils.zeroPad(user2.address, 32),
    claimableAmount.toString(),
    claimableAmount.toString(),
    options,
    '0x',
    '0x',
  ]

  const [nativeFeeBack] = await baseTITN.quoteSend(sendParamBack, false)

  await baseTITN.connect(user2).send(
    sendParamBack,
    [nativeFeeBack, 0],
    user2.address,
    { value: nativeFeeBack }
  )

  // Step 6: Validate balances after bridging back
  const finalBaseBalanceUser2 = await baseTITN.balanceOf(user2.address)
  const finalArbBalanceUser2 = await arbTITN.balanceOf(user2.address)

  expect(finalBaseBalanceUser2).to.be.eql(
    ethers.utils.parseUnits('0', 18)
  )

  expect(finalArbBalanceUser2).to.be.eql(claimableAmount)
})
```

**Expected Result:** The test successfully demonstrates that User A can transfer TITN ownership to User B through cross-chain bridging despite the protocol's transfer restrictions.

#### Mitigation

Enforce recipient validation inside the LayerZero receiver's `_credit()` function.

The destination contract should verify that the recipient of bridged TITN tokens corresponds to the original sender on the source chain.

One proposed implementation is:

```solidity
function _credit(
    address _to,
    uint256 _amountLD,
    uint32 /*_srcEid*/
) internal virtual override returns (uint256 amountReceivedLD) {
    require(
        _to == msg.sender,
        "Bridging to another user is not allowed"
    );

    if (_to == address(0x0)) _to = address(0xdead);

    _mint(_to, _amountLD);

    if (!isBridgedTokenHolder[_to]) {
        isBridgedTokenHolder[_to] = true;
    }

    return _amountLD;
}
```

This is an illustrative mitigation; the original source-chain sender must be authenticated through the LayerZero message context. Comparing `_to` directly with `msg.sender` inside the destination receiver is not sufficient because `msg.sender` will ordinarily be the LayerZero endpoint or calling contract, not the original bridge sender.

The implementation should therefore validate the authenticated source sender encoded in the cross-chain message against the intended destination recipient.

This ensures that users can only bridge TITN to themselves, preventing cross-chain bridging from becoming an alternative mechanism for transferring tokens to other users.

---

## Researcher

**0xSlowbug**

Smart Contract Security Researcher

[GitHub](https://github.com/0xSlowbug) · [Audit Portfolio](https://github.com/0xSlowbug/audit-portfolio)
