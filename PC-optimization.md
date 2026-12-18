# THIS IS NOT THE FAQ PAGE

> [!IMPORTANT]
> Read the [Known Issues | FAQ](https://github.com/spice2x/spice2x.github.io/wiki/Known-issues) page for troubleshooting crashes, problems, and error messages.

# General advice
* Having a powerful PC with expensive CPU and GPU will not automatically let you run these games better. In fact, it can actually run worse - read below on how to set things up to avoid issues.
* On the contrary; it is no longer recommended that you buy used office computers (Optiplex) for this purpose. Newer games run on low-spec "gaming" PCs, so you'll want a standard form factor PC with upgradable parts.
* These are not games you downloaded from Steam that runs better with tweaks to graphics settings, these are arcade games designed to run on specific PC configuration with extremely specific settings. Throw out conventional wisdom on "how to make PC games run better"; instead, the goal is to mimic an arcade PCB as closely as possible.
* For official cab PC specs, see [this page](https://en.namu.wiki/w/KONAMI%20BEMANI%20PC).

> [!CAUTION]
> If your PC is severely underpowered, even if you follow all the steps here, you're not going to have a great experience.
>
> Similarly, if your sound card / DAC can't properly support the required frequency, bitrate, and output format (wasapi exclusive or ASIO), no matter what you do, you're going to have desync issues.

# Monitor checks and framerate

* Press F12 to see the FPS counter, confirm that it's what you expect. Also check your monitor (if not, check `log.txt`) to see that the game launched at the correct refresh rate. You want those numbers to match (60FPS and 60Hz, 120FPS and 120Hz).
  * Avoid using patches that run at refresh rates not originally intended by the game engine, as it may result in graphical glitches or overlapping sound effects.
  * In menus, your framerate will swing wildly, and this is perfectly normal, as the games aren't perfectly optimized for menus. Check for FPS only during gameplay.
* Do not, under any circumstances, use "skip monitor check" patches. You might be asking, "why does the hex edit exist if you're not supposed to use it?" - the answer it that those were added for tools and EA server developers to boot the games quicker. If you're actually playing the game, you should keep monitor check.
* It's OK if monitor checks aren't exactly 60.000Hz or 120.000Hz - because they're not like that at the arcade either. For example, IIDX LM cabs stabilize around 119.98xx.
  * Your monitor may boot into 59.94Hz or 119.2Hz (for example). This is OK for most games, as monitor check will eventually stabilize to match your refresh rate.

## Multiple monitors

* For IIDX TDJ and SDVX UFC modes, if the main screen locks to the wrong framerate (usually something like 75FPS or 90FPS) instead of 120, or if the game initially boots normally but occasionally tanks the FPS, it may be caused by having multiple monitors connected.
  * For NVIDIA GPU, ensure that V-Sync options are set to `Use the 3D application setting`. This usually resolves the issue.
  * For AMD GPU, there isn't a setting for this, and many report problems with subscreen. (`Wait for Vertical Refresh` option does not affect DirectX games)
  * On laptops with hybrid GPUs (iGPU + dGPU), it's common for the laptop screen and external monitors to use a different GPU for displaying, Trying to use both, especially at different framerates, may result in the wrong framerate being used. This is a common problem on gaming laptops.
  * As a workaround, try launching with `Only use one monitor (-graphics-force-single-adapter)` and see if it fixes your FPS issues.
  * If that still doesn't resolve your issues, **unplug** all your monitors except the primary.
* Do be careful when using `Only use one monitor (-graphics-force-single-adapter)` option to display the game full screen on the primary monitor and showing the desktop on the other monitor. For IIDX TDJ, this may result in unstable monitor check, and rare microstutters / desyncs in some cases. This may be affecting SDVX VM as well, but difficult to tell. This is most likely due to how DirectX renders full screen games with V-Sync enabled, in addition to drawing the desktop on a different monitor.
   * This doesn't always happen; it is suspected that if the monitors don't have refresh rates that are integer multiples of one another, this issue may trigger.
   * As suggested above, the suggestion is to **unplug** all monitors except the one you're using, not just disable them.

# CPU
* Set Windows power profile to `High Performance` to keep the processor frequencies high.
  * Arcade cabinets run with similar configurations where CPUs are held at maximum frequency; some of these games depend on this aspect to keep a steady framerate. IIDX, SDVX, and Nostalgia are known to be heavily affected by this.
  * Make sure you turn it back to normal profile when done playing.
  * Instead of setting an entire profile, you could also edit an existing profile and change `Minimum processor state` and `Maximum processor state` to 100%. Be aware that depending on your PC, your CPUs may hit a thermal or current limit by doing this.
* If you have a hybrid processor (E-Cores + P-Cores configuration, such as Intel 11th gen, 12th gen, and so on) - use Process Efficiency Class (`-processefficiency`) to run the games on the P-cores.
  * You can also use a custom affinity mask with Process Affinity (`-processaffinity`). You can use [this tool](https://bitsum.com/tools/cpu-affinity-calculator/) to calculate the mask if you are unsure what to do.
* Process Priority (`-processpriority`) can help but it's recommended that you just leave it to the default, which sets it to high priority.

## Turning off CPU idle states (micro-optimizations)

These won't help with stuttering, but may help with keeping a steady framerate, keeping the frame time (milliseconds between frames) in 0-1ms error range. This may help if you have inconsistent timing in IIDX, for example.

* You can go into the BIOS and disable any processor power management features. This would range from: Intel SpeedStep, Turbo Boost, various C-state and P-state scaling, OS-managed processor power management, any processor-idle power save features, etc.  
* Disabling HyperThreading/SMT. Not enough data has been gathered but some claim that this may help on some older processors. The typical recommendation is to disable via the BIOS.

# GPU

* For NVIDIA GPU, use `Add NVIDIA application profile` (`-nvprofile`) option.
  * This will attempt to automatically disable G-SYNC and set power mode to `maximum performance`.
  * You can also manually turn off G-Sync and set power mode to `maximum performance` in NVIDIA settings.
  * This is especially helpful for high-end GPUs, because they will downclock aggressively for not-so-demanding games (like the games supported by spice) to reduce heat / power.
* For other GPUs:
  * Make sure VRR (FreeSync, Adaptive Sync) is disabled
  * See if it's possible to set power policy to `maximum performance` (and not `power saving` or `recommended`).
* Always keep V-Sync options to the default (usually `Application controlled`). This will allow games to enable V-Sync when necessary, which is most games. **Never** forcibly turn on or turn off V-Sync via GPU settings, no matter what guide you have read has claimed.
  * For example, if you force V-Sync on, for TDJ and VM, both screens will launch at 60Hz, which is not what you want.
* Do **not** put an artificial FPS cap using tools like RTSS, AfterBurner, or in GPU settings. You should be using V-Sync instead, as described above.
* DirectX 9on12 options may result in better or worse performance. This is entirely up to your GPU and the game you are trying to run. Generally, try leaving it off first (use DX9), and only if you have graphical corruption or crashing issues, switch to DX9on12.
* Forcing triple buffering (using `-vsyncbuffer 3`) will reduce stuttering at the cost of slight visual latency.
* Image Resize function (F11 menu) will use more of your GPU resources as it needs to render larger size textures. If you are on a low-end GPU, disable this.
* Try `-maxframelatency 1` to reduce the number of frames queued up to your GPU. This can reduce the graphical input latency by a couple frames.

# Audio
* Prefer to use exclusive WASAPI or ASIO, and avoid shared mode WASAPI whenever possible. See [this page](https://github.com/spice2x/spice2x.github.io/wiki/Audio-modes-demystified) for more details.
* For games with shared audio (DirectSound or WASAPI Shared Mode) - try `Low Latency Shared Audio` option to reduce latency. See [here](https://github.com/spice2x/spice2x.github.io/wiki/Audio-modes-demystified#audio-latency-reduction-for-dsound-and-shared-mode-wasapi) for more details.
* Don't run audio over HDMI or DisplayPort as they may add significant latency and/or be the source of desyncs.
* Using optical out (SPDIF) port from audio cards usually results in higher latency than analog output.
* For onboard Realtek, try using [Windows inbox audio driver](https://matthewvaneerde.wordpress.com/2010/08/23/troubleshooting-how-to-install-the-microsoft-hd-audio-class-driver/) - especially if you have a Realtek audio device, since their drivers can introduce higher latency. The typical minimum latency for Realtek's driver is 10ms, but Windows inbox driver can reach <3ms.
    * You may lose some features with this, however; e.g., Stereo Mix, multiple audio channel support, audio effects and filters, etc.
* Try to disable `audio effects` in Windows audio settings, which may help with latency.
* Motherboards with USB DAC as on-board audio will give you higher audio latency (see [Issue 501](https://github.com/spice2x/spice2x.github.io/issues/501)). Prefer ones with Realtek HD audio.
* If you use ASIO with a DAC or an audio interface, try `-asiobuffersize 0` to force the game to use the minimum buffer size, as opposed to the preferred size, which may significantly reduce your audio latency.

# Memory (RAM) and disk (hard drives)
* Make sure you have enough RAM. 4gb isn't going to cut it these days, even on a minimal OS setup.
* [Ensure XMP is enabled](https://www.digitaltrends.com/computing/how-to-enable-xmp-1/), if your hardware is capable. This helps with frame drops in animation-heavy scenes (Live2D in SDVX for example).
* Consider disabling paging in Windows. Arcade machines run with paging disabled, and the games will assume this is the case (instead of pinning the memory to RAM, they assume that memory is never paged out). While this is not recommended for general use PCs, it is recommended for playing these games to reduce stutters. Just make sure you have enough RAM.
* Most modern versions will require that you run the games off an SSD.
* If `log.txt` tends to be spammed with messages, it can affect performance; set Log Level (`-loglevel`) to Fatal if this becomes an issue.
  * Remember to set it back to the default if you want to share `log.txt` with others for troubleshooting.

# Windows
* Disable [the hypervisor](https://learn.microsoft.com/en-us/troubleshoot/windows-client/application-management/virtualization-apps-not-work-with-hyper-v) and [VBS (Virtualization-Based Security)](https://www.tomshardware.com/how-to/disable-vbs-windows-11).
* If you're looking for a good clean OS image - the same used on arcade cabinets - `Windows 10 IoT Enterprise LTSC` is recommended. Just be mindful, it's not Windows 10 IoT, it's not Windows 10 Enterprise, it's Windows 10 IoT Enterprise LTSC.
  * Contrary to popular belief, `IoT Enterprise` is a general-purpose OS with a full desktop environment, and is not too different from full version of Windows. (the non-Enterprise `IoT` SKU is different, however, as it lacks the desktop UI by default).
* Disable full screen optimizations - right click on spice.exe / spice64.exe, Properties, Compatibility tab, Change settings for all users, and check `Disable fullscreen optimizations`. You have to do this for every instance of spice executable (every place where your game is installed), not just once.
* If you have desktop wallpaper set to a periodic slide show, disable it. Every time the wallpaper changes, it may consume a lot of CPU and disk resources.

## Background services

If you are failing to keep a steady framerate, check for background services, especially ones that inhibit bursts of CPU usage.

### Common offenders

* Various Windows background services
    * When stutters occur make a note of the time and check Windows Event Viewer (System and Application channels) for events at that time.
    * Look for things like:
        * Windows Update (set quiet hours or temporarily turn on Do Not Disturb)
        * License check events (Security-SPP)
* Windows Defender (add directory exceptions to avoid scanning game data)
* Various file-sharing software like OneDrive, Google Drive, DropBox
* In-game overlay: Discord, NVIDIA, Xbox GameDVR / Game Bar, etc
* RivaTuner Statistics Server (RTSS), MSI Afterburner - occasionally known to cause mystery crashes as well

### Less common offenders
* OBS - usually doesn't affect game performance, but may cause spicecfg to launch very slowly
* Other games that install kernel-level anti-cheat
* Razer Synapse ([though Razer claims it's fixed in recent versions](https://insider.razer.com/razer-synapse-3-29/synapse-3-high-cpu-wmi-provider-service-43747)). Can also cause issues with audio.
* Oculus app / Meta Quest Link (including the background services that cannot be disabled except to uninstall)

# On gaming laptops & NUCs & Mini PCs ...

> [!CAUTION]
> For best experience, it is generally discouraged that you run these games on laptops due to endless oddities people have encountered in the past.
>
> NUCs and mini PCs are also discouraged; they are often made from laptop parts and suffer the same issues as a laptop.
>
> The issues range from: display panel not supporting the required resolution + refresh rate, firmware triggering a thermal throttle resulting in low performance, audio incompatibility issues, switchable graphics causing games to display a white screen....
>
> This does not mean games *will* run poorly; rather, *if* the games run poorly, you are on your own to figure out workarounds.

If you have no choice but to run on a laptop:

* Make sure it's plugged into a power source. 
  * For thermal and battery issues, many laptop firmware implementations will force the entire system to be throttled on battery power.
* If you have switchable graphics (iGPU + dGPU), make sure it's set to use the dGPU for spice.
  * Do note that in some rare cases, even if you instruct the system to force usage of dGPU for spice, the laptop firmware ignores your preference and use the iGPU anyway; this usually happens when you hit the thermal limit, or when on battery power.
* Try to run on an external monitor.
  * Display built into laptops tend to be more restrictive about what resolution and refresh rate combinations are supported, so connecting to an external monitor alleviates that.
  * Just make sure the right GPU is being used. Some laptops have weird restrictions on which GPU gets used for each HDMI/DisplayPort.

# Game-specific optimizations

## IIDX
* If you have an underpowered PC & experience stutters while playing, you could try disabling the video.
  * You can accomplish this by going to the blue menu in song select and changing Camera Display Position to show the camera instead of the BGAs. If you don't have a camera, it'll just show a black box, saving you from a lot of CPU cycles.
  * You may also be able to find patches (hex edits) that disable video entirely.
difference between LDJ and TDJ.
* If running TDJ mode on multiple monitors result in low frame rate, see the [section on Multiple Monitors](https://github.com/spice2x/spice2x.github.io/wiki/PC-optimization#multiple-monitors).
* Camera hook may cause performance issues if incorrectly configured. [See here for details](https://github.com/spice2x/spice2x.github.io/wiki/IIDX-Camera-Hook#turning-on-camera-hook-causes-the-game-to-lag--unstable-monitor-check--high-cpu-usage--occasional-stutters).
* Enabling [triple buffering](https://github.com/spice2x/spice2x.github.io/issues/259) using `-vsyncbuffer 3` may help with microstutters.

### IIDX version-specific issues
* For iidx24 and below, try [hypersonik](https://github.com/decafcode/hypersonik) to reduce audio latency.
* For iidx27-29, LDJ patched to run at 120Hz tends to use less resources than TDJ. iidx30 is a mix of both, depending on DLL type. For iidx31+, not a huge 

## Gitadora
* Gitadora tends to stutter and not scroll the notes smoothly when Full Screen Optimizations is enabled. Right click on spice64.exe, Properties, Compatibility tab, Change settings for all users, and check `Disable fullscreen optimizations`.
* Game tends to lock to 58FPS at launch and swings inconsistently between 58-60 FPS on Windows 10/11, causing stutters.
    * To fix, look for a “60 FPS Patch” (or sometimes called "Uncap FPS" or "Unlock FPS") which fixes V-Sync by disabling the frame limiter.

## SDVX
* There are some EA server-side flags that can be toggled that may affect client-side graphics performance (`SUBMONITOR_VSYNC_ENABLE` and `USE_CUDA_VIDEO_PRESENTER`). See [SDVX known issues page](https://github.com/spice2x/spice2x.github.io/wiki/Known-issues#sdvx).
* If you're using shared mode WASAPI patch, strongly recommended that you try `Low Latency Shared Audio` option.
* If the game locks at the wrong FPS even though you have done everything correct - for example, games launching at 120Hz but the framerate (on the attract screen) is something like 45-50 FPS no matter what you do - try restarting Windows. Sometimes this fixes it. Seems to affect Windows 11 users a lot.
* If running UFC (Valk) mode on multiple monitors result in low frame rate, see the [section on Multiple Monitors](https://github.com/spice2x/spice2x.github.io/wiki/PC-optimization#multiple-monitors)

### SDVX Live2D frame drops
* Ensure you are running the latest beta version of spice.
* Try disabling `Image Resize` feature (press F11 and uncheck `Enable` under `Image Resize`) if it is enabled.
* It's often solved by turning on XMP in BIOS, if it isn't on already.
* Turning off VBS helps a lot as well, just make sure it's *actually* disabled and not just setting some registry keys someone on reddit told you to do. (open Task Manager and look for `Secure System`)
* One user has reported that shared mode WASAPI patch may also cause FPS drops with heavy Live2D, and was able to resolve by enabling low latency audio setting in spice. It may be worthwhile to try other audio devices (e.g., see if exclusive WASAPI helps).
* One user with AMD GPU reported that enabling `Disable subscreen` patch solved the performance issue, though you would completely lose the subscreen functionality this way.
* If none of this helps, use `SDVX Disable Live2D` option to skip drawing them entirely.

## Nostalgia
* Strongly recommended that you try `Low Latency Shared Audio` option for lower audio latency.

## pop'n music
* Strongly recommended that you try `Low Latency Shared Audio` option for lower audio latency.
  * Try [hypersonik](https://github.com/decafcode/hypersonik) if the above isn't helping.
* Try [popnhax](https://github.com/CrazyRedMachine/popnhax), which has various options for adjusting audio/visual offset. Ensure that your server allows this mod.
* Popn tends to run at whatever refresh rate you had set on the desktop. Use `-graphics-force-refresh 60` to force 60Hz.
* If you experience stuttering every couple seconds, try forcing triple buffering (`-vsyncbuffer 3`).

## jubeat
 * Older versions of Jubeat (Copious and below?) tend to launch at the wrong FPS (41FPS instead of 30FPS). Supposedly, running it on Windows 7 (and below) fixes this problem.

# Further reading / Reference
This page is loosely based on https://iidx.org/infinitas_pc.
