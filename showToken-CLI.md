|[Velluscinum-CLI](Velluscinum-CLI)|[Wiki](Home)|
|-------------------------| ----------------|

# showToken

Lists the content of a Token.

## DESCRIPTION

```bash
velluscinum showToken <server> <assetID>
```

|Parameters|Description|
|-|-|
|`<server>`|The URL _(e.g.,"http://testchain.chon.group:9984")_ of a bigchainDB Server.|
|`<assetID>`|The ID of an Asset in the BigChainDB Network (e.g.,_"095ee8b3a...132988bd67d"_). _See the [__deployNFT__](deployNFT-CLI) and [__deployToken__](deployToken-CLI) command_.|

## EXAMPLE

```bash
velluscinum showToken http://testchain.chon.group:9984 e04719ec942d628f2543d3ed3ff445a5935f6937b4ba3a26608287c1feca6f6c
```

![](.imgs/CLI/showToken.png)


