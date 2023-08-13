## Initial Installation

> **⚠ If you are upgrading from a previous version, [follow these instructions instead &rarr;](Upgrade).**

### Step 1 - Install EDMC

To use the BGS Tally plugin, you will first need Elite Dangerous Market Connector (EDMC) installed. [Here are their instructions on how to do that](https://github.com/EDCD/EDMarketConnector/wiki). Obviously, if you already use EDMC then you can skip this step, but please make sure you have the latest version.

### Step 2 - Download the BGS Tally Plugin

The latest version of the plugin can always be downloaded [by clicking this link](https://github.com/aussig/BGS-Tally/releases/latest/download/BGS-Tally.zip) - this will download a zip file called `BGS-Tally.zip`.

### Step 3 - Extract the Zip file

Once this is downloaded, go to your `Downloads` folder and right-click the `BGS-Tally.zip` file, then select _Extract All..._

It will ask you where to extract the contents, just click _Extract_, which will put them inside a `BGS-Tally` folder inside your `Downloads` folder.

### Step 4 - Open EDMC

Launch EDMC and you should see the main window. It may look slightly different to this, depending on which other EDMC plugins you have installed:

[[/images/installation/1.png| width=246px | alt=EDMC Main Window]]

### Step 5 - Open the EDMC Settings Screen

Open the EDMC settings screen:

[[/images/installation/2.png| width=288px | alt=EDMC Settings Menu]]

### Step 6 - Open the Plugins Settings Panel

Open the Plugins panel within the settings screen:

[[/images/installation/3.png| width=500px | alt=EDMC Plugin Settings]]

### Step 7 - Open the Plugins Folder

Click the _Open_ button which will open a Windows File Browser where all your EDMC plugins are installed.

[[/images/installation/4.png| width=500px | alt=EDMC Open Plugin File Browser]]

### Step 8 - Move BGS Tally to the Plugins Folder

Move the `BGS-Tally` folder you extracted from the zip earlier into the plugins folder opened in the previous step.

### Step 9 - OPTIONALLY Install the EDMCOverlay Plugin

If you want BGS-Tally to display useful in-game information, overlaid directly on your cockpit while flying, you can optionally [install the EDMCOverlay plugin from here](https://github.com/inorton/EDMCOverlay/releases/latest).

Note that if you are using another plugin (such as [ED Recon](https://github.com/lekeno/edr)) that has EDMCOverlay built in then you don't need to install EDMCOverlay separately - the BGS-Tally overlay should just work.

Also note that the game must be running in either "Windowed" or "Bordless Fullscreen" modes for the overlay to show.

### Step 10 - Quit and Restart EDMC

Quit EDMC and restart it, you should now see a new panel in your main EDMC window.

[[/images/installation/5.png| width=454px | alt=EDMC With BGS Tally]]

If you can see the panel, everything is installed and working.

Once BGS-Tally is successfully installed and working, then log into the game. We always recommended logging into the game **after** running EDMC.

## Setup

### Step 1 - Open the EDMC Settings Screen (again)

Open the EDMC settings screen again:

[[/images/setup/1.png| width=373px | alt=EDMC Settings Menu]]

### Step 2 - Open the BGS Tally Settings Panel

This time, open the BGS Tally settings tab:

[[/images/setup/2.png| width=500px | alt=BGS Tally Settings]]

### Step 3 - Switch the Plugin On

Ensure the _BGS Tally Active_ checkbox is ticked:

[[/images/setup/3.png| width=500px | alt=BGS Tally Active Checkbox]]

### Step 4 - Enable Discord Integration

If you want to be able to post to Discord with a single click, there are five fields to copy-and-paste Discord Webhook URLs into, for:
* BGS reports
* Thargoid War reports (if left empty, TW report will go to the BGS reports webhook)
* Fleet carrier materials
* Fleet carrier operations (jumps and cancelled jumps)
* Targeted CMDR information

You can get Discord Webhook URLs from your Discord server administrator:

[[/images/setup/4.png| width=500px | alt=Discord Webhooks]]

If you manage your own Discord server, **[instructions for setting up the webhook within Discord are here](https://github.com/aussig/BGS-Tally/wiki/Discord-Server-Setup)**.

### Step 5 - Set Discord Username

If you have enabled posting to Discord, set your Discord username here so that the posts will be labelled with your username (otherwise it will just show as a 'Bot' post):

[[/images/setup/5.png| width=500px | alt=Discord Username]]

### Step 6 - OPTIONALLY Enable Fleet Carrier Data

If you own a fleet carrier and would like to be able to post your bartender materials buy and sell orders, you will need to enable an EDMC setting. In the 'Configuration' tab of the EDMC Settings panel, ensure 'Enable Fleetcarrier CAPI Queries' is ticked. You will also need to ensure EDMC is authenticated with your Frontier account (it automatically asks this when you launch it, if you haven't previously authenticated).

[[/images/setup/6.png| width=500px | alt=Fleet Carrier CAPI Setting]]

### Step 7 - Close the Settings

Close the settings panel by clicking _OK_. The plugin is now all set up and ready to go.

[Next: Using the Plugin &rarr;](Use)