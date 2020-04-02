# Margin Trading Protocol: Internal Functions

The Margin Trading Protocol uses a lot of internal helper functions. Understanding those will be beneficial in understanding the protocol itself.

## Helper computation functions

### Accumulated Swap Rates
`_getAccumulatedSwapRateOfPosition(Position p) returns (uint256) `: A swap rate defined the fee for holding the debit on a daily basis. For technical reasons we cannot change the swap rate once a position has been opened, so once a position is open, the swap rate will be fixed. But this allows us to compute the accumulated swap rates easily as `accSwapRate = swapRate * daysSincePositionIsOpen` where the days since opened are counted only for fully passed 24 hours.

### Remove Position From Lists
`_removePositionFromLists(Position p)`: Positions are stored per ID, per pool and per trader. The mapping for pools and the mapping for traders just contain an array of all positions which means once a position is removed, it has to be deleted from both lists.

### Unrealized PL and Market Price
`_getUnrealizedPlAndMarketPriceOfPosition(Position p, uint256 price) returns (int256, Percentage)`: The unrealized profit-loss of a position represents the occured profits or losses from a position after it has been opened and the market prices have changed.  The function can be passed a max/min price which is useful when opening a new position to ensure paying roughly the expected price. It returns the unrealized PL of the position along with the current market price.

## Trader functions

### Unrealized PL
`_getUnrealizedPlOfTrader(address pool, address trader) returns (int256)`: Returns the sum of all the unrealized PL of all the positions from the given trader in the given pool, see section above for details on the unrealized PL.

### Equity
`_getEquityOfTrader(address pool, address trader) returns (int256)`: The equity of a trader is computed as `equityOfTrader = balance + unrealizedPl - accumulatedSwapRate`. It represents the actual value a trader currently holds inside the given pool.

### Leveraged Debits
`_getLeveragedDebitsOfTrader(address pool, address trader) returns (uint256)`: Returns the sum of all the leveraged debits of all the positions from the given trader in the given pool. A leveraged debit represents the actual debit amount by a position.

### Swap Rates
`_getSwapRatesOfTrader(address pool, address trader) returns (uint256)`: Returns the sum of all the accumulated swap rates of all the positions from the given trader in the given pool, see section above for details on the accumulated swap rates.

## Price functions

### Price
`_getPrice(address baseToken, address quoteToken) returns (Percentage)`: Returns the price from the oracle for the given trading pair as percentage.

### USD Value
`_getUsdValue(address currencyToken, int256 amount) returns (int256)`: Returns the USD value of the given amount calculated as `usdValue = amount * price`.

### Bid Price
`_getBidPrice(address pool, TradingPair pair, uint256 min) returns (Percentage)`: Returns the current bid price for the given trading pair calculated as `bidPrice = price * (1 - bidSpread)`. If a min price is passed along, the transaction reverts if the current bid price is lower than `min`.

### Ask Price
`_getAskPrice(address pool, TradingPair pair, uint256 max) returns (Percentage)`:  Returns the current ask price for the given trading pair calculated as `askPrice = price * (1 + askSpread)`. If a max price is passed along, the transaction reverts if the current ask price is higher than `max`.
