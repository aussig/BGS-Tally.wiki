## In-game Overlay

If you have enabled the in-game overlay ([see here for instructions](Installation-and-Setup#step-9---optionally-install-the-edmcoverlay-plugin)), then BGS-Tally will display some useful information overlaid on your cockpit display.

Note that the in-game overlay is purely informational and optional - BGS-Tally will work fine if you choose not to use the overlay.

If you find that the overlay is not showing up, try launching EDMC **after** launching the game.

### Enabling the Overlay

The overlay functionality can be enabled and disabled in the BGS-Tally settings panel:

[[/images/overlay/settings.png| width=500px | alt=Overlay Settings Panel]]

### Current Tick

[[/images/overlay/current-tick.png| width=384px | alt=Current Tick Overlay]]

The current tick time is continuously displayed in the top-right corner of the window, in white text.

### Tick Messages

If the predicted time of the next tick is within the next hour, then a warning will flash in yellow below the current tick time:

[[/images/overlay/upcoming-tick.png| width=384px | alt=Upcoming Tick Overlay]]

If the predicted time of the next tick is passed and within the last hour, a warning will flash in orange below the current tick time:

[[/images/overlay/overdue-tick.png| width=384px | alt=Overdue Tick Overlay]]

If the predicted time of the next tick is passed by more than an hour, a warning will flash in red below the current tick time:

[[/images/overlay/very-overdue-tick.png| width=384px | alt=Very Overdue Tick Overlay]]

When a new tick is detected, this will show in green below the current tick time:

[[/images/overlay/detected-tick.png| width=384px | alt=Detected Tick Overlay]]
