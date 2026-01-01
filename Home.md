![BGS-Tally Logo](https://repository-images.githubusercontent.com/400106152/2666ea20-1f4d-4dcb-9ece-686c53a78910)

# BGS Tally

This is an EDMC plugin to track and report on your personal Background Simulation (BGS), Colonisation, Powerplay Merits (PP) and Thargoid War (TW) activity in Elite Dangerous. It generates Discord-ready text, summarising your activity for various factions, that can either be copied-and-pasted or posted to Discord either at the click of a button or fully automatically.

[[/images/basic-use/report.png| width=769px | alt=Discord Post]]

BGS-Tally is translated into a number of languages. It will automatically pick up on the language you have set EDMC to run in, if a BGS-Tally translation is available for that language.

## It Tracks BGS Activity

The plugin ***automatically*** tracks the following activities, for each faction in each system, as you play the game:

1. Mission Influence, split by each mission reward level ➊, ➋, ➌, ➍, ➎ and into primary 🅟 and secondary 🅢 if you choose
1. Election / War / CivilWar mission count
1. Total trade purchases, split by demand level at the market 🅻 / 🅼 / 🅷 if you choose
1. Total trade profit, and negative trade loss, split by demand level at the market 🆉 / 🅻 / 🅼 / 🅷 if you choose
1. Black Market trade profit, and negative trade loss
1. Cartographic data sold
1. Bounty Vouchers claimed
1. Combat Bonds claimed
1. Missions Failed
1. Ships murdered
1. On-foot Conflict Zones ⚔️, and names of settlements fought at
1. In-space Conflict Zones fought at, as well as side objectives, with some caveats:
    * Capital ship defeats 👑 should be 100% reliable
    * Spec ops wing kills 🔠 are tallied as soon as BGS-Tally finds the **first detectable kill** in the spec ops wing. This may not be the first spec ops kill you make because the order of events logged by the game is not predictable, so we need to tally as soon as we spot a kill. Just make sure you finish off those spec ops wings CMDRs!
    * Enemy captain kills 👨‍✈️ will sometimes be tallied and sometimes not, for the same reason.
    * Enemy propagandist wing kills ✒️ are also tallied as soon as BGS-Tally spots the **first detectable kill** in the propagandist wing, for the same reason.
1. Megaship Scenarios
1. Search and Rescue hand-in tracking, aggregated across:
    1. Occupied and damaged escape pods
    1. Black boxes
    1. Wreckage components
    1. Personal effects
    1. Political prisoners
    1. Hostages

Also, it allows you to ***manually*** tally up the following activities:

1. Space Installation Scenarios

These can't currently be tracked automatically because the game doesn't provide enough information when entering a Space Installation.

## It Tracks Colonisation Activity

The plugin provides a range of features to enable the management of your Colonisation activities, including:

1. System colonisation planning
    1. Systems and bases
    1. System bodies with population, economy and security
    1. Base types reference with costs, benefits and effects
    1. Build tracking with tier point cost/reward, prerequisites, commodity cost, pad size

1. Progress tracking
    1. Commodities required (togglable to show all), sorted alphabetically or by category
    1. Shows required and remaining quantities in tonnes, ship loads, or percentage
    1. Shows carrier and ship cargo quantities sortable by tonnes, trips, or percentage
    1. When docked, highlights commodities available at that station

1. Full integration with the Raven Colonial online Colonisation management website.

## It Tracks Powerplay Activity

The plugin ***automatically*** tracks your Powerplay merits gained each BGS tick.

## It Tracks Thargoid War Mission Activity

The plugin ***automatically*** tracks the following activities for the 🍀 Thargoid War effort, for each system and station, as you play the game:

1. 🧍 Passenger missions
1. 📦 Cargo missions
1. ⚕️ Injured evacuation missions
1. ❕ Wounded evacuation missions
1. ❗ Critically wounded evacuation missions
1. 🛠️ Reactivation missions
1. Thargoid Massacre Missions for each vessel type (S, C, B, M, H, O)
1. Thargoid vessel kills for each vessel type (R, S, Ba, S/G, C, B, M, H, O)
1. Thargoid Search and Rescue collection and hand-in tracking for:
    1. ⚰️ Occupied and damaged escape pods
    1. 🏮 Bio pods
    1. ⬛ Black boxes
    1. 🌱 Tissue samples

## It Reports Activity To Discord

The plugin allows you to report your activity to a Discord server or servers of your choice at the click of a button, or fully automatically, with separate channels for BGS, PP and TW if you need.

If you prefer to post your activity manually, there is also a quick copy-to-clipboard button for the activity report.

## It Provides a Mission Objectives System

If you run a squadron or group server that supports Objectives, you can set up shared missions that the group can work towards, with specific targets, both for individuals and for the group as a whole.

Missions can include:

* Reconnaissance mission (visit a system)
* Win a war for a faction
* Draw a war for a faction
* Win an election for a faction
* Draw an election for a faction
* Boost the influence of a faction
* Expand a faction from a system
* Reduce the influence of a faction
* Retreat a faction from a system
* Equalise two factions

Multiple missions can be active at any time, and missions can contain one or more targets. All missions are automatically sent to all players in the group and updated dynamically as players contribute.

<span style="font-size:0.75em;">_Note that this feature requires connection to a server that supports Objectives via the BGS-Tally API._</span>

## It Optionally Provides Information In-Game, Overlaid in your Cockpit

If you install either the [EDMCModernOverlay](https://github.com/SweetJonnySauce/EDMCModernOverlay), [EDMCOverlay](https://github.com/inorton/EDMCOverlay) or [edmcoverlay2](https://github.com/pan-mroku/edmcoverlay2) plugins, BGS-Tally provides an in-game overlay displaying:

1. The current galaxy-wide tick time, and alerting you when the next tick is due within an hour
1. The current system tick time for your current system
1. A summary of activity for the affected system when doing BGS, TW or Powerplay work
1. An activity indicator which flashes up briefly when you do any BGS, TW or Powerplay work
1. A Thargoid War progress bar for systems under attack
1. A warning while in space Conflict Zones when you target a friendly vessel
1. Information when you target a CMDR
1. A list of commodities required for your current colonisation build.
1. A list of your current mission objectives <span style="font-size:0.75em;">_Note that this feature requires connection to a server that supports Objectives via the BGS-Tally API._</span>

## It has Other Useful Features

1. Every time you target another commander, receive a friend request, add a friend, are interdicted by a commander, receive a message from a commander in local chat, are invited to a team, are killed by a CMDR or are killed by a team, it stores the details for you to review. If the commander has an Inara profile, and if they are in a squadron and their squadron has an Inara page, links are displayed to take you to those pages on Inara. You can post this information to a Discord channel of your choice.
1. If you own a Fleet Carrier:
    1. It allows you to automatically announce your commodities and materials buy and sell orders, with quantities and prices, to a Discord channel of your choice.
    1. It can automatically report your carrier jumps (and cancelled jumps) to a Discord channel of your choice.
1. It can send your data to a server, for example to aggregate data from all CMDRs in a squadron, or to collate Thargoid War activity across many CMDRs.

[Next: Installation &rarr;](Installation)