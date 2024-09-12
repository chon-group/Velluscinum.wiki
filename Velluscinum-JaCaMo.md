|[Velluscinum for JaCaMo](Velluscinum-JaCaMo)|[Wiki](Home)|
|-------------------------| ----------------|

# Velluscinum for JaCaMo

|![](.imgs/JACAMO/JaCaMo.png)|
|:-:|
|Velluscinum for JaCaMo is a middlware that allows cognitive agents to manipulate the [BigchainDB](https://github.com/bigchaindb/bigchaindb), the blockchain database.|
 

## How to import?
Include de latest Velluscinum JaCaMo Package into the .JCM project file.

![](.imgs/JACAMO/importing.png)


## The Internal Actions provided by the Velluscinum
|__Internal Action__|__Description__|
|:--|---|
|[buildWallet](buildWallet-Internal-Action)| Generates a digital wallet and returns a belief.|
|[loadWallet](loadWallet-Internal-Action)| Loads (or creates if not exists) the agent's key pair into the project folder, that represents a digital wallet, and returns a belief.|
|[storeWallet](storeWallet-Internal-Action)| Persists a belief that represents the agent's digital wallet as a key pair into the project folder.|
|[walletContent](walletContent-Internal-Action)|Retrieves the content of a Wallet and return a belief with a list of assets.|
|||
|[tokenBalance](tokenBalance-Internal-Action)| Check _units_ of a specific token into a wallet and return a belief.|
|[tokenInfo](tokenInfo-Internal-Action)|Retrieves the content of a Token and return a belief with a list inside.|
|||
|[deployNFT](deployNFT-Internal-Action)| Registers an asset and returns a belief.|
|[transferNFT](transferNFT-Internal-Action)| Transfers a Non-Fungible-Token and returns a belief.|
|||
|[deployToken](deployToken-Internal-Action)| Creates _n_ units from an asset and returns a belief.|
|[transferToken](transferToken-Internal-Action)| Transfer V units of C and returns +b(T);|
|||
|[stampTransaction](stampTransaction-Internal-Action)| Stamps a transaction.|


## EXAMPLES
- [Hello Velluscinum with JaCaMo](Velluscinum-JaCaMo-Hello)
- [Chef and Glutton with JaCamo](Velluscinum-JaCaMo-Chef-and-Glutton)