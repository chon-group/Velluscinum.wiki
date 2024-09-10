|[Velluscinum-CLI](Velluscinum-CLI)|[Wiki](Home)|
|-------------------------| ----------------|

# walletBalance

Lists the content of a Wallet.

## DESCRIPTION

```bash
velluscinum walletBalance <server> <privateKeyFile> <publicKeyFile>
```

|Parameters|Description|
|-|-|
|`<server>`|The URL _(e.g.,"http://testchain.chon.group:9984")_ of a bigchainDB Server.|
|`<privateKeyFile>`| A ECDSA private key file of a wallet. _See the [__buildWallet__](buildWallet-CLI) command_.|
|`<publicKeyFile>`| A ECDSA public key file of a wallet. _See the [__buildWallet__](buildWallet-CLI) command_.|

## EXAMPLE

```bash
velluscinum walletBalance http://testchain.chon.group:9984 bob.privateKey bob.publicKey
```

![](.imgs/CLI/walletBalance.png)


