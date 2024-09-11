|[Internal Actions](Internal-Actions)|[Wiki](Home)|
|-------------------------| ----------------|

# .velluscinum.loadWallet
<sup>(_available at velluscinum >= 24.7.23_)</sup>

Loads (or creates if not exists) the agent's key pair into the project folder, that represents a digital wallet, and returns a belief like: ___w(P,Q)___.

## DESCRIPTION

```
.velluscinum.loadWallet(w);
```

|Parameters|Description|
|-|-|
|`w`|It's a belief that represents an agent's wallet.|
|`P`|It's a literal that represents the agent's private key.|
|`Q`|It's a literal that represents the agent's public key.|

## EXAMPLE

```bash
/* Initial goals */
!start.

/* Plans */
+!start <-
	.velluscinum.loadWallet(myWallet);
	.wait(myWallet(PrivateKey,PublicKey));	
	.print("This is my private key:",PrivateKey);
	.print("This is my public key:",PublicKey);
.
```

![](.imgs/ACTIONS/loadWallet.png)


