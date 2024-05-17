## Reviewing your BGS and Thargoid War Activity

Your activity is separated into the current session (activity since the last tick) and previous sessions.

Each of these is shown in its own window - access them both from the main EDMC window:

[[/images/basic-use/1.png| width=340px | alt=BGS Tally Main Buttons]]

The panel also shows whether the plugin is currently active, and also when the last tick was.


### Activity Window

The current and previous activity windows work in exactly the same way.

#### Tabs and Title

At the top of the window are a set of tabs, one for each system you have visited during the session. Flip between systems by clicking the tabs.

[[/images/basic-use/2.png| width=500px | alt=BGS Tally Activity Window Tabs]]

The tabs have indicators alongside the system title:

* [[/images/basic-use/tab_active_disabled.png| width=13px | alt=Tab Active Disabled]] - You have logged BGS activity in the system but are not reporting it
* [[/images/basic-use/tab_active_enabled.png| width=13px | alt=Tab Active Enabled]] - You have logged BGS activity in the system and are reporting it
* [[/images/basic-use/tab_active_part_enabled.png| width=13px | alt=Tab Active Partly Enabled]] - You have logged BGS activity in the system but are only reporting some of it
* [[/images/basic-use/tab_inactive_disabled.png| width=13px | alt=Tab Inactive Disabled]] - You have not logged any BGS activity in the system and reporting is off
* [[/images/basic-use/tab_inactive_enabled.png| width=13px | alt=Tab Inactive Enabled]] - You have not logged any BGS activity in the system and reporting is on
* [[/images/basic-use/tab_inactive_part_enabled.png| width=13px | alt=Tab Inactive Partle Enabled]] - You have not logged any BGS activity in the system and reporting is partly on

Below the tabs are the currently selected system title with a link to view the Inara page for that system. On the right-hand side is a checkbox that allows you to permanently pin this system to the in-game overlay so your work is always displayed in-game (providing you have installed the EDMCOverlay Plugin - [instructions are here](Overlay)).

#### Factions

The factions in the selected system are listed below in a table, with the following columns:

* **State** The state the faction is currently experiencing
* **INF Pri** The primary Influence you have accumulated for this faction through missions. "Primary" means the mission originated for this faction.

    <span style="font-size:0.75em;">_Note that the plugin will honor `INF` values if they are present for completed missions in the player journal. However, if no `INF` value is reported and the faction is in Elections, non-violent mission types are counted and reported. Similarly if no `INF` value is reported and the faction is at War or Civil War, violent mission types are counted and reported._</span>
* **INF Sec** The secondary Influence you have accumulated for this faction through missions. "Secondary" means this was usually influence gained because this was the target (destination) faction for the mission.

    <span style="font-size:0.75em;">_Note that secondary `INF` can be excluded from reports if you wish (see the [Discord](#discord) section below)._</span>
* **Trade Purch** The value of commodities purchased - this is accumulated for the controlling faction of the station where the goods were bought, and tracked and reported against the levels of demand: 🅻 / 🅼 / 🅷.
* **Trade Prof** The +ve or -ve trade profit for this faction - this is accumulated for the controlling faction of the station where the goods were sold, and tracked and reported against the levels of demand: 🆉 / 🅻 / 🅼 / 🅷 (🆉 is zero demand, i.e. when you sell cargo that the market doesn't list).
* **Trade BM Prof** The +ve or -ve Black Market trade profit for this faction - this is accumulated for the controlling faction of the station where the goods were sold.
* **BVs** Accumulated Bounty Vouchers handed in for the faction.
* **Expl** Exploration data sold - this is accumulated for the controlling faction of the station where the data was sold.
* **CBs** Combat Bonds handed in for the faction.
* **Fails** Missions failed for the faction.
* **Murders** On-foot and ship murders for the faction.
* **Scens** Megaship and Space Installation scenarios won for the faction.

    <span style="font-size:0.75em;">_Note that the plugin will attempt to automatically determine megaship scenarios and count them. However, there is no way of knowing whether you have won a scenario, so we assume you'll win and count the megaship scenario if you fight there. Space installation scenarios must be tallied manually by you because they are not included in Elite's Player Journal, so there is no way of automatically working out whether they have been fought at._</span>
* **Space CZs** Low, Medium and High in-space Conflict Zones completed for the faction.

    <span style="font-size:0.75em;">_Note that the plugin will attempt to automatically determine the type of in-space CZs and count them. However, there is no way of knowing whether you have won a CZ, so we assume you'll win and count the CZ if you fight there._</span>
* **On-foot CZs** Low, Medium and High on-foot Conflict Zones completed for the faction.

    <span style="font-size:0.75em;">_Note that the plugin will attempt to automatically determine the type of on-foot CZs and count them. However, there is no way of knowing whether you have won a CZ, so we assume you'll win and count the CZ if you fight there._</span>

If you have fought at on-foot CZs, the settlement names are listed below the faction.

Some of the above have manual controls for adjusting your count. In the case of in-space installation scenarios, manual is currently the only way to tally them. In the case of `INF`, the game can be inaccurate when calculating it (for example, none is logged when doing missions for NPCs standing in stations, and -ve INF is sometimes not associated with a faction for some mission types) so this allows you to tweak the tally.


#### Discord

[[/images/basic-use/3.png| width=500px | alt=BGS Tally Discord Report]]

The Discord report builds up in this panel as you accumulate activity. The Discord text includes formatting that means the message is coloured when shown in Discord, and this colouring is simulated in the preview panel.

[[/images/basic-use/4.png| width=500px | alt=BGS Tally Checkboxes]]

Each faction in the table has a check-box alongside, which can be used to omit this faction from the Discord report. If all factions are switched off, the whole system is omitted.

> [!WARNING]
> The above checkboxes only exclude the factions from the **Discord report**. If you have [set up an API connection](API-Setup) then all data is sent via the API, irrespective of the checkboxes.

There is also a 'notes' field for your own comments and text, which will be included in the Discord report:

[[/images/basic-use/5.png| width=500px | alt=BGS Tally Notes Field]]

There are five settings for adjusting the report:

[[/images/basic-use/6.png| width=500px | alt=BGS Tally Discord Settings]]

* The _Abbreviate Faction Names_ option, when enabled abbreviates all faction names to their initials.
* The _Show Detailed INF_ option, when enabled adds a detailed breakdown into your INF reports, split by each mission reward level ➊, ➋, ➌, ➍, ➎.
* The _Include Secondary INF_ option, when enabled includes secondary INF in the report and adds 🅟 and 🅢 markers to your primary and secondary INF (secondary INF is influence gathered by the destination faction of missions, as opposed to the originating faction).
* The _Show Detailed Trade_ option, when enabled adds a detailed breakdown of your trade purchases and profit, split by supply / demand level at the market 🆉 / 🅻 / 🅼 / 🅷 (zero, low, medium, high).
* The _Report Newly Visited System Activity By Default_ option, when enabled will always report all activity in all systems you visit, but when disabled will initially switch off reporting in any new systems you visit (your work is not lost - reporting can later be manually switched back on for those systems if you wish).

#### Reporting your BGS and Thargoid War Activity

If you have set up a Discord webhook in the settings, you will see two buttons at the bottom of the activity windows:

[[/images/basic-use/7.png| width=500px | alt=BGS Tally Discord Buttons]]

The _Copy to Clipboard_ button does just that - copies the contents of the Discord report field into your clipboard so you can then paste it manually into a channel. Note that this uses the legacy 'text only' post format.

The _Post to Discord_ button automatically posts your activity to the BGS and TW Discord channels associated with the webhook(s) in the settings. This button will not appear if you have not set up any webhooks. [More information on setting up Discord webhooks is available here &rarr;](Discord-Server-Setup).

Alongside the _Post to Discord_ button there is a drop-down allowing you to choose whether to post only BGS, only TW or all activity.

[[/images/basic-use/report.png| width=500px | alt=Discord Post]]

If you have already posted in the same session, your previous Discord message will be automatically updated to reflect your latest BGS work, and Discord will show the message as _edited_.


## Reviewing Targeted Commanders

BGS-Tally tracks interactions with other CMDRs in game, when one of the following happens:

* You target another commander (only in their own ship, not a taxi / dropship)
* You receive a friend request
* You add a friend
* You are interdicted by a commander
* You receive a message from a commander in local chat
* You are invited to a team
* You are killed by a CMDR
* You are killed by a team

Access the list of tracked commanders from the main EDMC window:

[[/images/basic-use/8.png| width=347px | alt=Targeted CMDR Button]]

### Commander List Window

The CMDRs are presented in a list, showing some information about the CMDR as well as where, how and when you interacted with them:

[[/images/basic-use/9.png| width=500px | alt=Targeted CMDR List Window]]

#### Commander Details

When you select a CMDR, some further information is shown at the bottom:

[[/images/basic-use/10.png| width=500px | alt=CMDR Info]]

Some of this information is automatically gathered from [Inara](https://inara.cz/elite). If the CMDR has an Inara profile, a link is shown which will take you straight there. If the CMDR is in a squadron that has an Inara profile, another link is shown which will take you there.

#### Actions Available for a Commander

[[/images/basic-use/11.png| width=500px | alt=CMDR action buttons]]

With a CMDR or multiple CMDRs selected, three buttons become available at the bottom of the window:

* The _Delete_ button allows you to remove this record, if you are not interested in a specific CMDR. Note that any CMDR interactions older than 90 days are automatically removed.
* With a single CMDR selected, the _Post CMDR to Discord_ button automatically posts full information about them to the Discord channel associated with the webhook in the settings. This button will not appear if you have not set up the webhook. [More information on setting up the Discord webhook is available here &rarr;](Discord-Server-Setup).
* With multiple CMDRs selected, the _Post CMDR List to Discord_ button posts a concise list containing abbreviated information for all selected CMDRs.
* The _Copy to Clipboard_ button copies the selected CMDR information to the clipboard.

## Reviewing Fleet Carrier Buy and Sell Orders

If you own a Fleet Carrier, BGS-Tally can automatically track your commodity buy and sell orders and your bartender materials buy and sell orders. These are tracked in a separate window - access this from the main EDMC window:

[[/images/basic-use/12.png| width=500px | alt=Fleet Carrier Button]]

To enable this button, ensure 'Enable Fleetcarrier CAPI Queries' is ticked in the 'Configuration' tab of the EDMC Settings panel, ensure you have authenticated EDMC with your Frontier account, and visit your Fleet Carrier management screen in-game.

### Fleet Carrier Window

Your fleet carrier buy and sell orders are shown, as well as the location of your Fleet Carrier and the docking permission set:

[[/images/basic-use/13.png| width=500px | alt=Fleet Carrier Info]]

The _Post to Discord_ button automatically posts this information to the Discord channel associated with the Fleet Carrier webhook in the settings. This button will not appear if you have not set up the webhook. [More information on setting up the Discord webhook is available here &rarr;](Discord-Server-Setup).

The _Copy to Clipboard_ button copies your fleet carrier information and buy and sell orders to the clipboard.


[Next: The In-game Overlay &rarr;](Overlay)