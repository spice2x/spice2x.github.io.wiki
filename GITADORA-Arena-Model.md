
Currently, unless you have the exact monitor requirements, the recommended way to play is via windowed + `Arena Single Window` option.

## Fullscreen

Cabinet requires the following:

* HDMI -> 4K landscape, primary monitor
* DP port 0 -> LEFT monitor, 1080p portrait
* DP port 1 -> RIGHT monitor, 1080p portrait
* DP port 2 -> SMALL monitor (subscreen / touch screen), 800x1280 portrait

The port number depends on your GPU so YMMV.

In nightly builds with [this change](https://github.com/spice2x/spice2x.github.io/pull/696): adds a new option `GitaDora Arena Disable Subscreens` which allows you to boot with a single 4K monitor. This also enables the subscreen overlay for the touch panel. This option will be turned on automatically if you have fewer than 4 monitors.

## Windowed

By default, the game will enable debug mode that lays out 4 windows on a single monitor.

If you turn on `GitaDora Arena Disable Subscreens (-gdonewindow)` option, spice will launch only the main window. Subscreen can be accessed via the overlay. LEFT and RIGHT windows are not shown.

You can use scaling options in spicecfg - such as `Window Border Style` and `Window Size` options to make the window borderless fullscreen.

