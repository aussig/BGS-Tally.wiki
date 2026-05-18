## Reviewing your BGS and Thargoid War Activity

Your activity is separated into the current session (activity since the last tick) and previous sessions.

Each of these is shown in its own window - access them both from the main EDMC window:

[[/images/basic-use/activity-buttons.png| width=340px | alt=BGS Tally Main Buttons]]

The panel also shows whether the plugin is currently active, and also when the last tick was.


### Activity Window

The current and previous activity windows work in exactly the same way.

#### Tabs and Title

At the top of the window are a set of tabs, one for each system you have visited during the session. Flip between systems by clicking the tabs.

[[/images/basic-use/system-tabs.png| width=500px | alt=BGS Tally Activity Window Tabs]]

The tabs have indicators alongside the system title:

* [[/images/basic-use/tab_active_disabled.png| width=13px | alt=Tab Active Disabled]] - You have logged BGS activity in the system but are not reporting it
* [[/images/basic-use/tab_active_enabled.png| width=13px | alt=Tab Active Enabled]] - You have logged BGS activity in the system and are reporting it
* [[/images/basic-use/tab_active_part_enabled.png| width=13px | alt=Tab Active Partly Enabled]] - You have logged BGS activity in the system but are only reporting some of it
* [[/images/basic-use/tab_inactive_disabled.png| width=13px | alt=Tab Inactive Disabled]] - You have not logged any BGS activity in the system and reporting is off
* [[/images/basic-use/tab_inactive_enabled.png| width=13px | alt=Tab Inactive Enabled]] - You have not logged any BGS activity in the system and reporting is on
* [[/images/basic-use/tab_inactive_part_enabled.png| width=13px | alt=Tab Inactive Partle Enabled]] - You have not logged any BGS activity in the system and reporting is partly on

Below the tabs are the currently selected system title with links to view the system on Inara and on EDGIS.

[[/images/basic-use/system-links.png| width=500px | alt=BGS Tally Activity Window Links]]

On the right-hand side is a checkbox that allows you to permanently pin this system to the in-game overlay so your work is always displayed in-game (providing you have installed the EDMCOverlay Plugin - [instructions are here](Overlay)).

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
* **Space CZs** Low, Medium and High in-space Conflict Zones completed for the faction, as well as side objectives for Capital ships, spec ops wings, enemy captains and enemy propaganda wings.

    <span style="font-size:0.75em;">_Note that the plugin will attempt to automatically determine the type of in-space CZs and count them. However, there is no way of knowing whether you have won a CZ, so we assume you'll win and count the CZ if you fight there. Also note the following on side objectives:_
    * <span style="font-size:0.75em;">_Capital ship defeats 👑 should be 100% reliable_</span>
    * <span style="font-size:0.75em;">_Spec ops wing kills 🔠 are tallied as soon as BGS-Tally finds the **first detectable kill** in the spec ops wing. This may not be the first spec ops kill you make because the order of events logged by the game is not predictable, so we need to tally as soon as we spot a kill. Just make sure you finish off those spec ops wings CMDRs!_</span>
    * <span style="font-size:0.75em;">_Enemy captain kills 👨‍✈️ will sometimes be tallied and sometimes not, for the same reason._</span>
    * <span style="font-size:0.75em;">_Enemy propagandist wing kills ✒️ are also tallied as soon as BGS-Tally spots the **first detectable kill** in the propagandist wing, for the same reason._</span>
* **On-foot CZs** Low, Medium and High on-foot Conflict Zones completed for the faction.

    <span style="font-size:0.75em;">_Note that the plugin will attempt to automatically determine the type of on-foot CZs and count them. However, there is no way of knowing whether you have won a CZ, so we assume you'll win and count the CZ if you fight there._</span>

If you have fought at on-foot CZs, the settlement names are listed below the faction.

Some of the above have manual controls for adjusting your count:

* In the case of in-space installation scenarios, manual is currently the only way to tally them.
* In the case of `INF`, the game can be inaccurate when calculating it (for example, none is logged when doing missions for NPCs standing in stations, and -ve INF is sometimes not associated with a faction for some mission types). Note that the manual INF adjusters are applied _after_ any automatically tallied INF, so they will show '0' even if you have handed in some missions.
* In the case of `Expl`, the game sometimes simply doesn't log it, so this allows you to tweak the tally.


#### Discord

[[/images/basic-use/discord-preview.png| width=500px | alt=BGS Tally Discord Report]]

The Discord report builds up in this panel as you accumulate activity. The Discord text includes formatting that means the message is coloured when shown in Discord, and this colouring is simulated in the preview panel.

[[/images/basic-use/faction-checkboxes.png| width=500px | alt=BGS Tally Checkboxes]]

Each faction in the table has a check-box alongside, which can be used to omit this faction from the Discord report. If all factions are switched off, the whole system is omitted.

> [!WARNING]
> The above checkboxes only exclude the factions from the **Discord report**. If you have [set up an API connection](API-Setup) then all data is sent via the API, irrespective of the checkboxes.

There is also a 'notes' field for your own comments and text, which will be included in the Discord report:

[[/images/basic-use/discord-notes.png| width=500px | alt=BGS Tally Notes Field]]

There are six settings for adjusting the report:

[[/images/basic-use/discord-options.png| width=500px | alt=BGS Tally Discord Settings]]

* The _Abbreviate Faction Names_ option, when enabled abbreviates all faction names to their initials.
* The _Show Detailed INF_ option, when enabled adds a detailed breakdown into your INF reports, split by each mission reward level ➊, ➋, ➌, ➍, ➎.
* The _Include Secondary INF_ option, when enabled includes secondary INF in the report and adds 🅟 and 🅢 markers to your primary and secondary INF (secondary INF is influence gathered by the destination faction of missions, as opposed to the originating faction).
* The _Show Detailed Trade_ option, when enabled adds a detailed breakdown of your trade purchases and profit, split by supply / demand level at the market 🆉 / 🅻 / 🅼 / 🅷 (zero, low, medium, high).
* The _Report Newly Visited System Activity By Default_ option, when enabled will always report all activity in all systems you visit, but when disabled will initially switch off reporting in any new systems you visit (your work is not lost - reporting can later be manually switched back on for those systems if you wish).
* The _Show Powerplay Merits Gained_ option, when enabled includes your Powerplay merits for this tick.

#### Reporting your BGS and Thargoid War Activity

If you have set up a Discord webhook in the settings, you will see two buttons at the bottom of the activity windows:

[[/images/basic-use/discord-buttons.png| width=500px | alt=BGS Tally Discord Buttons]]

The _Copy to Clipboard_ button does just that - copies the contents of the Discord report field into your clipboard so you can then paste it manually into a channel. Note that this uses the legacy 'text only' post format.

The _Post to Discord_ button automatically posts your activity to the BGS and TW Discord channels associated with the webhook(s) in the settings. This button will not appear if you have not set up any webhooks or if you have not set a user name to post to Discord as. [More information on setting up Discord webhooks is available here &rarr;](Discord-Server-Setup).

Alongside the _Post to Discord_ button there is a drop-down allowing you to choose whether to post only BGS, only TW or all activity.

[[/images/basic-use/report.png| width=500px | alt=Discord Post]]

If you have already posted in the same session, your previous Discord message will be automatically updated to reflect your latest BGS work, and Discord will show the message as _edited_.

[Next: Using the Plugin for Colonisation tracking &rarr;](Usage-‐-Colonisation-Tracking)