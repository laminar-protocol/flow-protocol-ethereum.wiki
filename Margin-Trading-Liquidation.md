The liquidation contract handles all functions regarding liquidated traders and pools.

# External Functions

## closePositionForLiquidatedTrader

Close a position for a liquidated trader. It uses the market prices at the time of liquidation.

Full details can be seen at [MarginFlowProtocolLiquidation.closePositionForLiquidatedTrader](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/generated-docs/docs/impls/margin/MarginFlowProtocolLiquidated.md#function-closepositionforliquidatedtraderuint256-_positionid-uint256-_estimatedpoolindex-uint256-_estimatedtraderindex--int256).

## closePositionForLiquidatedPool

Close a position for a liquidated pool. It uses the market prices at the time of liquidation. A trader should close his profit positions first to get the maximum money (in case there are funds leftover).

Full details can be seen at [MarginFlowProtocolLiquidation.closePositionForLiquidatedPool](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/generated-docs/docs/impls/margin/MarginFlowProtocolLiquidated.md#function-closepositionforliquidatedpooluint256-_positionid-uint256-_estimatedpoolindex-uint256-_estimatedtraderindex).

## restoreTraderInPool

Restore a liquidated trader again after he closed all positions.

Full details can be seen at [MarginFlowProtocolLiquidation.restoreTraderInPool](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/generated-docs/docs/impls/margin/MarginFlowProtocolLiquidated.md#function-restoretraderinpoolcontract-marginliquiditypoolinterface-_pool-address-_trader).

## restoreLiquidatedPool

Restore a liquidated pool again after all positions in it are closed.

Full details can be seen at [MarginFlowProtocolLiquidation.restoreLiquidatedPool](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/generated-docs/docs/impls/margin/MarginFlowProtocolLiquidated.md#function-restoreliquidatedpoolcontract-marginliquiditypoolinterface-_pool).
