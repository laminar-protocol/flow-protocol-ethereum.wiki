# Introduction
Margin trading pairs with leverage are implemented as smart contract, which will be made ERC-20 compliant with re-balance to achieve tokenized margin positions in future release. The Flow Margin Protocol is the control protocol for opening and closing margin positions. There can be multiple liquidity pool available for each fToken supporting corresponding margin trading pairs, and users can choose to trade with whichever liquidity pool at their own discretion. Liquidity pool can choose to opt in or out trading certain leverages.

# Flow Margin Protocol

## Open Position
The openPosition function opens a position for a given trading pair e.g. long EURUSD with 10x leverage, transfers user's amount into collateral, and transfers an equivalent amount from chosen liquidity pool as the additional collateral. The exchange rate is the ask price from the given pool. A liquidation fee is set aside by both parties as reward to liquidators in a situation of margin call. All collaterals are converted to iToken to be managed under the money market to earn interest. 

```
function openPosition(MarginTradingPair pair, LiquidityPoolInterface pool, uint baseTokenAmount) returns (uint)
```
- `pair`: the account for a margin trading pair, e.g. l10EURUSD as long 10x EURUSD
- `pool`: the account for a liquidity pool
- `baseTokenAmount`: liquidation fee + amount to open position
- `return`: position id, which is used to query and close the position

## Close Position
The closePosition function closes a given position. The owner of the position can close it at any point in time. The amount exchanged back would return to the owner, and the additional collaterals would return to the pool. The exchange rate is the bid price from the given pool.

If a position is liquidated, that is when one party (either the trader or the liquidity pool) has lost the full of its collateralized margin, then *anyone* can come in and close the position with a reward - the `Liquidation Fee`. 

If a position is `unsafe` but not yet liquidated, that is when the liquidity pool lost more than the `Safe Margin`, then it can voluntarily close the position to stop loss. 

```
function closePosition(MarginTradingPair pair, uint positionId)
```
- `pair`: the account for a margin trading pair, e.g. s20JPYUSD as short 20x JPYUSD
- `positionId`: the positionId returned when opening a position, as a unique identifier of a position for a given pair

# Margin Trading Pair

## Safe Margin Percentage
The safeMarginPercent defines the maximum margin can be lost by liquidity pool before it can voluntarily close the position to stop lost. For example, if the safeMarginPercent is 80 as 80%, when the liquidity pool has lost more than 80% of its original margin, then it can choose to close the position. 
```
Percentage.Percent public safeMarginPercent
```

## Liquidation Fee
The liquidationFee is the amount collected when a position is opened from both the user and the pool. For example, if liquidationFee is 5 as 5 DAI, then 5 DAI is collected from the user, and 5 DAI is collected from the pool, which will later be used as liquidation reward if needed. 
```
uint public liquidationFee
```