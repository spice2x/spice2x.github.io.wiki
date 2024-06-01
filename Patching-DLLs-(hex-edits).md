## Using Built-in Patches

Spice2x can apply patches to the DLL using the Patches tab in the UI.

For a handful of old game versions, some useful patches are build into spice and will load automatically. These built-in patches have not been updated since around 2021, and will not be updated in this fork.

However, as you can see below, you can use other sources online to obtain newer patches.

## Importing patches from a URL

**WARNING: Using a remote source may facilitate remote code execution attacks, for instance when the remote source is compromised. Use at your own risk!**

1. Open `spicecfg.exe`
1. Go to `Patches` tab
1. Click on `Import from URL`.
1. Enter the base URL for the patcher.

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

## patches.json format specification

See [this page](https://github.com/spice2x/spice2x.github.io/wiki/patches.json-specification).

### Hard Apply Patches

While not required, patches may need to be written to the module in certain circumstances. With the `Hard Apply` option, spice2x writes the patches to the module after making a backup to `{module}.bak`. 

## Reading from custom JSON files on disk

Spice2x looks for specific files to fetch the patches from. It looks for patches in the following files, in order:

- `patches\{peIdentifier}.json` (See [PE Identifier](#pe-identifier))
- `patches\patches.json`
- `patches.json` (i.e., right next to spice.exe)
- `{modulePath}\patches.json` (i.e., right next to DLLs in the modules directory)
- `..\patches.json` (i.e., in the parent directory of spice.exe)

The presence of any of these files supersedes the use of built-in patches.

## External patcher websites

Use [Bemani Patcher](https://mon.im/bemanipatcher/) or other similar sites.

## Credits

Github user [KuuaDev](https://github.com/spice2x/spice2x.github.io/issues/161#issuecomment-2082645680) for contributing this documentation.
