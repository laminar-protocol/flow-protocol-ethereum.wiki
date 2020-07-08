The config contract handles all functions regarding system configurations. Setting the values is only allowed for the owner.

# External Functions

## getTradingPairs

Receive a list of all currently supported trading pairs.

Full details can be seen at [MarginFlowProtocolConfig.getTradingPairs](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/generated-docs/docs/impls/margin/MarginFlowProtocolConfig.md#function-gettradingpairs--struct-marginflowprotocoltradingpair).

## getCurrentTotalSwapRateForPoolAndPair

Get the total swap rate for a pair based on the configured swap rate and the additional pool markup. The exact formula used is `total swap = swap - (abs(swap) * pool markup)`.

Full details can be seen at [MarginFlowProtocolConfig.getCurrentTotalSwapRateForPoolAndPair](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/generated-docs/docs/impls/margin/MarginFlowProtocolConfig.md#function-getcurrenttotalswaprateforpoolandpaircontract-marginliquiditypoolinterface-_pool-struct-marginflowprotocoltradingpair-_pair-enum-marginflowprotocolconfigpositiontype-_type--struct-percentagesignedpercent).

## setCurrentSwapRateForPair

Set the base swap rate for a pair. The value can be positive or negative.

Full details can be seen at [MarginFlowProtocolConfig.setCurrentSwapRateForPair](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/generated-docs/docs/impls/margin/MarginFlowProtocolConfig.md#function-setcurrentswaprateforpairaddress-_base-address-_quote-int256-_newswapratelong-int256-_newswaprateshort).

## Owner functions

### addTradingPair

The owner may add new trading pairs to the system. Only added pairs can be supported by pools.

Full details can be seen at [MarginFlowProtocolConfig.addTradingPair](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/generated-docs/docs/impls/margin/MarginFlowProtocolConfig.md#function-addtradingpairaddress-_base-address-_quote-uint256-_swapunit-int256-_swapratelong-int256-_swaprateshort).

### set(-X)

The owner may change the following configuration settings:

- `max spread`: Defines the maximally allowed spread for trading pairs.
- `max trading pair count`: Defines the maximum for total trading pairs in the protocol. The value should be low enough to ensure
- `trader margin call threshold`: Defines the threshold for traders to be margin called.
- `trader liquidation threshold`: Defines the threshold for traders to be liquidated.
- `pool ENP margin call threshold`: Defines the threshold for pools to be margin called due to the ENP being too low.
- `pool ELL margin call threshold`: Defines the threshold for pools to be margin called due to the ELL being too low.
- `pool ENP liquidation threshold`: Defines the threshold for pools to be liquidated due to the ENP being too low.
- `pool ELL liquidation threshold`: Defines the threshold for pools to be liquidated due to the ELL being too low.
