# 3Jane – Security Review

## Protocol Overview

3Jane is a DeFi lending protocol built around SUSD3, enabling users to supply assets, borrow against collateral, and manage lending positions.

## Audit Details

| Field | Details |
|---|---|
| Protocol | 3Jane |
| Audit Type | Competitive Audit |
| Platform | Sherlock |
| Audit Period | October 2025 |
| Severity | Medium |
| Finding | M-7 |
| Status | Judging issue |
| Source | [Sherlock Issue #131](https://github.com/sherlock-audit/2025-10-3jane-judging/issues/131) |

---

## Findings

### [M-7] Market Underestimates Total Available Liquidity, Leading to Multiple Issues

**Severity:** Medium

**Finding Source:** [Sherlock Judging Issue #131](https://github.com/sherlock-audit/2025-10-3jane-judging/issues/131)

#### Summary

When a borrower's debt is marked down, the corresponding markdown amount is removed from `totalSupplyAssets`, causing the market and its integrations to underestimate the actual available liquidity.

This results in an incorrect calculation of available assets across multiple contracts, including Morpho's withdrawal and borrowing functions and USD3's `getMarketLiquidity()` function.

Consequently, the protocol may report insufficient liquidity even when funds are available, unnecessarily restricting withdrawals and borrowing or causing critical operations to revert.

#### Root Cause

The protocol incorrectly uses `totalSupplyAssets` to calculate available market liquidity after borrower debt markdowns.

When a borrower's debt is marked down, the markdown amount is deducted from `totalSupplyAssets`, even though the underlying supplied assets have not actually left the market.

As a result, the calculation:

`totalSupplyAssets - totalBorrowAssets`

underestimates the actual available liquidity.

This incorrect accounting propagates across integrations that depend on the reported market liquidity.

#### Internal Preconditions

None.

#### External Preconditions

None.

#### Attack Path

Assume the market initially has:

- `totalSupplyAssets = 100`
- `totalBorrowAssets = 95`

**Scenario 1: Borrower's debt is marked down by 10**

1. A borrower's outstanding debt is marked down by 10.
2. `totalSupplyAssets` is reduced from 100 to 90.
3. `totalBorrowAssets` remains 95.

The protocol calculates:

`90 - 95 = -5`

Since the calculation involves unsigned integers, the operation reverts due to underflow.

However, the actual available liquidity remains:

`100 - 95 = 5`

The market incorrectly reports insufficient liquidity despite having 5 units of available assets.

**Scenario 2: Borrower's debt is marked down by 3**

1. A borrower's outstanding debt is marked down by 3.
2. `totalSupplyAssets` decreases from 100 to 97.
3. `totalBorrowAssets` remains 95.

The protocol calculates:

`97 - 95 = 2`

However, the actual available liquidity is still:

`100 - 95 = 5`

The market therefore underestimates available liquidity by 3 units.

#### Impact

The incorrect liquidity calculation can cause multiple issues across the protocol:

1. **Withdrawal failures:** Users may be unable to withdraw funds that are actually available.
2. **ERC-4626 compliance violations:** `maxRedeem()` and `maxWithdraw()` may report incorrect limits or cause withdrawals to revert, despite ERC-4626 requiring these maximum functions not to revert under normal conditions.
3. **Borrowing restrictions:** Borrowing may be unnecessarily limited because the protocol incorrectly reports insufficient liquidity.
4. **Denial of Service:** Core SUSD3 functionalities, including deposits and withdrawals, may become unavailable or unnecessarily restricted due to incorrect liquidity calculations.

#### Proof of Concept

No standalone PoC provided.

#### Mitigation

Separate the accounting of actual supplied assets from markdown adjustments to borrower debt.

Ensure that markdown operations do not incorrectly reduce the amount of assets available for withdrawal.

Liquidity calculations across Morpho and USD3 should consistently reflect the actual available assets, accounting for legitimate changes in supply and borrowing without treating debt markdowns as physical asset outflows.

---

## References

- [Sherlock Judging Issue #131](https://github.com/sherlock-audit/2025-10-3jane-judging/issues/131)

---

## Researcher

**0xSlowbug**

Smart Contract Security Researcher

[GitHub](https://github.com/0xSlowbug) · [Audit Portfolio](https://github.com/0xSlowbug/audit-portfolio)
