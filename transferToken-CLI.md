|[Velluscinum-CLI](Velluscinum-CLI)|[Wiki](Home)|
|-------------------------| ----------------|

# transferToken

Transfer parts of a Token in the BigChainDB Network

## DESCRIPTION

```bash
velluscinum tranferToken <server> <privateKeyFile> <publicKeyFile> <assetID> <destinationWallet> <amount>
```
|Parameters|Description|
|-|-|
|`<server>`|The URL _(e.g.,"http://testchain.chon.group:9984")_ of a bigchainDB Server.|
|`<privateKeyFile>`| A ECDSA private key file of a wallet. _See the [__buildWallet__](buildWallet-CLI) command_.|
|`<publicKeyFile>`| A ECDSA public key file of a wallet. _See the [__buildWallet__](buildWallet-CLI) command_.|
|`<assetID>`|The ID of an Asset in the BigChainDB Network that wants to transfer to another wallet (e.g.,_"095ee8b3a...132988bd67d"_). _See the [__deployToken__](deployToken-CLI.md) command_.|
|`<destinationWallet>`|A ECDSA public key file of a destination wallet. _See the [__buildWallet__](buildWallet-CLI) command_.|
|`<amount>`|The number of the parts token that will transfer (_maximum value is 9×10<sup>18</sup>_).|


## EXAMPLE

```bash
velluscinum transferToken "http://testchain.chon.group:9984" bob.privateKey bob.publicKey ce0df8bf4ef351c358b7122dc431b905279fd871d6ff1c3aa170958018dfb75d alice.publicKey 50
```

![](.imgs/CLI/tranferToken.png)

