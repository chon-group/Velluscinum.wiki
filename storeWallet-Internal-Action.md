|[Internal Actions](Internal-Actions)|[Wiki](Home)|
|-------------------------| ----------------|

# .velluscinum.storeWallet

<sup>(_available at velluscinum >= 24.7.23_)</sup>

Persists a belief (like: ___w(P,Q)___) that represents the agent's digital wallet as a key pair into the project folder.

## DESCRIPTION

```
.velluscinum.storeWallet(w(P,Q));
```

|Parameters|Description|
|-|-|
|`w`|It's a belief that represents an agent's wallet.|
|`P`|It's a literal that represents the agent's private key.|
|`Q`|It's a literal that represents the agent's public key.|

## EXAMPLE

```bash
/* Initial beliefs and rules */
myWallet("7neiPonWcQEXBoHooxMhTVvHQFAJGDdZYF1HuPTgH5ia","C9q3KZzdBXaTyCpLUyizFXZQaPcZX3RjH8wLavRA91Lk").

/* Initial goals */
!start.

/* Plans */
+!start <- 
	?myWallet(P,Q);
	.velluscinum.storeWallet(myWallet);
.
```

![](.imgs/ACTIONS/storeWallet.png)


