# Latest version

For newer builds, please visit https://spice2x.github.io/

# Old, outdated builds

* [spice2x-2023-10-22](https://github.com/spice2x/spice2x.github.io/releases/download/23-10-22/spice2x-23-10-22.zip)
    * Add E-spec I/O emulation for IIDX (Contributed by [LupinThidr](https://github.com/spice2x/spice2x.github.io/issues/59))
    * Fix IIDX TDJ launching at 60Hz for some users (Contributed by [ASleepyCat](https://github.com/spice2x/spice2x.github.io/issues/57))
    * Add workaround for buggy ASIO drivers that lock up on close (Contributed by [whowechina](https://github.com/spice2x/spice2x.github.io/issues/38))
    * Hide Insert Card overlay by default, add option to show it again
* [spice2x-2023-09-29](https://github.com/spice2x/spice2x.github.io/releases/download/23-09-29/spice2x-23-09-29.zip)
    * Fix second monitor not updating in certain versions of EG; use Enable SDVX Subscreen Force Redraw option (-sp2x-sdvxsubredraw).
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
    * Experimental native ASIO support for SDVX has been added as well, although it's unclear what hardware is compatible, other than Asus XONAR AE.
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