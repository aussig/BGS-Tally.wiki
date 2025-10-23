## In-game Overlay

If you have enabled the in-game overlay ([see here for instructions](Installation#step-9---optionally-install-the-edmcoverlay-plugin)), then BGS-Tally will display some useful information overlaid on your cockpit display.

Note that the in-game overlay is purely informational and optional - BGS-Tally will work fine if you choose not to use the overlay.

If you find that the overlay is not showing up, try launching EDMC **after** launching the game but **before** selecting an option from the game main menu.

### Enabling the Overlay

The overlay functionality can be enabled / disabled in the BGS-Tally settings panel, and individual panels can be enabled / disabled:

[[/images/overlay/settings.png| width=500px | alt=Overlay Settings Panel]]

### Current Tick

[[/images/overlay/current-tick.png| width=422px | alt=Current Tick Overlay]]

The current tick time is continuously displayed in the top-right corner of the window, in white text.

### Tick Messages

If the predicted time of the next tick is within the next hour, then a warning will flash in yellow below the current tick time:

[[/images/overlay/upcoming-tick.png| width=422px | alt=Upcoming Tick Overlay]]

If the predicted time of the next tick is passed and within the last hour, a warning will flash in orange below the current tick time:

[[/images/overlay/overdue-tick.png| width=422px | alt=Overdue Tick Overlay]]

If the predicted time of the next tick is passed by more than an hour, a warning will flash in red below the current tick time:

[[/images/overlay/very-overdue-tick.png| width=422px | alt=Very Overdue Tick Overlay]]

When a new tick is detected, this will show in green below the current tick time:

[[/images/overlay/detected-tick.png| width=422px | alt=Detected Tick Overlay]]

### Activity Log Indicator

This indicator will flash briefly on screen whenever you complete any BGS or TW work.

### System Activity Panel

This panel shows for 30 seconds whenever you complete any BGS, Thargoid War or Powerplay work. You can also 'pin' one or more systems to display all the time by choosing 'Pin system to overlay' in the activity window for that system. It will display a summary of work for the system affected (not necessarily the system you are currently in).

[[/images/overlay/system-activity.png| width=384px | alt=System Activity Overlay]]

### Thargoid War Progress Panel

This panel displays whenever you are in a system where progress is being tracked towards a TW objective. It shows a simple progress bar with the purple bar representing progress.

[[/images/overlay/tw-progress.png| width=384px | alt=Thargoid War Progress Overlay]]

### Conflict Zone Mis-targeting Warning Panel

This panel displays when you are fighting in a space conflict zone and accidentally target a friendly ship. BGS-Tally determines the enemy faction by the first kill you make in the CZ so this warning will not show until you have killed at least one ship.

[[/images/overlay/warning-cz-target.png| width=384px | alt=CZ Mis-Target Warning]]

### Colonisation Progress Panel

This panel displays when you have a tracked colonisation build, and by default will show the commodities remaining to be hauled to complete the build. When docked at a market, it switches to show the commodities you need for the build that are also available at the docked market.

### Mission Objectives Panel

This panel displays a list of your currently active missions and targets, with progress towards each (both individual and group). This feature requires you to connect BGS-Tally to a central server that supports Objectives.