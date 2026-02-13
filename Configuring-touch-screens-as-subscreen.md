## Compatibility notes

> [!CAUTION]
> Gaming laptops with integrated GPU + dedicated GPU combinations are frequently known to have major issues when subscreens are enabled (white screen, random crashes, graphical corruptions, etc).

> [!WARNING]
> Systems with non-NVIDIA GPUs (Intel, AMD) also tend to have random issues when a physical subscreen is enabled - white screen, random crashes, graphical corruptions, etc. YMMV. Stick to NVIDIA GPUs.

If any of the conditions apply to you, don't spend a bunch of money on a touchscreen only to realize later that it doesn't work.

## Important notes before we begin

This page explains how to properly set up a touch screen for TDJ and VM. For general touch screen info, please see [this page](https://github.com/spice2x/spice2x.github.io/wiki/Touch-screens) instead.

Please note that a touch screen is not *required* to play, you can use the subscreen overlay (Page Up button by default) and use your mouse. You can also use the SpiceCompanion app.

For other touch-enabled games (RB, JB, BS...), these steps are not necessary, as touch screen is already the primary screen.

### Can wireless display / projection to other tablets/phones work?

This page is about physical touchscreen monitors connected over HDMI/DisplayPort, so you're in the wrong place if you are asking about that.

Configurations below are **unsupported**:

* Wireless display projection
* Apps for using tablets as a second monitor for PC (SpaceDesk, Duet, etc)
* Local streaming services like Moonlight

Notably, people have reported success with recent versions of Moonlight.

### Can monitors connected over USB Type-C work?

Depends.

If you can get DisplayPort-over-Type-C (DP Alt Mode) to work with your GPU and your monitor, it'll probably work.

If not, or if you are using any combination of adapters, your mileage may vary.

### Windows Touch

It's helpful to understand that Windows doesn't know if your second display has touch capabilities. They are seen as two entirely different devices: a display, and a touch sensor. Normally, you would want the touch input to be tied to the screen it's on; however, for TDJ and VM, you want touch input to be on the primary monitor. **It's just the way the game is programmed, unrelated to spicetools**. Please stop filing bugs about it.

### What resolution/refresh rate/size?

* You must run in full screen, NOT windowed
* Main monitor must support 1080p (rotated 90 degrees for SDVX)
* By default, secondary touch screen will boot to 1280x720@60Hz (TDJ) or 1920x1080@60Hz (VM). (There are options in spice to override these values if your touch monitor doesn't support them.)

> [!TIP]
> Your touch screen does **NOT** need to support 120hz - this is a common misconception. You can definitely have the primary screen at 120Hz and the secondary screen at 60Hz. If you are somehow unable to do this, it usually means you messed up your V-Sync settings for your GPU.

* Size of the touch screen doesn't matter, but you probably want at least 7" for the PIN pad entry to be big enough for your fingers
* Aspect ratio of 16:9 should be preferred, otherwise you will end up with squished image. Adding black borders will make touch targets misaligned.

## Step by step instructions

1. Connect your touch screen (usually, HDMI for display, USB for touch input, and power)
1. Make sure it can display things, and touching on the screen results in input. Confirm by dragging around on the Windows desktop. You probably see the selection lasso on the touch screen, right underneath your fingers.
1. In Windows display settings, ensure that your main monitor is set to primary - **not** the touch screen.
1. In SpiceCfg, press Shortcuts, and then Tablet PC Settings.
    * Alternatively, press Windows key + R, type `%windir%\explorer.exe shell:::{80F3F1D5-FECA-45F3-BC32-752C152E456E}`, and OK. 
1. Next to `Configure your pen and touch displays`, click on `Setup` (this is the first button available).
1. Follow instructions on the screen. "Lie" so that Windows thinks the primary screen is a touch screen.
1. To confirm that things were set up correctly, try touching again. The selection lasso should now appear on your primary screen.

You may also want to disable the little circles that Windows draws as touch indicators. Spice should be disabling them automatically when the game is in fullscreen, but that might not happen for windowed mode. Follow these instructions to manually disable them: in Windows 11, this is in `Settings app > Accessibility > Mouse pointer and touch > Touch indicator`. In Windows 10, this is in `Settings app > Ease of Access > Cursor & pointer size > Change touch feedback`.

## Troubleshooting

Touch monitors are finicky things, and a lot of the times, devices do not properly implement the correct touch API needed, resulting in missed touches, duplicated touches, inability to use multi-touch, not recognizing taps, not recognizing swipes, etc. It's the wild wild west out there, but Spice has a few options to deal with them.

For IIDX and SDVX, if you have issues with touches not registering properly, use `IIDX native touch handling (-iidxnativetouch)` or `SDVX native touch handling (-sdvxnativetouch)` options. As a side effect, mouse support will be disabled; i.e., clicking with your mouse will no longer register as touches.

If your game fails to boot, you may need to ensure only two monitors are connected, and disconnect all other monitors, including VR headsets and capture cards.

Assuming you have a 120Hz monitor as the primary monitor and 60Hz monitor as the sub screen, if you forcibly enable V-Sync, the game may incorrectly launch at 60Hz on both screens. To fix this, make sure to use default V-Sync settings. For example, in NVIDIA Control Panel, you want to set V-Sync settings to `Use the 3D application setting`.

For SDVX, if your sub monitor display does not seem to be refreshing (instead refreshing every couple seconds), use `SDVX Subscreen Force Redraw (-sdvxsubredraw)`.

When using `-sdvxnativetouch`, the game expects the primary monitor to be in `Portrait` and the subscreen in `Landscape`. If your primary monitor is set to `Portrait (flipped)` then your touch coordinates may be upside down. As a workaround you can flip the subscreen to `Landscape (flipped)`. Alternatively, some touch monitors have a built-in option to rotate touch coordinates. In any case, this is the game's logic, not a bug in spice.

When using the touch screen, make sure the overlay is off (hidden). You don't need to disable the overlay feature entirely, just make sure it's not on the screen. This includes the FPS counter. The overlay can mess with touch coordinates on some configurations.

## Compatible monitors

IIDX will use 1280x720@60Hz by default, and SDVX, 1920x1080@60Hz.

If your monitor doesn't support these resolutions, the game will fail to boot, or boot but with white windows. If your monitor is incompatible, there are options to override the resolution and refresh rate - see below.

There are many cheap Chinese monitors that advertise to be 60Hz but actually use weird refresh rates like 53Hz, 62Hz, 75Hz, and so on, so watch out for those.

7" or bigger is recommended. Any smaller than that, you will have trouble entering the PIN.

Displays using HDMI or DisplayPort are usually safe and preferred. DisplayPort protocol over USB-C should work as well. Devices using USB Video as the protocol may have issues - YMMV.

Most displays that support the standard HID API for touch input - recognized by Windows and available to applications via Windows touch API - should work.

You may need to tweak your GPU settings to stretch images (e.g., scaling options in NVIDIA Control Panel). You may also need to experiment with [CRU](https://www.monitortests.com/forum/Thread-Custom-Resolution-Utility-CRU) - again, YMMV if it will help.

### Workaround for submonitors that can't do correct resolution or refresh rate

As mentioned above, the game will end up with a white screen if the subscreen does not properly support 1080p@60Hz (SDVX) or 720p@60Hz (IIDX).

If you bought a touchscreen monitor and it can't do 60Hz properly (instead can only do 70Hz, for example), you can try the new `-graphics-force-refresh-sub` option, and enter the desired refresh rate of your monitor. This will force the game to launch the subscreen display adpater in that refresh rate instead of 60Hz.

If your touchscreen can't support the correct resolution, then you can try `-forceressub` option and enter your submonitor resolution there. Make sure you turn on GPU-side resolution scaling and set it to "stretch" if the image is squished. Touch targets should still align correctly.

This has not been well tested so YMMV in terms of display or timing issues.
