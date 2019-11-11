# Introduction
This wiki guide is aimed for developers, if you can't find what you are looking for here, please [email us](hello@laminar.one) or DM us on Twitter [@LaminarProtocol](https://twitter.com/LaminarProtocol), we look forward to helping you build on top of the Laminar Flow protocols. We appreciate all your questions to help us improve.

# Deployed Networks

We will continue to develop and improve the protocols, and new contracts would be deployed as we progress. You can always find [the latest deployment here](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/artifacts/deployment.json).

## Kovan
| Contracts           | Address                                      |        ABI      |      
| ------------------- | -------------------------------------------- | --------------- |
| fEUR (Flow Token)                | [0x99D46D56b4f17BeFbE95673161aBDa45a0c29bf8](https://kovan.etherscan.io/address/0x99D46D56b4f17BeFbE95673161aBDa45a0c29bf8) | [JSON](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/artifacts/abi/FlowToken.json) |
| fJPY (Flow Token)               | [0xEAc94CCD74EFa1ED1578fF8276A96066b788c3A7](https://kovan.etherscan.io/address/0xEAc94CCD74EFa1ED1578fF8276A96066b788c3A7) | [JSON](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/artifacts/abi/FlowToken.json) |
| fXAU (Flow Token)               | [0xeD476b30f8296626051A3b5d5fA2A83CdC2B36eD](https://kovan.etherscan.io/address/0xeD476b30f8296626051A3b5d5fA2A83CdC2B36eD) | [JSON](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/artifacts/abi/FlowToken.json) |
| fAAPL (Flow Token)               | [0x9A442a19b2168CdBED51BD3dbDECe1e9FA5E6d7E](https://kovan.etherscan.io/address/0x9A442a19b2168CdBED51BD3dbDECe1e9FA5E6d7E) | [JSON](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/artifacts/abi/FlowToken.json) |
| l10USDEUR as Long 10x EURUSD (MarginTradingPair)       | [0xf2E9Cdf8E75870bf8D804d0DF03f1D524aa9978E](https://kovan.etherscan.io/address/0xf2E9Cdf8E75870bf8D804d0DF03f1D524aa9978E) | [JSON](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/artifacts/abi/MarginTradingPair.json) |
| s10USDEUR as Short 10x EURUSD (MarginTradingPair)       | [0x3934dc02b0AB5F1fcEe6d0a4C64D3a50EC8e6B3F](https://kovan.etherscan.io/address/0x3934dc02b0AB5F1fcEe6d0a4C64D3a50EC8e6B3F) | [JSON](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/artifacts/abi/MarginTradingPair.json) | 
| l20USDJPY as Long 20x JPYUSD  (MarginTradingPair)       | [0x125b050ba02790181B6424CF7B65c80E1ec8D1f1](https://kovan.etherscan.io/address/0x125b050ba02790181B6424CF7B65c80E1ec8D1f1) | [JSON](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/artifacts/abi/MarginTradingPair.json) |
| s20USDJPY as Short 20x JPYUSD  (MarginTradingPair)       | [0xbC6195AdA20Db07CeB55d7E853AbB876B4D0AFe2](https://kovan.etherscan.io/address/0xbC6195AdA20Db07CeB55d7E853AbB876B4D0AFe2) | [JSON](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/artifacts/abi/MarginTradingPair.json) |
| l20USDXAU as Long 20x USD Gold  (MarginTradingPair)       | [0x9e7223dC81D532FbA103b9D62c4f0946592B408B](https://kovan.etherscan.io/address/0x9e7223dC81D532FbA103b9D62c4f0946592B408B) | [JSON](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/artifacts/abi/MarginTradingPair.json) |
| s20USDXAU as Short 20x USD Gold  (MarginTradingPair)       | [0x2C3F4d7bdB4b14b4840F65fFAc5aaDb9cff51628](https://kovan.etherscan.io/address/0x2C3F4d7bdB4b14b4840F65fFAc5aaDb9cff51628) | [JSON](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/artifacts/abi/MarginTradingPair.json) |
| l5USDAPPL as Long 5x USD Apple Stock  (MarginTradingPair)       | [0x67891828e4406b84e81e9B0af35Ea2A1a411D7bF](https://kovan.etherscan.io/address/0x67891828e4406b84e81e9B0af35Ea2A1a411D7bF) | [JSON](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/artifacts/abi/MarginTradingPair.json) |
| s5USDAPPL as Short 5x USD Apple Stock  (MarginTradingPair)       | [0xb390CD29EA45066E06623480D1b235f50E6618c8](https://kovan.etherscan.io/address/0xb390CD29EA45066E06623480D1b235f50E6618c8) | [JSON](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/artifacts/abi/MarginTradingPair.json) |
| Flow Synthetic Asset Protocol | [0x117A85ebadBd933b576c6c2cfc6B160E380BC13d](https://kovan.etherscan.io/address/0x117A85ebadBd933b576c6c2cfc6B160E380BC13d) | [JSON](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/artifacts/abi/FlowProtocol.json) |
| Flow Margin Protocol        | [0x813fE903Ff23481F078fe9784d41a54E2F689f9B](https://kovan.etherscan.io/address/0x813fE903Ff23481F078fe9784d41a54E2F689f9B) | [JSON](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/artifacts/abi/FlowMarginProtocol.json) |
| Liquidity Pool  1    | [0x8b205c597602ebf442857D4714d996B343fFa20c](https://kovan.etherscan.io/address/0x8b205c597602ebf442857D4714d996B343fFa20c) | [JSON](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/artifacts/abi/LiquidityPoolInterface.json) |
| Liquidity Pool  2    | [0x6582204488d330ffAf464592179936EA1E8A3c1f](https://kovan.etherscan.io/address/0x6582204488d330ffAf464592179936EA1E8A3c1f) | [JSON](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/artifacts/abi/LiquidityPoolInterface.json) |
| Price Oracle        | [0x0629674131B06d9e6ea39E7B548E471081702EdF](https://kovan.etherscan.io/address/0x0629674131B06d9e6ea39E7B548E471081702EdF) | [JSON](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/artifacts/abi/SimplePriceOracle.json) |
| Money Market        | [0xd14C27C500f10038821bDf5cEE32314bFc41F60B](https://kovan.etherscan.io/address/0xd14C27C500f10038821bDf5cEE32314bFc41F60B) | [JSON](https://github.com/laminar-protocol/flow-protocol-ethereum/blob/master/artifacts/abi/MoneyMarket.json) |
| iUSD (iToken)       | [0xC33826CB3E21a4916B5Aa8cD3bB1e7cEc3588e1C](https://kovan.etherscan.io/address/0xC33826CB3E21a4916B5Aa8cD3bB1e7cEc3588e1C) |  |

| Dependent Contracts           | Address                                      |
| ------------------- | -------------------------------------------- | 
| DAI                 | [0xbF7A7169562078c96f0eC1A8aFD6aE50f12e5A99](https://kovan.etherscan.io/address/0xbF7A7169562078c96f0eC1A8aFD6aE50f12e5A99) | 
| cDAI                | [0x0a1e4d0b5c71b955c0a5993023fc48ba6e380496](https://kovan.etherscan.io/address/0x0a1e4d0b5c71b955c0a5993023fc48ba6e380496) |

## Gas Estimates
While gas costs of the protocol function calls may fluctuate based on network usage and cost of external calls could be arbitrary, we provide the ballpark estimates per below as guideline.

[TODO]

| Function                 | Estimate                                     |      
| ------------------------ | -------------------------------------------- | 
| Mint fToken              |                                              | 
| Redeem fToken            |                                              | 
| Liquidate                |                                              | 
| Deposit fToken           |                                              | 
| Withdraw fToken          |                                              | 
| Open margin position     |                                              | 
| Close margin position    |                                              | 

