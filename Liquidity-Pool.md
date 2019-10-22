# Introduction

## Liquidity Pool Interface 

### Get Ask Spread

### Get Bid Spread

### Get Additional Collateral Ratio

```
function getAdditionalCollateralRatio(address fToken) external view returns (uint);
```

## Liquidity Pool Reference Implementation

### Enable fToken

### Disable fToken

### Add Liquidity

## Add Collateral
The addCollateral function increases the collateral of given fToken for given liquidity pool. Only pool owner can perform this function.
```
function addCollateral(FlowProtocol protocol, FlowToken token, uint baseTokenAmount)
```
- `token`: the account of a fToken, e.g. address of deployed fEUR or fJPY 
- `pool`: the account of a liquidity pool chosen to add collateral to
- `flowTokenAmount`: amount of fToken to exchange 

## Withdraw Collateral
The addCollateral function withdraws the collateral of given fToken for given liquidity pool. Only pool owner would perform this function.
```
function withdrawCollateral(FlowProtocol protocol, FlowToken token)
```


