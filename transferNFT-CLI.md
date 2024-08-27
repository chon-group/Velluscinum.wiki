|[Velluscinum-CLI](Velluscinum-CLI)|[Wiki](Home)|
|-------------------------| ----------------|

# transferNFT

Transfer a Non-Fungible-Token in the BigChainDB Network

## DESCRIPTION

```bash
velluscinum transferNFT <server> <privateKeyFile> <publicKeyFile> <assetID> <tranferFile> <destinationWallet>
```
|Parameters|Description|
|-|-|
|`<server>`|The URL _(e.g.,"http://testchain.chon.group:9984")_ of a bigchainDB Server.|
|`<privateKeyFile>`| A ECDSA private key file of a wallet. _See the [__buildWallet__](buildWallet-CLI) command_.|
|`<publicKeyFile>`| A ECDSA public key file of a wallet. _See the [__buildWallet__](buildWallet-CLI) command_.|
|`<assetID>`|The ID of an Asset in the BigChainDB Network that wants to transfer to another wallet (e.g.,_"095ee8b3a...132988bd67d"_). _See the [__deployNFT__](deployNFT-CLI) command_.|
|`<transferFile>`| An ASSET file. _See the [__buildTransfer__](buildTransfer-CLI) command_.|
|`<destinationWallet>`|A ECDSA public key file of a destination wallet. _See the [__buildWallet__](buildWallet-CLI) command_.|


## EXAMPLE

```bash
velluscinum transferNFT "http://testchain.chon.group:9984" bob.privateKey bob.publicKey 003dd4cac65fbbc90938ca52053fc5bed29fff6ca2b70b27e9c1c50bf226f91b sale.transfer alice.publicKey
```

![](.imgs/CLI/tranferNFT.png)

