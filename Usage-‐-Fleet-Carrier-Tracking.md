## Reviewing Fleet Carrier Buy and Sell Orders

If you own a Fleet Carrier, BGS-Tally can automatically track your carrier status, commodities, materials, location, shipyard, and can plot and track Spansh fleet carrier routes. These are tracked in a separate window - access this from the main EDMC window:

[[/images/basic-use/fc-button.png| width=347px | alt=Fleet Carrier Button]]

To enable this button, ensure 'Enable Fleetcarrier CAPI Queries' is ticked in the 'Configuration' tab of the EDMC Settings panel, ensure you have authenticated EDMC with your Frontier account, and visit your Fleet Carrier management screen in-game.

### Fleet Carrier Window

The fleet carrier window has a overview of your carrier's current status and five tabs for different aspects of the carrier's operation.

[[/images/use-fleet-carrier/overview.png| alt=Fleet Carrier Summary]]

### Summary

The summary tab shows finances, running costs, storage capacity, and the state of the carrier's services.

### Cargo

The cargo tab has a summary of the the carrier's cargo including capacity and values. It also has a complete list of all commodities on board including buy orders, sell orders and prices. The commodity list can be sorted by each of the available columns both ascending and descending.

[[/images/use-fleet-carrier/cargo.png| alt=Fleet Carrier Cargo]]

The _Post to Discord_ button automatically posts information to the Discord channel associated with the Fleet Carrier webhook in the settings. This button will not appear if you have not set up the webhook. [More information on setting up the Discord webhook is available here &rarr;](Discord-Server-Setup). The adjacent dropdown enables selection of which commodities will be posted - Buying, Selling, Both, or All.

The _Copy to Clipboard_ button will copy the commodity list into the past buffer in a discord friendly format.

### Locker

The locker tab works just like Cargo but for the carrier's on foot materials locker and bartender with the same overview and details.

[[/images/use-fleet-carrier/locker.png| alt=Fleet Carrier Locker]]

### Itinerary

The itinerary tab shows the carrier's past and future jumps.

[[/images/use-fleet-carrier/itinerary.png| alt=Fleet Carrier Itinerary]]

The itinerary tab also enables plotting a fleet carrier route to a distant system using the [Spansh Fleet Carrier Router](https://spansh.co.uk/fleet-carrier). Enter the destination system in the _Destination_ field and click _Calculate_. The route will be calculated and shown. After each jump the name of the next system in the route will be put into the paste buffer.

[[/images/use-fleet-carrier/itinerary-2.png| alt=Fleet Carrier Itinerary Route]]

Clicking on any star system in the itinerary (on a route or previously visited) will put that system's name into the paste buffer.

### Shipyard

The shipyard tab lists all the ships in your carrier's shipyard including their name, type, and value. If you are docked away from your carrier it also indicates the time and cost to transfer each ship to your current location.

[Next: The In-game Overlay &rarr;](Overlay)