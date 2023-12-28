# Recent versions

For newer builds, please visit https://spice2x.github.io/

# Past builds
*   [spice2x-2023-12-27](https://github.com/spice2x/spice2x.github.io/releases/download/23-12-27/spice2x-23-12-27.zip)
    *   Prevent SDVX from dumping PATH variable to log (Contributed by nibs)
    *   Stubs for NVIDIA DLLs (nvcuda.dll, nvcuvid.dll, nvEncodeAPI64.dll)
    *   UI tweaks
*   [spice2x-2023-12-25](https://github.com/spice2x/spice2x.github.io/releases/download/23-12-25/spice2x-23-12-25.zip)
    *   Fix Lock Cursor option not updating capture area in windowed mode
    *   Update TDJ rom file hooks
*   [spice2x-2023-12-23](https://github.com/spice2x/spice2x.github.io/releases/download/23-12-23/spice2x-23-12-23.zip)
    *   Remove the need for hex edits to fix note scroll speed in SDVX VM on NVIDIA (Contributed by [ASleepyCat, LupinThidr](https://github.com/spice2x/spice2x.github.io/issues/107))
    *   Improvements to -graphics-force-refresh (Contributed by [ASleepyCat](https://github.com/spice2x/spice2x.github.io/issues/107))
*   [spice2x-2023-12-22](https://github.com/spice2x/spice2x.github.io/releases/download/23-12-22/spice2x-23-12-22.zip)
    *   HID analog relative axis mode
    *   Automatic process affinity fix for Gitadora
    *   Fix -cfgpath option not working
    *   Buttons tab UI fix for Bind Many (Contributed by [scatterfish](https://github.com/spice2x/spice2x.github.io/issues/84))
*   [spice2x-2023-12-18](https://github.com/spice2x/spice2x.github.io/releases/download/23-12-18/spice2x-23-12-18.zip)
    *   Fix Road Fighters 3D I/O error on boot (Contributed by [LupinThidr](https://github.com/spice2x/spice2x.github.io/issues/103)) - this has been broken since late 2020, apparently
*   [spice2x-2023-12-17](https://github.com/spice2x/spice2x.github.io/releases/download/23-12-17/spice2x-23-12-17.zip)
    *   Integer multiplier / divisor for HID analog (alternative to existing sensitivity option)
*   [spice2x-2023-12-15](https://github.com/spice2x/spice2x.github.io/releases/download/23-12-15/spice2x-23-12-15.zip)
    *   Add hooks to prevent display scaling changes when SDVX launches
*   [spice2x-2023-12-12](https://github.com/spice2x/spice2x.github.io/releases/download/23-12-12/spice2x-23-12-12.zip)
    *   Add support for keypad in SDVX UFC/VM mode
        *   (yes you read that right)
        *   This completely removes the need for those "Force BIO2/KFC I/O" patches (unless you're on a real cab with real I/O of course)
        *   Works for PIN entry during card-in, and also in-game; subscreen not affected
    *   New DX9on12 flag with more options (-sp2x-dx9on12, replaces -9on12)
    *   Small UI tweaks to show errors when subscreen cannot be displayed
*   [spice2x-2023-12-11](https://github.com/spice2x/spice2x.github.io/releases/download/23-12-11/spice2x-23-12-11.zip)
    *   Fix crash at launch on AMD/Intel GPUs when nvapi DLL is present
*   [spice2x-2023-12-09](https://github.com/spice2x/spice2x.github.io/releases/download/23-12-09/spice2x-23-12-09.zip)
    *   Lights output for Gitadora
    *   Lights output for DRS
    *   Tape LED averaging algorithm option (-sp2x-tapeledalgo)
    *   Fix occasional crash on shutdown
*   [spice2x-2023-11-23](https://github.com/spice2x/spice2x.github.io/releases/download/23-11-23/spice2x-23-11-23.zip)
    *   Low latency shared audio option (-sp2x-lowlatencysharedaudio) - [read more here](https://github.com/spice2x/spice2x.github.io/wiki/Audio-modes-demystified#audio-latency-reduction-for-dsound-and-shared-mode-wasapi)
    *   Automatic dev/raw/\* folder creation for popn19-21
    *   Move overlay bindings to Overlay tab
*   [spice2x-2023-11-17](https://github.com/spice2x/spice2x.github.io/releases/download/23-11-17/spice2x-23-11-17.zip)
    *   Use E00401 prefix for card number generation (Contributed by [gar6a9e](https://github.com/spice2x/spice2x.github.io/issues/73))
    *   Volume API hooks to prevent audio volume change (enabled by default) (Contributed by [gar6a9e](https://github.com/spice2x/spice2x.github.io/issues/67))
    *   Small UI tweaks
*   [spice2x-2023-11-15](https://github.com/spice2x/spice2x.github.io/releases/download/23-11-15/spice2x-23-11-15.zip)
    *   Automatic card insert option (-sp2x-autocard)
    *   Dump CPU features to log on startup
*   [spice2x-2023-11-12](https://github.com/spice2x/spice2x.github.io/releases/download/23-11-12/spice2x-23-11-12.zip)
    *   Fix crash in some games caused by linker changes, broken since 2022. This should fix older GITADORA versions (Exchain and below) crashing at boot, and potentially other games. (See [Issue #71](https://github.com/spice2x/spice2x.github.io/issues/71))
    *   Add IIDX native touch option (-sp2x-iidxnativetouch)
    *   Fix V-Sync issues with auto-screen-orientation (Contributed by [ASleepyCat](https://github.com/spice2x/spice2x.github.io/issues/65))
*   [spice2x-2023-11-04](https://github.com/spice2x/spice2x.github.io/releases/download/23-11-04/spice2x-23-11-04.zip)
    *   Option for NVIDIA GPU optimization (-sp2x-nvprofile) (Contributed by [ASleepyCat](https://github.com/spice2x/spice2x.github.io/issues/64))
    *   SmartCard fixes (for -scardflip and -scardtoggle)
    *   Small reorganization of options in configurator
*   [spice2x-2023-10-30](https://github.com/spice2x/spice2x.github.io/releases/download/23-10-30/spice2x-23-10-30.zip)
    *   Add multi-touch input support for DRS (experimental)
    *   Add TDJ Windowed mode for IIDX (-sp2x-iidxtdjw)
    *   Fix -iidxasio not working in some versions of IIDX.
* [spice2x-2023-10-22](https://github.com/spice2x/spice2x.github.io/releases/download/23-10-22/spice2x-23-10-22.zip)
    * Add E-spec I/O emulation for IIDX (Contributed by [LupinThidr](https://github.com/spice2x/spice2x.github.io/issues/59))
    * Fix IIDX TDJ launching at 60Hz for some users (Contributed by [ASleepyCat](https://github.com/spice2x/spice2x.github.io/issues/57))
    * Add workaround for buggy ASIO drivers that lock up on close (Contributed by [whowechina](https://github.com/spice2x/spice2x.github.io/issues/38))
    * Hide Insert Card overlay by default, add option to show it again
* [spice2x-2023-09-29](https://github.com/spice2x/spice2x.github.io/releases/download/23-09-29/spice2x-23-09-29.zip)
    * Fix second monitor not updating in EG in some cases; use Enable SDVX Subscreen Force Redraw option (-sp2x-sdvxsubredraw).
    * Detect long paths and log a warning message.
* [spice2x-2023-06-08](https://github.com/spice2x/spice2x.github.io/releases/download/23-06-08/spice2x-23-06-08.zip)
    * Jubeat: improved touch targets for touch screen play; now touching between the buttons (touching the edges) will not register.
    * Reflec Beat: add option to scale the touch area, useful when combined with screen resize.
* [spice2x-2023-04-23](https://github.com/spice2x/spice2x.github.io/releases/download/23-04-23/spice2x-23-04-23.zip)
    * -iidxsounddevice setting will now be automatically configured. Leave things to default settings (or "auto"), then Spice will try to pick the correct option between wasapi and asio.
    * If you are seeing audio issues or crashes with IIDX after updating to this version, please double check your audio options; in particular, -iidxsounddevice and -iidxasio. Also check log.txt for any messages regarding audio.
    * In the past, LDJ used WASAPI, and TDJ used ASIO as the default (as in, we left the game decide on launch). This was a source of a lot of confusion & crashes, especially since btools uses WASAPI as the default. Starting with this version, Spice will always default to WASAPI, unless -iidxasio is also set, or if you actually have an Asus Xonar AE card (detection via the registry), then ASIO will be used. You can still override the option to "wasapi" or "asio" if needed, but it should not be necessary.
* [spice2x-2023-04-21](https://github.com/spice2x/spice2x.github.io/releases/download/23-04-21/spice2x-23-04-21.zip)
    * Fix bug with spicecfg not launching in some cases...
    * If you have set your model code to "TDJ" by modifying ea3-config.xml, spicecfg will no longer crash if you update to this version. That being said, you should not be doing that in the first place! There is some bad guide out there that suggests people to change "LDJ" to "TDJ". Not only this doesn't actually turn on lightning mode, it actively breaks the game in many ways... so please don't ever do this, and instead just use the -iidxtdj option.
* [spice2x-2023-04-20](https://github.com/spice2x/spice2x.github.io/releases/download/23-04-20/spice2x-23-04-20.zip)
    * Update font for IIDX segment display
    * New option: auto show FPS window
* [spice2x-2023-04-16 (beta)](https://github.com/spice2x/spice2x.github.io/releases/download/23-04-16/spice2x-23-04-16.zip)
    * New feature: window options. Change size / position, make borderless, and so on. Use options in SpiceCfg or use F11 option. Also see known issues section.
    * Screen Resize feature is now saved per-game. By nature, this makes the screen resize settings not backwards compatible with older versions of SpiceTools.
    * If you ever run into issues, delete or manually edit %appdata%\\spicetools\_screen\_resize.json.
* [spice2x-2023-04-09 (beta)](https://github.com/spice2x/spice2x.github.io/releases/download/23-04-09/spice2x-23-04-09.zip)
    * New feature: IIDX LED display (segment display) window. Enable subscreen on LDJ (press Page Up)
    * [![iidx led segment display](https://spice2x.github.io/images/iidx_ticker.gif)](https://spice2x.github.io/images/iidx_ticker.gif)
    * New feature: IO panel window (press F2). Basic operator menu on most games, but for DDR/IIDX/GFDM, provides control panel emulation (e.g., VEFX sliders for IIDX)
    * [![iidx io panel ui](https://spice2x.github.io/images/iidx_io.png)](https://spice2x.github.io/images/iidx_io.png)
    * [![gitadora io panel ui](https://spice2x.github.io/images/gfdm_io.png)](https://spice2x.github.io/images/gfdm_io.png)
    * Various new options to automatically show overlay on launch; e.g., show keypad for signing in.
* [spice2x-2023-04-03 (beta)](https://github.com/spice2x/spice2x.github.io/releases/download/23-04-03/spice2x-23-04-03.zip)
    * IIDX and SDVX subscreen overlays are now in a floating window. New options were added to control the behavior
    * Major effort to fix various touch input issues.
    * Known issue: SpiceCfg may fail to open in some cases, will be fixed in next release
* [spice2x-2023-03-30](https://github.com/spice2x/spice2x.github.io/releases/download/23-03-30/spice2x-23-03-30.zip)
    * 1080p / 720p (Definition Type FHD / HD) toggle option for IIDX (look under Advanced - Game Options (Advanced)).
    * New process priority option and other small performance improvements.
* [spice2x-2023-03-25](https://github.com/spice2x/spice2x.github.io/releases/download/23-03-25/spice2x-23-03-25.zip)
    * Add clock / uptime to FPS overlay (F12), screen resize center option (F11), add new processor affinity option, and other bug fixes.
* [spice2x-2023-03-20](https://github.com/spice2x/spice2x.github.io/releases/download/23-03-20/spice2x-23-03-20.zip)
    * SDVX "Valkyrie Model" mode is now fully playable, with touchscreen overlay and mouse input fixes.
    * Experimental native ASIO support for SDVX has been added.
* [spice2x-2023-03-17](https://github.com/spice2x/spice2x.github.io/releases/download/23-03-17-0731/spice2x-23-03-17-0731.zip)
    * Disable UPX, results in larger binary size, but hopefully incorrectly flagged as malware less often.
    * Add a bunch of options for uncommon scenarios.
* [spice2x-2023-03-15](https://github.com/spice2x/spice2x.github.io/releases/download/23-03-15-0353/spice2x-23-03-15-0353.zip)
    * Add "alternate" keybind for IIDX TT+/-, aimed at improving play experience on a keyboard, where high level players bind two buttons to the turntable. Having two separate key binds (as opposed to binding two keys to the same key bind) allows better rising-edge detection.
* [spice2x-2023-03-13](https://github.com/spice2x/spice2x.github.io/releases/download/23-03-13-0746/spice2x-23-03-13-0746.zip)
    * Add options for knob / TT sensitivity when using keyboard / digital input.
* [spice2x-2023-03-12](https://github.com/spice2x/spice2x.github.io/releases/download/23-03-12-0726/spice2x-23-03-12-0726.zip)
    * Fix TDJ sub screen overlay when game launches in 1080p.
    * Inject Hook in UI now allows for multiple DLLs.