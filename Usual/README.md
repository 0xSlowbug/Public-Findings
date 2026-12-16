# Usual Protocol – Security Review

## Protocol Overview

**Usual Protocol** is a decentralized finance protocol that introduces ETH0, an ETH-pegged synthetic token fully collateralized by wrapped staked ETH (wstETH).

The ETH0 Beta adapts Usual Protocol's existing architecture, originally designed for USD0 and backed by real-world asset (RWA) tokens, to an ETH-denominated collateral model. It introduces wstETH as the first collateral token, with ETH0 maintaining a 1:1 peg to ETH through controlled minting, redemption, and oracle mechanisms.

## Audit Details

| Field | Details |
|---|---|
| Protocol | Usual Protocol |
| Repository | [usual-dao/eth0-protocol](https://github.com/usual-dao/eth0-protocol) |
| Audit Type | Competitive Audit |
| Platform | Sherlock |
| Audited Commit | `8e7005f055f892827f91a1847e9497dd69c453c6` |
| Final Commit | `8e7005f055f892827f91a1847e9497dd69c453c6` |

### Scope

The review covered the following contracts and interfaces:

- `src/TokenMapping.sol`
- `src/constants.sol`
- `src/daoCollateral/DaoCollateral.sol`
- `src/errors.sol`
- `src/interfaces/IDaoCollateral.sol`
- `src/interfaces/IWstETH.sol`
- `src/interfaces/oracles/AggregatorV3Interface.sol`
- `src/interfaces/oracles/IAggregator.sol`
- `src/interfaces/oracles/IDataPublisher.sol`
- `src/interfaces/oracles/IOracle.sol`
- `src/interfaces/registry/IRegistryAccess.sol`
- `src/interfaces/registry/IRegistryContract.sol`
- `src/interfaces/token/IEth0.sol`
- `src/interfaces/tokenManager/ITokenMapping.sol`
- `src/oracles/AbstractOracle.sol`
- `src/oracles/ClassicalOracle.sol`
- `src/oracles/LidoWstEthOracle.sol`
- `src/registry/RegistryAccess.sol`
- `src/registry/RegistryContract.sol`
- `src/token/Eth0.sol`
- `src/utils/CheckAccessControl.sol`
- `src/utils/normalize.sol`

---

## Findings

### [M-1] Lack of On-Chain Deviation Check for LST Can Lead to Loss of Assets

**Severity:** Medium  
**Status:** Acknowledged – Not Fixed  
**Finding Source:** [Sherlock Issue #179](https://github.com/sherlock-audit/2025-05-usual-eth0-judging/issues/179)

**Found by:** 0xSlowbug et all.

#### Summary

The protocol lacks an on-chain mechanism to detect abnormal price deviations between the exchange rate reported by an LST's underlying protocol and its actual market price.

Consequently, during adverse events such as mass validator slashing, the protocol may continue valuing collateral at an outdated exchange rate. This allows malicious users to exploit the price discrepancy to obtain more ETH0 than their collateral is actually worth, potentially draining assets from the protocol.

#### Root Cause

The protocol relies on Lido's `stEthPerToken()` exchange rate to determine the value of wstETH collateral.

However, this exchange rate does not necessarily reflect real-time market conditions. Lido's oracle updates its exchange rate periodically, meaning that significant adverse events can cause the market price of wstETH to diverge substantially from the reported exchange rate.

The existing depeg mechanism cannot address this problem because LSTs are not stablecoins. Unlike assets designed to maintain a fixed 1:1 peg, the value of wstETH relative to ETH naturally increases over time as staking rewards accrue.

Therefore, the `isStablecoin` parameter must remain disabled for LST collateral, leaving no effective on-chain deviation check to detect abnormal discrepancies between the reported exchange rate and market price.

#### Internal Preconditions

- The protocol supports LST collateral such as wstETH.
- The collateral valuation relies on Lido's `stEthPerToken()` exchange rate.
- No on-chain mechanism validates abnormal deviations between the reported exchange rate and the market price.

#### External Preconditions

- A significant adverse event, such as mass validator slashing, causes the market price of wstETH to fall.
- Lido's exchange rate oracle has not yet updated to reflect the reduced value.
- The market price and reported exchange rate diverge significantly.

#### Attack Path

1. Assume the protocol supports two LSTs: wstETH and rETH.
2. Under normal conditions, both assets are valued at 1.2 ETH.
3. A major slashing event affects Lido validators, causing the market price of wstETH to drop significantly.
4. The market now values 1 wstETH at 0.5 ETH, while Lido's exchange rate oracle continues reporting 1.2 ETH.
5. An attacker purchases 100 wstETH from the market for 50 ETH.
6. The attacker deposits the 100 wstETH into `DaoCollateral` and receives 120 ETH0 based on the outdated exchange rate.
7. The attacker redeems the 120 ETH0 for 120 ETH worth of another supported LST, such as rETH.
8. The attacker effectively obtains 120 ETH worth of collateral for an initial expenditure of 50 ETH.

**Attacker's potential profit:**

| Description | Value |
|---|---:|
| Cost of 100 wstETH | 50 ETH |
| ETH0 received | 120 ETH0 |
| Redemption value | 120 ETH |
| Potential profit | **70 ETH** |

The attacker can bundle the deposit and redemption operations into a single transaction, using transaction ordering strategies and potentially flash liquidity to execute the exploit before an off-chain monitoring system can pause the collateral contract.

This effectively turns the protocol into an exit-liquidity venue during an adverse event affecting a supported LST.

#### Impact

**Loss of protocol assets.**

An attacker can exploit the discrepancy between an LST's reported exchange rate and its actual market price to obtain more ETH0 than the deposited collateral is worth.

By redeeming the overvalued ETH0 for other supported collateral, the attacker transfers the resulting loss to the protocol and its remaining collateral holders.

#### Proof of Concept

No standalone PoC was provided.

#### Mitigation

Implement an on-chain deviation validation mechanism for LST collateral to detect abnormal discrepancies between reported exchange rates and expected or market prices.

Relying exclusively on off-chain monitoring bots to detect anomalies and submit pause transactions is insufficient. Attackers may front-run or execute their transactions before the pause transaction is included on-chain.

Two possible approaches include:

**Solution 1 – Cross-check Against Market Price**

Introduce a deviation check that compares the exchange rate returned by Lido's wstETH contract against an independent market-price oracle, such as a Chainlink feed.

If the deviation exceeds a predefined threshold, the protocol should automatically revert the affected transaction or trigger an appropriate protective mechanism.

For example:

- Lido's exchange rate reports 1 wstETH = 1.2 ETH.
- Chainlink's market-price feed reports 1 wstETH = 0.5 ETH.
- The deviation check detects the abnormal discrepancy.
- The protocol rejects the transaction until the discrepancy is resolved.

This prevents users from exploiting stale exchange rates to obtain overvalued ETH0.

**Solution 2 – Validate Against an Expected Exchange Rate**

Implement an expected exchange-rate model based on the historical rate of LST appreciation.

For example, since LSTs generally accrue staking rewards over time, their exchange rates should evolve within an expected range.

If the reported exchange rate deviates significantly from this expected range, the protocol can cap the collateral valuation or reject the transaction until the anomaly is investigated.

A similar approach is used by Aave through its LST price-ratio protections.

---

## References

- [Sherlock Judging Issue #179](https://github.com/sherlock-audit/2025-05-usual-eth0-judging/issues/179)

---

## Researcher

**0xSlowbug**

Smart Contract Security Researcher

[GitHub](https://github.com/0xSlowbug) · [Audit Portfolio](https://github.com/0xSlowbug/audit-portfolio)

