These are prerequisites for most games supported by spice2x.

> [!CAUTION]
> Please carefully read **all** of this page, scrolling to the bottom. You will likely have to install multiple things to resolve your dependency issues (DLL could not be loaded error), and potentially reboot multiple times.

## Windows dependencies

Make sure you **reboot** after installing them, even if you're not prompted to do so. And yes, you don't just extract them, you have to actually run the installer to completion.

### DirectX End-User Runtime
 * https://www.microsoft.com/en-us/download/details.aspx?id=35

### Microsoft Visual C++ Redistributable Runtimes
 * https://github.com/abbodi1406/vcredist/releases/latest (recommended All-In-One installer)
    * Download and install `VisualCppRedist_AIO_x86_x64.exe`
    * In some rare cases, some of the runtimes may fail to install. If that happens, try running the AIO installer multiple times, rebooting after each attempt.
    * Backup link: https://www.majorgeeks.com/files/details/visual_c_redistributable_runtimes_aio_repack.html

### UCRT for older Windows versions (Win7, Win8) that do not receive Windows Update (Embedded SKU)

<details>
<summary>If you see `api-ms-win-crt-convert-l1-1-0.dll is missing` dialog pop up, click here:</summary>

MinGW, the toolchain used to compile spice2x, switched from msvcrt to ucrt, affecting `spice2x-24-12-06` and onward. Without UCRT, you'll see `api-ms-win-crt-convert-l1-1-0.dll is missing` dialog popup when trying to launch spice. If you are seeing this, download UCRT from a KB below.

https://support.microsoft.com/en-us/topic/update-for-universal-c-runtime-in-windows-c0514201-7fe6-95a3-b0a5-287930f3560c
</details>

### If you have "N" or "KN" editions of Windows (without Media Feature Pack)

<details>
<summary>Click here to expand and view links:</summary>

#### Windows 8/10/11:
 * https://support.microsoft.com/en-us/topic/media-feature-pack-list-for-windows-n-editions-c1c6fffa-d052-8338-7a79-a4bb980a700a 

#### Windows 7 (archived):
 * x86: https://web.archive.org/web/20190810145509/https://download.microsoft.com/download/B/9/B/B9BED058-8669-490E-BA61-D502E4E8BEB1/Windows6.1-KB968211-x86-RefreshPkg.msu 
 * x64: https://web.archive.org/web/20190810145509/https://download.microsoft.com/download/B/9/B/B9BED058-8669-490E-BA61-D502E4E8BEB1/Windows6.1-KB968211-x64-RefreshPkg.msu 

</details>

## NVIDIA dependencies (for Intel/AMD GPUs)

Some games rely on DLLs provided by NVIDIA drivers. To name a few:

* nvcuda.dll
* nvcuvid.dll
* nvEncodeAPI64.dll

**If you have an NVIDIA GPU**, install the latest NVIDIA drivers and you will automatically have these files in system32; you don't need these stubs, so no further action is needed.

**If you have Intel or AMD GPU**, then extract the latest spice release (`spice2x-xx-xx-xx.zip`), then navigate to `spice2x\stubs\64`. Copy the DLLs from there to the directory with your game DLLs - typically in the `modules` directory.

These stubs are specifically provided by spice2x team so that you can run NVIDIA-based games on non-NVIDIA GPUs.

A few things to note when using spice-provided stubs:

* **DO NOT** use the `-stubs` option for this. That option is completely unrelated to this and practically never needed.
* **DO NOT** use `Inject DLL Hooks (-k)` for these DLLs either.
* **DO NOT** place the stubs in your `system32`, because they will affect other games on your PC.

After you copy the stubs over and launch the game, if you get a popup dialog saying something could not be loaded, please file a bug so that the stubs can be updated.

## Other game-specific dependencies

### FutureTomTom 

FutureTomTom requires Kinect v1.0 SDK, Kinect v1.0 Developer Tools, and DirectX SDK.

v2.0 will **not** work. v1.8 should work.

### Gitadora

Make sure codecs are installed - read the [FAQ page](https://github.com/spice2x/spice2x.github.io/wiki/Known-issues#gitadora).

### LovePlus

Ensure you have `cpusbxpkm.dll`. You can grab a copy from spice2x archive - check in `stubs/32`.

### DDR

#### Registering codecs (mandatory)

> [!TIP]
> Update to `spice2x-25-08-17` or newer, and spice will automatically register these codecs on every launch, which means you won't have to manually register them using regsvr32 anymore.

If your game crashes on boot, if videos don't play in the menu, if game crashes during attract / demo loop / tutorial, or if some songs cause the game to freeze, make sure you registered the all codecs in the `com` folder. Run a command prompt window **as administrator**, navigate to the `com` directory, and use `regsvr32` for each file:

* `regsvr32 xactengine2_10.dll`
* `regsvr32 k-clvsd.dll` (if the file exists)

Additional information:

* All calls must show a success dialog. If you see an error (`0x80070005`), ensure you're running the command prompt as admin.
* You must do this again for each game DLL type (001, 003).
  * For 32-bit DDR, you need the 32-bit codecs, and for 64-bit you need the 64-bit codecs.
  * 32-bit xactengine2_10.dll is 254KB. 64-bit version of 395KB.
* You must do this again if you move or rename your game directory.
* You may need to *unregister* the DLLs when you want to run older DDR versions, as incompatibility across versions may lead to a crash. (`regsvr32 /u ...`)
* Ensure that the path to your codecs directory do not contain any non-Latin characters (Unicode). regsvr32 may seem to succeed in this case but the codecs will fail to create registry entries.
