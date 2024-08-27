|[Velluscinum-CLI](Velluscinum-CLI)|[Wiki](Home)|
|-------------------------| ----------------|

# buildTransfer

Generates a file with Metadata about the TRANSFER of an ASSET.

## DESCRIPTION

```bash
velluscinum buildTransfer <filename> <transfer:Information>
```
|Parameters|Description|
|-|-|
|`<filename>`|The name of the file that will storage the TRANSFER data.|
|`<transfer:Information>`| A colon and semicolon separated String _("key0:value0;key1:value1;...;keyN:valueN")_ from Metadata Information about the TRANFER.|


## EXAMPLE

```bash
velluscinum buildTransfer sale "value_eur:27500000;newOwner:Alice"
```

![](.imgs/CLI/buildTransfer.png)
