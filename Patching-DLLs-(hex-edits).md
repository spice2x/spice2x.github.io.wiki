# Patching DLLs (hex edits)

## External patcher websites

Use [Bemani Patcher](https://mon.im/bemanipatcher/) or other similar sites.

## Using Built-in Patches

Spice2x can apply patches to the DLL using the Patches tab in the UI. Its built-in patches have not been updated since around 2021, and will not be updated in this fork. However, spice2x can use specific local files or remote sources to load patches from. This page serves as documentation for the format of these files.

## Reading from JSON files on disk

Spice2x looks for specific files to fetch the patches from. It looks for patches in the following files, in order:

- `patches\{peIdentifier}.json` (See [PE Identifier](#pe-identifier))
- `patches\patches.json`
- `patches.json` (i.e., right next to spice.exe)
- `{modulePath}\patches.json` (i.e., right next to DLLs in the modules directory)
- `..\patches.json` (i.e., in the parent directory of spice.exe)

The presence of any of these files supersedes the use of built-in patches.

## Importing patches from a URL

**WARNING: Using a remote source may facilitate remote code execution attacks, for instance when the remote source is compromised. Use at your own risk!**

A remote source can be specified from which spice2x can fetch patches. The URL to be given is the base-URL of the patcher website. Spice2x then looks for either

- `{baseUrl}/{peIdentifier}.json` (See [PE Identifier](#pe-identifier)), or
- `{baseUrl}/patches.json`

and saves the patches to `patches/*.json`. Subsequently, the patches get loaded by spice2x from this local file.

### Help! I'm having trouble importing patches from an URL

99% of the time, it's because the patcher site you provided doesn't have patches for the game version.

If you need more logs, run `spice.exe -cfg` in the command line to enable logging, instead of running `spicecfg.exe`.

### Available URLs

Enter `https://djtrackers.github.io/BemaniPatcher/` when importing from URL.

(This is the only URL that will be shared here as it comes from a trusted community source. Please ask in your community if you are looking for newer patches.)

## Format for JSON file

The JSON format is comprised of an array of patch objects, which are described as follows:

### Patch Object Properties

|Property|Type|Description|
|:-|:-|:-|
|`name`|String|Name of the patch.|
|`description`|String|Patch description which appears in the tooltip.|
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
    }
]
```

#### Online example

URL `https://spice2x.github.io/patches/` is available for `M32:J:B:A:2022102400` (Gitadora). Namely, at `https://spice2x.github.io/patches/M32-634910da_15daec.jso`.

## Hard Apply Patches

While not required, patches may need to be written to the module in certain circumstances. With the `Hard Apply` option, spice2x writes the patches to the module after making a backup to `{module}.bak`. 

## Credits

Github user [KuuaDev](https://github.com/spice2x/spice2x.github.io/issues/161#issuecomment-2082645680) for contributing this documentation.
