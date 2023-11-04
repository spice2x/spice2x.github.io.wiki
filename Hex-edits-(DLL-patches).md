SpiceTools does have the ability to apply known patches to the DLL using the Patches tab in the UI. However, the list of patches is not being updated in this fork.

Instead, please use [Bemani Patcher](https://mon.im/bemanipatcher/) or other similar sites.

If you want to have patches show up in Patch Manager in the overlay, please follow these instructions:

    Create patches.json. For an example, download this file: [patches.json](https://spice2x.github.io/patches.json)
    Modify the file, following the format. Note that dataOffset field is in decimal, not hex.
    Place the file next to Spice executables. The game will load it automatically.
