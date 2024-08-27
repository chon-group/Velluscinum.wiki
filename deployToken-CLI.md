|[Velluscinum-CLI](Velluscinum-CLI)|[Wiki](Home)|
|-------------------------| ----------------|

# deployToken

Deploys a Token in the BigChainBD Network.

## DESCRIPTION

```bash
velluscinum deployToken <server> <privateKeyFile> <publicKeyFile> <assetFile> <amount>
```
|Parameters|Description|
|-|-|
|`<server>`|The URL _(e.g.,"http://testchain.chon.group:9984")_ of a bigchainDB Server.|
|`<privateKeyFile>`| A ECDSA private key file of a wallet. _See the [__buildWallet__](buildWallet-CLI) command_.|
|`<publicKeyFile>`| A ECDSA public key file of a wallet. _See the [__buildWallet__](buildWallet-CLI) command_.|
|`<assetFile>`| An ASSET file. _See the [__buildAsset__](buildAsset-CLI) command_.|
|`<amount>`| The parts of the Token (_maximum value is 9×10<sup>18</sup>_).|


## EXAMPLE

```bash
velluscinum deployToken "http://testchain.chon.group:9984" bob.privateKey bob.publicKey bobCoin.asset 10000
```

![](.imgs/CLI/deployToken.png)

