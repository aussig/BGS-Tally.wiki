## Troubleshooting

### In-game Overlay Doesn't Appear

If the in-game overlay doesn't appear, ensure you've installed the [EDMCOverlay plugin from here](https://github.com/inorton/EDMCOverlay/releases/latest) and restarted EDMC.

Also ensure you have enabled the overlay in the BGS-Tally settings panel:

[[/images/overlay/settings.png| width=500px | alt=Overlay Settings Panel]]

If it still doesn't show up, try restarting EDMC **with the game already running**. This is especially important if you run multiple accounts and switch between the Steam, Frontier and Epic versions of the game - EDMCOverlay can get very confused by this.

### Tick Isn't Detected

Firstly check there _actually has been_ a tick - tick times can sometimes vary wildly so the tick may not have happened when you think it should. The easiest way to check is to hit [this page on EliteBGS](https://elitebgs.app/tick) and check the last column in the top row: _Last Updated At (UTC)_ - this gives the latest tick date and time using in-game time, so compare this time with the in-game clock.

If there has definitely been a tick, and you are running v1 of BGS-Tally, you need to jump to another system before it will be detected.  If you are running v2 or later, it should check every minute, but because of caching please leave up to 5 minutes before reporting this as a bug.
