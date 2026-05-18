## BGS / Thargoid War Tracking Issues

### Nothing Appearing in BGS / Thargoid War Activity Window

1. **Ensure that BGSTally is active**:  In _File_ &rarr; _Settings_ &rarr; _BGS-Tally_, ensure _BGS Tally Active_ is ticked.

2. **EDMC and BGSTally must be running while you're playing the game**. i.e. if you forget and launch EDMC later, it won't 'catch up' on your previous activity in-game.

3. Please note that the _Latest Activity_ window **doesn't update while it's open**. You need to close it and reopen to see your latest activity.

4. We always recommend you **run EDMC first, then log into the game**. If you forget and load EDMC later, you don't need to completely quit the game - just exit to the game main menu and back in.

5. Ensure you have actually **done activity that counts for the BGS**. For example, handing in BVs for a faction that isn't present in the system doesn't count for anything.

6. Ensure that **EDMC is picking up Elite's journal file location correctly**: Go to _File_ &rarr; _Settings_ &rarr; _Configuration_ and check the _E:D journal file location_ is pointing to your active game journal.

### Tick Isn't Detected

Firstly check there _actually has been_ a tick - tick times can sometimes vary wildly so the tick may not have happened when you think it should. The easiest way to check is to hit [CMDR Zoy's Detector](http://tick.infomancer.uk/galtick.json) and check the _lastGalaxyTick_ value - this gives the latest tick date and time using in-game time, so compare this time with the in-game clock.

If there has definitely been a tick, and you are running v1 of BGS-Tally, you need to jump to another system before it will be detected.  If you are running v2 or later, it should check every minute, but because of caching please leave up to 5 minutes before reporting this as a bug.

### Cartography Data isn't Tallied

This is a known game bug, where it sometimes simply doesn't log your Cartography sales. Unfortunately there's nothing we can do about this, but the cartography fields are manually editable in the activity windows so you can keep track of it manually when this happens.

### BGS / TW Activity Not Tallied in a System

If you quit EDMC, jump to a new system, then relaunch EDMC, BGS-Tally realises that you are in a new system but it isn't able to get hold of faction or conflict information in this situation. If you haven't visited the system already in the current tick, this can mean BGS and TW activity is not logged correctly.

If you plan to work in the new system, you should jump to another system and back, or re-log to the main menu and back, either of which will properly load up the factions and conflicts.

### Negative INF for Some Mission Types not Tallied

For certain mission types, for example illegal black box collection, the negative INF component of the mission is sometimes not tallied. Unfortunately this is due to an intermittent game bug where it fails to log the target faction. Nothing can be done about this, so the only solution is to tally this -ve INF manually.

### Primary and Secondary INF showing '0' in Activity Table

Manual INF adjusters are applied _after_ any automatically tallied INF, so they will show '0' even if you have handed in some missions. The manual adjusters allow both positive and negative values, so you can decrease the INF for a faction below what has been automatically tallied, if you need.

### Conflict Zone and Scenario Tracking is Unreliable

#### In-Space CZs

BGS-Tally will try to automatically determine the type of in-space CZs and count them. However, the game provides no way of knowing whether you have won a CZ, so **we just assume you'll win** and count the CZ if you fight there. Also note the following on side objectives:
* Spec ops wing kills 🔠 are tallied as soon as BGS-Tally finds the **first detectable kill** in the spec ops wing. This may not be the first spec ops kill you make because the order of events logged by the game is not predictable, so we need to tally as soon as we spot a kill. Just make sure you finish off those spec ops wings CMDRs!
* Enemy captain kills 👨‍✈️ will sometimes be tallied and sometimes not, for the same reason.
* Enemy propagandist wing kills ✒️ are also tallied as soon as BGS-Tally spots the **first detectable kill** in the propagandist wing, for the same reason.
* Tracking of Capital ship defeats 👑 should be 100% reliable

#### On-foot CZs

BGS-Tally will try to automatically determine the type of on-foot CZs and count them. However, the game provides no way of knowing whether you have won a CZ, so **we assume you'll win and count the CZ if you fight there**.  We try to work out the type of CZ (Low / Medium / High) from the value of the Combat Bond issued, but this can be unreliable when fighting in a team and sharing CBs.  Always carefully check and manually adjust your tallies.

#### Megaship Scenarios

BGS-Tally will try to automatically determine megaship scenarios and count them. However, the game does not provide any way of knowing whether you have won a scenario, so **we assume you'll win and count the megaship scenario if you fight there**.

#### Installation Scenarios

Unfortunately the game does not log provide enough information for tracking installation scenarios automatically, so you will need to tally these manually.


## Colonisation Issues

### Empty Red Layouts in Build List

If you are seeing entries in your build list with empty layouts highlighted in red, you will need to set the layouts manually as the game doesn't provide enough information in the journal to populate automatically.

[[/images/troubleshooting/colonisation-empty-layouts.png| width=500px| alt=Colonisation Empty Layouts highlighted in red]]


## Fleet Carrier Issues

### Fleet Carrier Button is Greyed Out

Firstly, please note there is a known issue when playing with multiple accounts / CMDRs. BGS-Tally's Fleet Carrier tracking can get confused between the accounts, this will be fixed in a future version.

For Fleet Carrier tracking functionality to work, you need to do the following:

1. You must be running EDMC 5.8.0 or higher.

2. You must authenticate EDMC with your Frontier account, which happens automatically when you launch EDMC if you're not already authenticated (a web browser opens, asking you to log in).

3. In the _EDMC settings_ &rarr; _Configuration_ tab, you must ensure _Enable Fleetcarrier CAPI Queries_ is ticked.

4. You must own a Fleet Carrier (!).

5. You must visit your Fleet Carrier management screen in-game.

Also, please note that EDMC enforces a 15 minute gap between requests to fetch your Carrier Data, so it will not refresh any quicker than that.

### Fleet Carrier Buy / Sell Orders Not Correct

If your buy or sell orders are not correct, this is most likely because your connection to your Frontier account has expired. You'll need to re-authenticate using Frontier auth, which should pop up in a web browser window when you launch EDMC.

Otherwise, follow the troubleshooting steps in [Fleet Carrier Button is Greyed Out](#fleet-carrier-button-is-greyed-out) above.

### Fleet Carrier Jumps Show 'Unknown' Jumping From System

If the 'From' system is showing as 'Unknown' then this is most likely because your connection to your Frontier account has expired. You'll need to re-authenticate using Frontier auth, which should pop up in a web browser window when you launch EDMC.

Otherwise, follow the troubleshooting steps in [Fleet Carrier Button is Greyed Out](#fleet-carrier-button-is-greyed-out) above.


## Discord Issues

### 'Post to Discord' Button is Greyed Out

To be able to post to Discord, you must:

1. Set up at least one Discord webhook in your BGS-Tally settings. Instructions are [here &rarr;](Basic-Setup#step-4---optionally-enable-discord-integration).
2. Set a Discord username in your BGS-Tally settings. Instructions are [here &rarr;](Basic-Setup#step-5---set-discord-username).


## Overlay Issues

### In-game Overlay Doesn't Appear

1. If the in-game overlay doesn't appear, ensure you've installed the [EDMCOverlay plugin from here](https://github.com/inorton/EDMCOverlay/releases/latest) and restarted EDMC.

2. Also ensure you have enabled the overlay in the BGS-Tally settings panel:

    [[/images/overlay/settings.png| width=500px | alt=Overlay Settings Panel]]

3. The Overlay requires Elite Dangerous to be running in either "Windowed" or "Borderless Fullscreen" modes.

4. If it still doesn't show up, try restarting EDMC **with the game already running and at the main menu**. This is especially important if you are running Windows 11 or if you run multiple accounts and switch between the Steam, Frontier and Epic versions of the game - EDMCOverlay can get very confused by this.

### In-game Overlay Shows a Solid Red Block

This is the urgent warning message, which should be black text on a red background, but due to a bug in EDMCOverlay, it doesn't always draw the text so ends up showing a solid red block. This is an intermittent error.


## Objectives Issues

### Objectives / Missions Button is Greyed Out

Objectives are sent to BGS-Tally from a server, so this button is only available when you connect to a server that supports them. If you want to take advantage of this feature, you'll need to set up a server yourself that implements [BGS-Tally API v1.6.0](API) or above, or be part of a player group or squadron that runs a compatible server.


## Reporting a Bug if your Issue Isn't Covered Here

If you've tried the solutions above and still think you have found a bug, I'm available for chat on [the BGS-Tally Discord server](https://discord.gg/YDNVtjPnnm) or the EDCD Community Developers and Elite Kode Discord servers (user `Aussi`), or you can raise a bug here on GitHub in the [Issues](https://github.com/aussig/BGS-Tally/issues) area - please attach the following files to help with diagnosing the problem:

1. `EDMarketConnector-debug.log` - The folder containing this file can be found quickly by going to _Help_ &rarr; _Open Log Folder_ in EDMC.
2. `EDMarketConnector.log` - Found in the same folder.
3. `%USERPROFILE%\Saved Games\Frontier Developments\Elite Dangerous\Journal.[latest date/time].log` - The folder containing this file can be found quickly by going to _File_ &rarr; _Settings_ &rarr; _Configuration_ in EDMC and looking at the file path shown in the _E:D journal file location_ box.