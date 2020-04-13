# Introduction
Margin trading pairs with leverage are implemented as smart contract, which will be made ERC-20 compliant with re-balance to achieve tokenized margin positions in future release. The Flow Margin Protocol is the control protocol for opening and closing margin positions. There can be multiple liquidity pool available for each fToken supporting corresponding margin trading pairs, and users can choose to trade with whichever liquidity pool at their own discretion. Liquidity pool can choose to opt in or out trading certain leverages.

All calculations in the protocol are based on USD. In the background every deposited USD token will be transferred into iTokens. iTokens gain interest over time. The balances mapping reflect

# Flow Margin Protocol

## Open Position
The openPosition function opens a position for a given trading pair e.g. long EURUSD with 10x leverage, transfers user's amount into collateral. The exchange rate is the ask price from the given pool. All collaterals are converted to iToken to be managed under the money market to earn interest.

Trader must approve `TRADER_MARGIN_CALL_FEE + TRADER_LIQUIDATION_FEE` to be paid as fees for the first opening of a position.

Full details can be seen at [FlowMarginProtocol.openPosition](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/generated-docs/docs/impls/FlowMarginProtocol.md#function-openpositioncontract-liquiditypoolinterface-_pool-contract-flowtoken-_base-contract-flowtoken-_quote-int256-_leverage-uint256-_leveragedheld-uint256-_price).

## Close Position
The closePosition function closes a given position. The owner of the position can close it at any point in time. The amount exchanged back would return to the owner, and the additional collaterals would return to the pool. The exchange rate is the bid price from the given pool.

Full details can be seen at [FlowMarginProtocol.closePosition](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/generated-docs/docs/impls/FlowMarginProtocol.md#function-closepositionuint256-_positionid-uint256-_price).

## deposit
The deposit function can be used by traders to deposit new funds for a given margin liquidity pool. The amount provided represents the USD value.

Full details can be seen at [FlowMarginProtocol.deposit](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/generated-docs/docs/impls/FlowMarginProtocol.md#function-depositcontract-liquiditypoolinterface-_pool-uint256-_basetokenamount).

## withdraw
The withdraw function can be used by traders to withdraw funds from a given margin liquidity pool. The amount provided represents the USD value.

Full details can be seen at [FlowMarginProtocol.withdraw](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/generated-docs/docs/impls/FlowMarginProtocol.md#function-closepositionuint256-_positionid-uint256-_price).

## Get Free Margin
The function returns the free margin of a trader in a given margin liquidity pool. The free margin is calculated as `freeMargin = equityOfTrader - marginHeld` and represents the amount the trader can use to open new positions or to withdraw.

Full details can be seen at [FlowMarginProtocol.getFreeMargin](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/generated-docs/docs/impls/FlowMarginProtocol.md#function-getfreemargincontract-liquiditypoolinterface-_pool-address-_trader--uint256).

## Get Margin Held
The function returns the margin held of a trader in a given margin liquidity pool. The margin held represents the sum of all margin held of a given trader.

Full details can be seen at [FlowMarginProtocol.getMarginHeld](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/generated-docs/docs/impls/FlowMarginProtocol.md#function-getmarginheldcontract-liquiditypoolinterface-_pool-address-_trader--uint256).

## Public state variables
### balances
`(pool,trader) => int256`: Represents the trader balance in iToken. The balance does not include the unrealized PL.

### traderHasPaidFees
`(pool,trader) => bool`: Represents if a trader has paid the fees for potential margin calls and liquidations.

### traderIsMarginCalled
`(pool,trader) => bool`: Represents if a trader has been margin called.

### poolIsMarginCalled
`pool => bool`: Represents if a pool has been margin called.

### poolHasPaidFees
`pool => bool`: Represents if a pool has paid the fees for potential margin calls and liquidations.

### isVerifiedPool
`pool => bool`: Represents if a pool is verified by the owner.

### tradingPairWhitelist
`(baseToken,quoteToken) => bool`: Represents if a trading pair has been whitelisted.