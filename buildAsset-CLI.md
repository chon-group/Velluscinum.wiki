|[Velluscinum-CLI](Velluscinum-CLI)|[Wiki](Home)|
|-------------------------| ----------------|

# buildAsset

Generates a file with Data and MetaData about an ASSET.

## DESCRIPTION

```bash
velluscinum buildAsset <filename> <Immutable:Data> <Additional:Information>
```
|Parameters|Description|
|-|-|
|`<filename>`|The name of the file that will storage the ASSET.|
|`<Immutable:Data>`| A colon and semicolon separated String _("key0:value0;key1:value1;...;keyN:valueN")_ from Immutable Information about the ASSET.|
|`<Additional:Information>`| A colon and semicolon separated String _("key0:value0;key1:value1;...;keyN:valueN")_ from Metadata Information about the ASSET. This parameter is optional.|

## EXAMPLE

- Building an ASSET with additional informations

    ```bash
    velluscinum buildAsset pieceOfArt "name:Meninas;author:Diego_Velázquez;year:1656" "value_eur:25000000;owner:Bob"
    ```

    ![](.imgs/CLI/buildAsset.png)

- Building an ASSET without additional informations
    ```bash
    velluscinum buildAsset pieceOfArt "name:Meninas;author:Diego_Velázquez;year:1656" "value_eur:25000000;owner:Bob"
    ```

    ![](.imgs/CLI/buildAssetWithoutAdditional.png)
