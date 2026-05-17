
Currently, unless you have the exact monitor requirements, the recommended way to play is via windowed + `Arena Single Window` option.

## Fullscreen

Cabinet requires the following:

* HDMI -> 4K landscape, primary monitor
* DP port 0 -> LEFT monitor, 1080p portrait
* DP port 1 -> RIGHT monitor, 1080p portrait
* DP port 2 -> SMALL monitor (subscreen / touch screen), 800x1280 portrait

The port number depends on your GPU so YMMV.

We currently do not provide hooks to make the fullscreen experience better than the cabinet default.

## Windowed

By default, the game will enable debug mode that lays out 4 windows on a single monitor.

If you turn on `GITADORA Arena Single Window (-gdonewindow)` option, spice will launch only the main window. Subscreen can be accessed via the overlay. LEFT and RIGHT windows are not shown.

You can use scaling options in spicecfg - such as `Window Border Style` and `Window Size` options to make the window borderless fullscreen.

