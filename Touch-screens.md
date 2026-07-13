## Before we begin
This page is about physical touchscreen monitors connected over HDMI/DisplayPort. No support will be provided for the following:
* Wireless display projection
* Apps for using tablets as a second monitor for PC (SpaceDesk, Duet, etc)
* Local streaming services like Moonlight

## Touch screens in supported games

### Reflec Beat

RB cabs use an IR grid; spice will translate Windows touch input into IR grid input. Since the game engine still uses IR grid logic, you may observe dropped inputs when doing two or more simultaneous holds: as explained on [Known Issues page](https://github.com/spice2x/spice2x.github.io/wiki/Known-issues#reflec-beat).

While RB cabs technically use a 27" monitor, the visible gameplay area is only about 21 inches (54cm diagonal).

If your monitor is larger than 21", you can use the combination of `Screen Resize` feature and `RB Scale Touch Input (-rbscaletouch)` to match the cab dimensions. Do note that the screen resolution varies depending on the version (Reflesia is 768x1280, Volzza 2 is 1080p) so you may need to use `Screen Resize Config Path (-resizecfgpath)` to store version-specific scaling options.

The game is playable on smaller screens, but at some point the touch targets will be too small, so you want at least 15" or so.

RB requires you to do upward flick motions, which often fails to register when playing with capacitive touch screens. The game engine expects a long & quick swipe motion, which is possible on IR grids with high poll rate, but more difficult to detect on capacitive screens.

If you have trouble getting your touchscreen to work, try enabling `-wintouch` which disables touch over raw input API and instead relies on Windows pointer window messages.

As mentioned in the known issues pages, there are couple quirks to keep in mind:
* For whatever reason, touch screen test in I/O test menu doesn't properly align the touch; they come off on the edges. You can ignore it.
* On the title screen and menus, you'll only see a "glow" animation on the first touch point (i.e., menus don't support multi-touch).
 * If your touchscreen is not 16:9, turn on `-wintouch` option to fix touch coordinates not matching up with the screen. [Issue 697](https://github.com/spice2x/spice2x.github.io/issues/697). This may or may not work, depending on what graphics scaling option is in use.

### BeatStream, Nostalgia
These cabs have 32" capacitive touch screens, although they're perfectly playable on smaller ones.

The games will use Windows touch API directly, and makes some assumptions about how often touch points can be retrieved. If your touchscreen fails to work with this (e.g., fails to register holds or swipes), try enabling `-touchemuforce`.

### Jubeat
Jubeat cabs are **not** touch screens, rather 16 acrylic squares that act as buttons, hovering above a monitor.  However, spice will let you play the game with a touch screen by translating touches into button presses.

Cab monitor is about 26-27 inches, and each acrylic button is 65mm x 65mm. The game is still perfectly playable on smaller screens.

If your touchscreen is not 16:9, turn on `-wintouch` option to fix touch coordinates not matching up with the screen. [Issue 697](https://github.com/spice2x/spice2x.github.io/issues/697)

`JB Legacy Touch Targets (-jubeatlegacytouch)` option can be used to change the behavior when the gaps between buttons are touched. By default (when the legacy option is off), touching the gaps will be ignored. When the option is turned on (legacy mode is on), gaps will be divided evenly and register as a button press. For large monitors (22" and higher) leave the option off to prevent mistouches, but for smaller touch monitors (19" and lower) use the legacy option to avoid "dropped" inputs.

 * If your touchscreen is not 16:9, turn on `-wintouch` option to fix touch coordinates not matching up with the screen. [Issue 697](https://github.com/spice2x/spice2x.github.io/issues/697). This may or may not work, depending on what graphics scaling option is in use.

### DANCERUSH

DANCERUSH cabs use a giant IR grid for the dance floor.

spice will let you use Windows touch input devices. Touch screens work, but you probably want a large IR grid.

JUMP motions just require no foot input, but DOWN requires a compatible motion camera which spice does not hook.

### For IIDX / SDVX subscreen

You can get touch monitors that are much cheaper and smaller instead of the ones listed below - see [this page](https://github.com/spice2x/spice2x.github.io/wiki/Configuring-touch-screens-as-subscreen) for more information.

## Data points of touch screen monitors for touch-based rhythm games

(This page is combination of info from other sites)

Measured measured with [mouserate application](https://www.softpedia.com/get/System/System-Miscellaneous/Mouse-Rate-Checker.shtml#:~:text=Mouse%20Rate%20Checker%20is%20a%20lightweight%20piece%20of,are%20using%20tools%20or%20games%20with%20high-frame%20rates.).

If you have new data point, please file a doc bug.

> [!TIP]
> For games like **beatstream and reflec beat**, you want something close to 200Hz.

### Dell S2240T

* 2013 Manufacturing Date: (Unknown month) 200Hz
* 2014 Manufacturing Date:
  * May: 200Hz
  * September: 180Hz
* 2015 Manufacturing Date:
  * February: 200Hz
  * March: 200Hz
  * September: 200Hz
* Late 2016 Manufacturing Date: 140Hz
* Early 2017 Manufacturing Date: 180Hz
* Mid 2017 Manufacturing Date: 140Hz
* February 2018 Manufacturing Date: 180Hz

Note: early S2240T models (2014-2015) seem to have a hardware bug where recent touches get "replayed" if there are many rapid touches in a row, which can be a major issue for Jubeat.

### Dell S2340T (S2340Tt)

* Oct 2012 Manufacturing Date: 180Hz

### Dell P2314T

* November 2015 Manufacturing Date: 60Hz

### Dell P2418HT

* May 2018 Manufacturing Date: 60Hz

### Iiyama T2336MSC

* Revision B1: 180Hz

### Philips 242B9T

* August 2021: 130Hz

### ViewSonic TD2223 / TD2423 / TD2423D (IR touch monitor)

* 83Hz, as confirmed by ViewSonic sales/support rep over email.

(As you can notice, monitors made 10+ years ago around the time Windows 8 was released, they had 160Hz+. Newer monitors are usually designed for commercial Point of Sale systems and do not have high refresh rates)

## IR touch overlays

Xintai touch is often recommended by the community. If you have specific models and their poll rates, file a doc bug.
 