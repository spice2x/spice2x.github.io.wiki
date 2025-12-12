Starting with IIDX28, TDJ cabinets can record your plays and upload videos to the server. This works with spice2x as well.

> [!CAUTION]
> NVIDIA's latest drivers (591.44, December 2025) broke NVENC SDK compatibility and will cause a crash. See:
> [this thread](https://forums.developer.nvidia.com/t/drivers-591-44-broke-nvenc-getencodepresetconfig-no-longer-works/353613)
> and [this thread](https://www.nvidia.com/en-us/geforce/forums/game-penad-drivers/13/578689/geforce-grd-59144-feedback-thread-released-12425).
> This has been fixed in the [latest nightly build](https://github.com/spice2x/spice2x.github.io/issues/442).

## Requirements 
* Requires IIDX28+ and **TDJ DLL (010)**, and game booted in **TDJ mode**.
    * Other DLL types (e.g., 003, 012) will not work as the DLLs are missing the ability to record, no matter how hard you try.
* **Requires server side support**
    * Check with server operator on how to correctly configure your account and game install.    
* Requires NVENC compatible NVIDIA GPU.
    * It is not clearly known what GPU is supported. Cabs use `GTX 1650` (not Super), so 1650 and above should work. For older cards, YMMV. For mobile (laptop) versions, YMMV as well, some 1650 mobile can't capture video.

## How to use
Start the game and go into song select. Bring up the subscreen, and click on the Videos icon. Go through the menu, and enable the feature. You only have to do this once per account.

Once the feature is enabled, play a song, and on the result screen, click on Videos icon again. It'll prompt you to pay extra for this, accept and a video will start uploading to the server.

Uploading to the server will automatically happen in the background while the game is running; it can take a while. You can check on the progress by going to the test menu, `Lightning Model Settings`, `Play Video`, and then `Video Upload Progress`.

## FAQ

### Some songs cannot be recorded?

This is like this at the arcades as well. Some cannot be recorded due to licensing restrictions built into the game. Songs that can be recorded have a movie icon in song select.

To forcibly enable recording for all songs, find and apply a patch named `Disable Recording Lock`.

### Someone told me I need a touch screen to enable recording? (What is -nod3d9devhook?)
tl;dr - this used to be the case, but not anymore.

Starting with `spice2x-24-08-03`, this flag is no longer required; play record should "just work" without disabling graphics features. This means touch screens are no longer required.

Prior to `spice2x-24-08-03`, the game would crash when play record is enabled, unless `-nod3d9devhook` flag was enabled. The flag disables all Direct3D hooks, which also disabled a lot of features (like subscreen overlay, touch emulation, screenshot, etc) - which means a touch screen was required to enable play record in the past.

### Game started to crash after I enabled play recording feature
First of all, you **need** an NVIDIA GPU that supports NVENC. If you don't have one, then it simply will not work; turn play record feature off.

Second, if you're on a laptop with hybrid GPU (iGPU + dGPU setup), then things may not work correctly until you figure out how to run the game exclusively on the dGPU. Even then, things might be funky, so you are on your own.

Finally, if you're on NVIDIA and the game still crashes when enabling the feature, try updating NVIDIA drivers, root cause is not identified yet.

### Are videos stored locally?
An mp4 file gets saved to `dev/vfs/drive_f/videos2` but it's not in a format that is playable. The file is automatically deleted once fully uploaded.

If you are using an offline server, try this project to retrieve video files locally: https://github.com/bookqaq/010-record-api

### Camera shows as blank (black image) in Play Recording video

Make sure you are using `top` camera and not the `front` camera.

See the section on [this page](https://github.com/spice2x/spice2x.github.io/wiki/IIDX-Camera-Hook#can-i-combine-camera-hook-with-tdj-play-record-feature) for details. 

### Adjusting video quality

> [!CAUTION]
> Make sure your server operator allows for video quality modifications!

You can adjust the video quality (compression level), framerate, and audio bitrate using patches, although their availability is limited to a handful of versions.

As of version `24-12-30`, spice2x will let you adjust the video quality using `IIDX NVENC Quality (-iidxreccqp)` option. Framerate and audio bitrate will still need to be done via patches.

#### Quality value and resulting file size

Using 冥 SPA as a benchmark, which is about 2:20 long, at default 60FPS framerate and default audio quality at 1080p,

* For the game default value of `p=36, b=39, intra=33`, the resulting video is 52MB.
* At `p=b=i=30`, 85MB.
* At `p=b=i=25`, 135MB.
* At `p=b=i=20`, 200MB.

Note: some patchers will have different values for above - this is because the patchers are patching one part of the code, but the game later adds +8 to all three values before calling into NVENC recording API. If you're curious about what values are being passed to the recorder, check for log messages from `nvenc_hook`.
