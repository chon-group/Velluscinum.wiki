|[Velluscinum for Jason](Velluscinum-Jason)|[Wiki](Home)|
|-------------------------| ----------------|

# Velluscinum for Jason

|![](.imgs/JASON/vellusInJason.png)|
|:-:|
|Velluscinum for Jason is a middlware that allows cognitive agents to manipulate the [BigchainDB](https://github.com/bigchaindb/bigchaindb), the blockchain database.|
 

## How to import?
Incluide the [latest velluscinum.jar](https://github.com/chon-group/Velluscinum/releases/latest) into the lib folder of your Jason Project.

![](.imgs/JASON/importing.png)


## The Internal Actions provided by the Velluscinum
|__Internal Action__|__Description__|
|:--|---|
|[buildWallet](buildWallet-Internal-Action)| Generates a digital wallet and returns a belief.|
|[loadWallet](loadWallet-Internal-Action)| Loads (or creates if not exists) the agent's key pair into the project folder, that represents a digital wallet, and returns a belief.|
|[storeWallet](storeWallet-Internal-Action)| Persists a belief that represents the agent's digital wallet as a key pair into the project folder.|
|||
|[tokenBalance](tokenBalance-Internal-Action)| Check _units_ of a specific token into a wallet and return a belief.|
|||
|[deployNFT](deployNFT-Internal-Action)| Registers an asset and returns a belief.|
|[transferNFT](transferNFT-Internal-Action)| Transfers a Non-Fungible-Token and returns a belief.|
|||
|[deployToken](deployToken-Internal-Action)| Creates _n_ units from an asset and returns a belief.|
|[transferToken](transferToken-Internal-Action)| Transfer V units of C and returns +b(T);|
|.velluscinum.stampTransaction(S,P,Q,T)| Stamps a transaction (T);|


### Where:
- ___b___ is a belief that represents a result of an operation in DLT;
- ___w___ is a belief that represents an agent's wallet;
- ___q___ is a belief that represents the balance of C in the agent's wallet.
- ___A___ is a literal that represents a indivisible asset;
- ___C___ is a literal that represents a divisible asset;
- ___P___ e Q are literals that represent the agent's key pair;
- ___R___ is a literal that represents the public key of a recipient agent;
- ___S___ is a literal that represents the address of a DLT node;
- ___T___ is a literal that represents a transaction performed in the DTL;
- ___V___ is a literal that represents the number of parts of a C;
- ___I___ is a key-value array that represents the immutable data of an asset;
- ___M___ is a key-value array representing asset or transaction metadata;

## EXAMPLES
- [Hello Velluscinum with Jason](Velluscinum-Jason-Hello)