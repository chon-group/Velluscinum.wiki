|[Velluscinum-CLI](Velluscinum-CLI)|[Wiki](Home)|
|-------------------------| ----------------|

# Velluscinum Command Line Interface

|![](.imgs/CLI/velluscinum-CLI.png)|
|:-:|
|Velluscinum-CLI is command-line API to manipulate the [BigchainDB](https://github.com/bigchaindb/bigchaindb), the blockchain database.|
 

## How to install?
```console
echo "deb [trusted=yes] http://packages.chon.group/ chonos main" | sudo tee /etc/apt/sources.list.d/chonos.list
sudo apt update
sudo apt install velluscinum-cli
```

### DESCRIPTION 
|__Argument__|__Description__|
|:--|---|
|[buildWallet](buildWallet-CLI)  |Creates a pair of files with an ECDSA keyset in Base58.|
|[walletBalance](walletBalance-CLI) |Lists the content of a Wallet.|
|[showToken](showToken-CLI) |Lists the content of a Token.|
|||
|[buildAsset](buildAsset-CLI)   |Generates a file with Data and MetaData about an ASSET.|
|[deployNFT](deployNFT-CLI)    |Deploys a Non-Fungible-Token in the BigChainBD Network.|
|[deployToken](deployToken-CLI)  |Deploys a Token in the BigChainBD Network.|
|||
|[buildTransfer](buildTransfer-CLI)|Generates a file with Metadata about the TRANSFER of an ASSET.|
|[transferNFT](transferNFT-CLI)  |Transfer a Non-Fungible-Token in the BigChainDB Network.|
|[transferToken](transferToken-CLI)|Transfer parts of a Token in the BigChainDB Network.|
|[stampTransaction](stampTransaction-CLI)|Stamps a Transaction in the BigChainDB Network.|
