## Reviewing your BGS Activity

Your activity is separated into the current session (activity since the last tick) and previous session (activity the last time you played before the current tick).

Each of these is shown in its own window - access them both from the main EDMC window:

[[/images/basic-use/1.png| width=500px | alt=BGS Tally Main Buttons]]

The panel also shows whether the plugin is currently active, and also when the last tick was.


### Activity Window

The current and previous activity windows work in exactly the same way.

#### Tabs

At the top of the window are a set of tabs, one for each system you have visited during the session. Flip between systems by clicking the tabs.

[[/images/basic-use/3.png| width=500px | alt=BGS Tally Activity Window Tabs]]

#### Factions

The factions in the selected system are listed below in a table, with the following columns:

* **State** The state the faction is currently experiencing
* **INF Pri** The primary Influence you have accumulated for this faction through missions. "Primary" means the mission originated for this faction.
* **INF Sec** The secondary Influence you have accumulated for this faction through missions. "Secondary" means this was usually INF gained because this was the target (destination) faction for the mission.
* **Trade Purch** The value of commodities purchased - this is accumulated for the controlling faction of the station where the goods were bought.
* **Trade Prof** The +ve or -ve trade profit for this faction - this is accumulated for the controlling faction of the station where the goods were sold.
* **Trade BM Prof** The +ve or -ve Black Market trade profit for this faction - this is accumulated for the controlling faction of the station where the goods were sold.
* **BVs** Accumulated Bounty Vouchers handed in for the faction.
* **Expl** Exploration data sold - this is accumulated for the controlling faction of the station where the data was sold.
* **Exo** Exobiology data sold - this is accumulated for the controlling faction of the station where the data was sold (Note that Exo data is not currently thought to have any impact on the BGS, but it's here for reference and future-proofing).
* **CBs** Combat Bonds handed in for the faction.
* **Fails** Missions failed for the faction.
* **Murders** Faction ships killed.
* **Scens** Megaship and Space Installation scenarios won for the faction.
* **Space CZs** Low, Medium and High in-space Conflict Zones completed for the faction.
* **On-foot CZs** Low, Medium and High on-foot Conflict Zones completed for the faction.

If you have fought at on-foot CZs, the settlement names are listed below the faction.

Some of the above have manual controls for adjusting your count. In the case of in-space CZs, manual is currently the only way to tally them. In the case of INF, the game can be inaccurate when calculating +INF (for example, none is logged when doing missions for NPCs standing in stations) so this allows you to tweak the tally.

#### Discord

[[/images/basic-use/4.png| width=500px | alt=BGS Tally Discord Report]]

The Discord report builds up in this panel as you accumulate activity. The Discord text includes formatting that means the message is coloured when shown in Discord.

There are two settings for adjusting the report:

[[/images/basic-use/5.png| width=500px | alt=BGS Tally Discord Report]]

The first abbreviates all faction names to their initials, while the second allows you to exclude all secondary INF from the report if you wish.


## Reporting your BGS Activity

If you have set up a Discord webhook in the settings, you will see two buttons at the bottom of the activity windows:

[[/images/basic-use/6.png| width=500px | alt=BGS Tally Discord Buttons]]

The _Copy to Clipboard_ button does just that - copies the contents of the Discord report field into your clipboard so you can then paste it manually into a channel.

The _Post to Discord_ button automatically posts your activity to the Discord channel associated with the webhook in the settings.

[[/images/basic-use/7.png| width=500px | alt=Discord Post]]

If you have already posted in the same session, your previous Discord message will be automatically updated to reflect your latest BGS work.
