|[Velluscinum-CLI](Velluscinum-CLI)|[Wiki](Home)|
|-------------------------| ----------------|

# deployNFT

Deploys a Non-Fungible-Token in the BigChainBD Network.

## DESCRIPTION

```bash
velluscinum deployNFT <server> <privateKeyFile> <publicKeyFile> <assetFile>
```
|Parameters|Description|
|-|-|
|`<server>`|The URL _(e.g.,"http://testchain.chon.group:9984")_ of a bigchainDB Server.|
|`<privateKeyFile>`| A ECDSA private key file of a wallet. See the [__buildWallet__](buildWallet-CLI) command.|
|`<publicKeyFile>`| A ECDSA public key file of a wallet. See the [__buildWallet__](buildWallet-CLI) command.|
|`<assetFile>`| An ASSET file. See the [__buildAsset__](buildAsset-CLI) command.|


## EXAMPLE

```bash
velluscinum deployNFT "http://testchain.chon.group:9984" bob.privateKey bob.publicKey pieceOfArt.asset
```

![](.imgs/CLI/deployNFT.png)

