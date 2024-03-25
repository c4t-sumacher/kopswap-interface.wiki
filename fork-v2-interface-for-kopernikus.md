```
git remote add upstream https://github.com/Uniswap/interface.git
git fetch upstream
git checkout v2.6.4
```
## src/constants/index.ts
```
export const ROUTER_ADDRESS = '0xe2a1C98D5f3386B1F59Bb894dC5B857435e99170'

const WETH_ONLY: ChainTokenList = {

  [ChainId.KOPERNIKUS]: [WETH[ChainId.KOPERNIKUS]],
}

```
## src/constants/v1/index.ts
```
const V1_FACTORY_ADDRESSES: { [chainId in ChainId]: string } = {

  [ChainId.KOPERNIKUS]: ''
}
```
## src/constants/multicall/index.ts
```
const MULTICALL_NETWORKS: { [chainId in ChainId]: string } = {
  [ChainId.KOPERNIKUS]: '0x96B54Ea94A960f0A772F6bfa812eA1eD37949bEa'
}
```
## src/constants/lists.ts
```
https://raw.githubusercontent.com/compound-finance/token-list/master/compound.tokenlist.json
```
## src/connectors/index.ts
```
export const injected = new InjectedConnector({
  supportedChainIds: [1, 3, 4, 5, 42, 502]
})
```
## src/state/lists/hooks.ts
```
const EMPTY_LIST: TokenAddressMap = {

  [ChainId.KOPERNIKUS]: {}
}
```
## src/utils/index.ts
```
const ETHERSCAN_PREFIXES: { [chainId in ChainId]: string } = {
  1: '',
  3: 'ropsten.etherscan.io',
  4: 'rinkeby.etherscan.io',
  5: 'goerli.etherscan.io',
  42: 'kovan.etherscan.io',
  502: 'dev.suite.camino.network/explorer/c-chain'
}

export function getEtherscanLink(chainId: ChainId, data: string, type: 'transaction' | 'token' | 'address'): string {
  const prefix = `https://${ETHERSCAN_PREFIXES[chainId] || ETHERSCAN_PREFIXES[1]}`

}
```
## src/components/Header/index.tsx
```
const NETWORK_LABELS: { [chainId in ChainId]: string | null } = {

  [ChainId.KOPERNIKUS]: 'Kopernikus'
}
```

## src/*
```
find and replace '@uniswap/sdk' 'kopernikusswap-sdk' 
```

# build
```
nvm use v16
yarn
yarn remove @uniswap/sdk
yarn add kopernikusswap-sdk
yarn build
yarn start
```
# deploy GitHub pages
```
# package.json
 "scripts": {
    "deploy": "gh-pages -d build",
}
yarn add gh-pages
yarn build
yarn deploy
```
# test
```
RPC
https://kopernikus.camino.network:443/ext/bc/C/rpc
ChainID
502
```
```
WETH
0x349126A1534AB5733a6cE6cd08DA887fa241fCcA

UniswapV2Factory
0x4CCdB441667a123F2f028c1F9Ef97Af663557d00

UniswapV2Router02
0xe2a1C98D5f3386B1F59Bb894dC5B857435e99170

Multicall
0x96B54Ea94A960f0A772F6bfa812eA1eD37949bEa

UDT erc20
0xdCA7415Ccd270bD3E5D6b6325090ca86138FA769

MTK erc20
0x44DAC6F78bCb2306bdFCC1a1337c59551AB959d3
```
