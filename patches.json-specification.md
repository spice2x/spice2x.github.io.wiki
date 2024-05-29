## What is this page?

This page is for people writing / developing patches. If you just want to know how to patch your game, see [this page](https://github.com/spice2x/spice2x.github.io/wiki/Patching-DLLs-(hex-edits)) instead.

## Format for JSON file

The JSON format is comprised of an array of patch objects, which are described as follows:

### Patch Object Properties

|Property|Type|Description|
|:-|:-|:-|
|`name`|String|Name of the patch.|
|`description`|String|Patch description which appears in the tooltip. Required, but can be blank.|
|`caution` \*\*|String|Warning about the patch which appears in a highlighted tooltip.|
|`gameCode`|String|Gamecode. For instance; `ABC` in `ABC-001-2024042700`.|
|`type`|String|See [Memory](#memory-patch-properties), [union](#union-patch-properties), and [Signature](#signature-patch-properties) patch properties.|
|`peIdentifier`\*|String|Identifier for main game module. See the [PE Identifier](#pe-identifier) section.|
|`preset`\*\*|Bool|`false` by default.|

\*Optional if the filename is `{peIdentifier}.json`.

\*\*Optional.

#### Memory Patch Properties

For `"type": "memory"`, the [patch object](#patch-object-properties) has an array `patches` of objects:

|Property|Type|Description|
|:-|:-|:-|
|`dllName`|String|Name of the module in which the patch is to be applied.|
|`offset`|Integer|Integer representation of the offset at which the patch is to be applied.|
|`dataDisabled`|String|Original data in hex.|
|`dataEnabled`|String|Patch data in hex.|

#### Union Patch Properties

For `"type": "union"`, the [patch object](#patch-object-properties) has an array `patches` of objects:

|Property|Type|Description|
|:-|:-|:-|
|`name`|String|Name of the patch option.|
|`patch`|Object|See below.|

`patch` object properties:

|Property|Type|Description|
|:-|:-|:-|
|`dllName`|String|Name of the module in which the patch is to be applied.|
|`offset`|Integer|Integer representation of the offset at which the patch is to be applied.|
|`data`|String|Patch data in hexadecimal.|

#### Signature Patch Properties

For `"type": "signature"`, the [patch object](#patch-object-properties) has the following *extra* properties:

|Property|Type|Description|
|:-|:-|:-|
|`signature`|String||
|`replacement`|String||
|`dllName`|String|Name of the module in which the patch is to be applied.|
|`offset`\*|Integer|Integer representation of the offset.|
|`usage`\*|Integer||

\*Optional.

`patch` object properties:

|Property|Type|Description|
|:-|:-|:-|
|`dllName`|String|Name of the module in which the patch is to be applied.|
|`offset`|Integer|Integer representation of the offset at which the patch is to be applied.|
|`data`|String|Patch data in hexadecimal.|

### PE Identifier

By default, modules are identified by the following PE headers:

- [IMAGE_FILE_HEADER->TimeDateStamp](https://learn.microsoft.com/en-us/windows/win32/api/winnt/ns-winnt-image_file_header),
- [IMAGE_OPTIONAL_HEADER->AddressOfEntryPoint](https://learn.microsoft.com/en-us/windows/win32/api/winnt/ns-winnt-image_optional_header64).

The `peIdentifier` is then produced by concatinating the 3-character `gameCode` in uppercase, the `TimeDateStamp` in lowercase hexadecimal, and the `AddressOfEntryPoint` in lowercase hexacedimal as follows:

- `{gameCode}-{TimeDateStamp}_{AddressOfEntryPoint}`

For instance, if `gameCode = LDJ`, `TimeDateStamp = 0x64EF0FF5`, and `AddressOfEntryPoint = 0x1037754`, then `peIdentifier = LDJ-64ef0ff5_1037754`.

### Example

#### Example patches.json for LDJ

```json
[
    {
        "name": "Skip Decide Screen",
        "description": "Immediately loads into chart after selection.",
        "gameCode": "LDJ",
        "peIdentifier": "LDJ-64ef0ff5_1037754",
        "type": "memory",
        "patches": [
            {
                "dllName": "bm2dx.dll",
                "offset": 5593232,
                "dataDisabled": "48894C24",
                "dataEnabled": "488BC1C3"
            }
        ]
    },
    {
        "name": "Reroute FREE PLAY Text",
        "description": "",
        "gameCode": "LDJ",
        "peIdentifier": "LDJ-64ef0ff5_1037754",
        "type": "union",
        "patches": [
            {
                "name": "Default",
                "patch": {
                    "dllName": "bm2dx.dll",
                    "offset": 5348187,
                    "data": "F92CC700"
                }
            },
            {
                "name": "Song Title/Ticker information",
                "patch": {
                    "dllName": "bm2dx.dll",
                    "offset": 5348187,
                    "data": "DDBFCF06"
                }
            },
            {
                "name": "Hide",
                "patch": {
                    "dllName": "bm2dx.dll",
                    "offset": 5348187,
                    "data": "E512D600"
                }
            }
        ]
    },
    {
        "name" : "Monitor Adjust Offset",
        "description": "Changes base timing offset value. va=0x181274D38",
        "gameCode": "LDJ",
        "dllName": "bm2dx.dll",
        "offset" : 19347768,
        "type" : "number",
        "size": 4,
        "numberMin" : -1000,
        "numberMax" : 1000
    }
]
```

#### Online example

URL `https://spice2x.github.io/patches/` is available.
 * `M32:J:B:A:2022102400` (Gitadora) `https://spice2x.github.io/patches/M32-634910da_15daec.json`.
 * `LDJ:J:A:A:2023090500` (Gitadora) `https://spice2x.github.io/patches/LDJ-64ef0ff5_1037754.json`.

## Credits

Github user [KuuaDev](https://github.com/spice2x/spice2x.github.io/issues/161#issuecomment-2082645680) for contributing this documentation.
