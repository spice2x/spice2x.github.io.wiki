
This page explains how to properly set up a touch screen for IIDX Lightning Model (TDJ), SDVX Valkyerie Model (UFC), and Pop'n Pikapika Pop-kun model. For general touch screen info, please see [this page](https://github.com/spice2x/spice2x.github.io/wiki/Touch-screens) instead.

## Before reading rest of the page, please read these warnings:

> [!CAUTION]
> If any of these apply to you, displaying subscreen on a second monitor may not work properly (white screen, crashes, graphical corruption, etc)

* Intel or AMD GPU will likely not work, especially with SDVX (NVIDIA is recommended)
* PCs with Multiple GPUs will only use monitors connected to the main GPU
* Laptops with hybrid GPU will likely have white screen issue (iGPU + dGPU)
* Monitors connected over USB Video protocol likely won't work
* Using DX9 re-implementations such as DXVK, DX9on12 are known to be problematic

If any of the conditions apply to you, don't spend a bunch of money on a touchscreen only to realize later that it doesn't work.

## Background

Please note that a touch screen is not *required* to play, you can use the subscreen overlay (Page Up button by default) and use your mouse. You can also use the SpiceCompanion app.

For other touch-enabled games (RB, JB, BS...), these steps are not necessary, as touch screen is already the primary screen.

This page assumes that you are running the game in **full screen**, NOT windowed mode.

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

## Step by step instructions

1. Connect your touch screen (usually, HDMI for display, USB for touch input, and power)
1. Make sure it can display things, and touching on the screen results in input. Confirm by dragging around on the Windows desktop. You probably see the selection lasso on the touch screen, right underneath your fingers.
1. In Windows display settings, ensure that your main monitor is set to primary - **not** the touch screen.
1. In SpiceCfg, press Shortcuts, and then Tablet PC Settings.
    * Alternatively, press Windows key + R, type `%windir%\explorer.exe shell:::{80F3F1D5-FECA-45F3-BC32-752C152E456E}`, and OK. 
1. Next to `Configure your pen and touch displays`, click on `Setup` (this is the first button available).
1. Follow instructions on the screen. "Lie" so that Windows thinks the primary screen is a touch screen.
1. To confirm that things were set up correctly, try touching again. The selection lasso should now appear on your primary screen.

## Troubleshooting

Touch monitors are finicky things, and a lot of the times, devices do not properly implement the correct touch API needed, resulting in missed touches, duplicated touches, inability to use multi-touch, not recognizing taps, not recognizing swipes, etc. It's the wild wild west out there, but Spice has a few options to deal with them.

### Workaround for touches not registering properly (-iidxnativetouch / -sdvxnativetouch)

If you have issues with touches not registering properly (e.g., requiring "double tap" for touches to register, swipes not working, etc), use `IIDX native touch handling (-iidxnativetouch)` or `SDVX native touch handling (-sdvxnativetouch)` options. 
  * As a side effect, mouse support will be disabled; i.e., clicking with your mouse will no longer register as touches.
  * Not all monitors need this, but turning it on is safe for all monitors.

When using `-sdvxnativetouch`, the game expects the primary monitor to be in `Portrait` and the subscreen in `Landscape`. If your primary monitor is set to `Portrait (flipped)` then your touch coordinates may be upside down. As a workaround you can flip the subscreen to `Landscape (flipped)`. Alternatively, some touch monitors have a built-in option to rotate touch coordinates. In any case, this is the game's logic, not a bug in spice.

You shouldn't need this for Pop'n; file a bug if it doesn't work for you.

### Failing to boot due to too many monitors

If your game fails to boot, you may need to ensure only two monitors are connected, and disconnect all other monitors, including VR headsets and capture cards.

### Refresh rate issues

Assuming you have a 120Hz monitor as the primary monitor and 60Hz monitor as the sub screen, if you forcibly enable V-Sync, the game may incorrectly launch at 60Hz on both screens. To fix this, make sure to use default V-Sync settings. For example, in NVIDIA Control Panel, you want to set V-Sync settings to `Use the 3D application setting`. You also need to ensure that FreeSync and G-Sync are **OFF**.

For SDVX, if your sub monitor display does not seem to be refreshing (instead refreshing every couple seconds), use `SDVX Subscreen Force Redraw (-sdvxsubredraw)`.

### Overlay

When using the touch screen, make sure the overlay is off (hidden). You don't need to disable the overlay feature entirely, just make sure it's not on the screen. This includes the FPS counter. The overlay can mess with touch coordinates on some configurations.

## Compatible monitors, white screen issue

* IIDX: 1280x720@60Hz (16:9 ratio)
* SDVX: 1920x1080@60Hz (16:9 ratio)
* Pop'n: 1280x800@60Hz (16:10 ratio)

If your monitor doesn't support these resolutions, the game may fail to boot, or boot but with white windows. If your monitor is incompatible, there are options to override the resolution and refresh rate - see below.

There are many cheap Chinese monitors that advertise to be 60Hz but actually use weird refresh rates like 53Hz, 62Hz, 75Hz, and so on, so watch out for those.

7" or bigger is recommended. Any smaller than that, you will have trouble entering the PIN.

Displays using HDMI or DisplayPort are usually safe and preferred. DisplayPort protocol over USB-C should work as well. Devices using USB Video as the protocol may have issues - YMMV.

Most displays that support the standard HID API for touch input - recognized by Windows and available to applications via Windows touch API - should work.

You may need to tweak your GPU settings to stretch images (e.g., scaling options in NVIDIA Control Panel). You may also need to experiment with [CRU](https://www.monitortests.com/forum/Thread-Custom-Resolution-Utility-CRU) - again, YMMV if it will help.

### Workaround for submonitors that can't do correct resolution or refresh rate (white screen issue)

As mentioned above, the game will end up with a white screen if the subscreen does not properly support the required resolution + refresh rate.

If you bought a touchscreen monitor and it can't do 60Hz properly (instead can only do 70Hz, for example), you can try the new `-graphics-force-refresh-sub` option, and enter the desired refresh rate of your monitor. This will force the game to launch the subscreen display adpater in that refresh rate instead of 60Hz.

If your touchscreen can't support the correct resolution, then you can try `-forceressub` option and enter your submonitor resolution there. Make sure you turn on GPU-side resolution scaling and set it to "stretch" if the image is squished. Touch targets should still align correctly.

This has not been well tested so YMMV in terms of display or timing issues, but from initial testing this does not seem to affect gameplay.
