## Colonisation

The Colonisation feature was inspired by [DaftMav's Colonisation spreadsheet](https://docs.google.com/spreadsheets/d/1jsZOzNJSnPIWlU88puOc9gQXvsw-MGp8meoQ6k-Yj-Y/copy?usp=sharing) and [Kajoj's Colonisation plugin](https://forums.frontier.co.uk/members/kajoj.311207/https://github.com/karolnowacki/edmc-colonisation-plugin/).

DaftMav's spreadsheet is excellent for planning and Kajoj's plugin is great for tracking commodity deliveries. BGS-Tally Colonisation brings both features together, and adds a few extras. It's built as part of BGS-Tally because that already tracks carrier cargo, market data, and provides a range of other utilities capabilities.

### Features

Its purpose is to enable the planning, and tracking, of Colonisation activities. To that end it provides two main views: system planning and build progress tracking.

#### Planning

Accessed from a Colonization icon this creates a window that

* Has a tab for each system with a row for each base.
* Tab icons indicate current progress and tracking state.
* Retrieves system bodies, population, economy, and security information from EDSM and displays it.
* Provides detailed list of system bodies and their features.
* Provides a table of all base types, their costs, benefits and system effects.
* Notes can be recorded for each plan.
* Each build row shows tier point cost/reward, prerequisites, commodity cost, pad size, economy, and system impacts of the base.
* Automatically identifies new systems and bases when you visit them.
* Totals the system impacts for all planned and completed builds.
* Progress tracking can be turned on and off for each build.

#### Progress

Displayed in the ED:MC window only if builds are being tracked.

* Lists required commodities sortable alphabetically or by category as station markets do.
* Togglable between showing all commodities or just those still required.
* Shows required and remaining quantities in tonnes, ship loads, or percentage.
* Displays carrier and ship cargo quantities sortable by tonnes, trips, or percentage.
* When docked at a station highlights commodities available at that station.
* Indicates when a commodity has been fully delivered or purchased (on carrier or ship).
* Left clicking on the build name copies a discord formatted string of requirements to the clipboard
* Left clicking on a commodity links to Inara commodity search for nearest source, right clicking copies the commodity name to the clipboard.
* Commodities are colour coded.
   * UI Default – more of this commodity is still required.
   * Gray – commodity has been fully delivered.
   * Green – there is sufficient on the carrier plus in the cargo hold.
   * Bold Green – there is sufficient in the cargo hold.
   * Blue – this market sells the commodity.
   * Bold – this market sells the commodity and you have cargo space.

### Planning
In the planning window you can plan out multiple system builds seeing their effects on the system as well as their requirements.

![Planning](https://github.com/user-attachments/assets/323d2f9f-8912-4654-aa29-7dfde5fd505f)

#### Creating a plan
1. The "+" icon let's you name and create a new plan, give it a name and optionally which system it is for.
1. Each plan tab has its name and an icon indicating the current state of the plan (in progress, outstanding planned builds, complete).
1. If the name of the star system has been entered Colonisation will retrieve information about the system from EDSM and track its progress.
1. Plans can be modified, renamed, and deleted.
1. The plan tab includes the number of system bodies, population, economy, and security information if available.
1. The bodies popup provides a detailed list of all the system bodies and their types.
1. The notes popup enables the keeping of records, thoughts and ideas.
1. The base types popup provides detailed information about each possible base to aid in planning.
1. Tracking, base type, name, and body are user entered while the remaining columns are calculated automatically.
1. Selecting or clearing the base type will add or remove a build.
1. Once a build is completed the tracking status, type, name and body become read only.
1. Clicking on the status will toggle it between planned and completed allowing manual modifications to builds.
1. When you visit a completed base, colonisation ship, or a construction depot the system will automatically read and update the current status and progress of the corresponding build.
1. Details of all the columns are described in detail in the legend popup.

### Tracking

Shows the commodity requirements and current progress in the main ED:MC window.

![progress](https://github.com/user-attachments/assets/835c8412-73e5-498f-a6b5-9da0af2930a8)

The commodity requirements for builds that in progress or that you choose to track will be displayed in the main ED:MC window.

What is displayed is configurable as follows.

1. The green left and right arrow icons cycle through your tracked builds.
1. If you have more than one build an "all" option is added.
1. The details icon cycles between the level of detail shown – all commodities, those left to be delivered, those still to be purchased, and none.
1. The table headings are also clickable:
   1. Commodities – cycles the sort order between alphanumeric, category and default. In default mode the order will be alphanumeric except when looking at a commodity market when it will automatically switch to category order to better match the market's ordering.
   1. Required – cycles between tonnes required, needed, and cargo loads.
   1. Delivered - cycles between tonnes delivered, to buy (remaining amount minus quantity in cargo and on carrier), and cargo loads.
   1. Cargo – cycles between tonnes required, needed, and cargo loads.
   1. Carrier – cycles between tonnes required, needed, and cargo loads.

It should be noted that the commodity list is capped at 20 rows (no single build requires more than 19 different commodities) to avoid it becoming excessively long.
ED:MC limits how often the Frontier CAPI can be queried and the API itself can return out of date information so the carrier cargo can get out of date especially if you have multiple commanders loading or unloading your carrier. Visiting your carrier commodity trading configuration may bring it up to date.

[Next: Using the Plugin for CMDR tracking &rarr;](Usage-‐-Commander-Tracking)