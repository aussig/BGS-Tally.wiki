## Upgrading from a Previous Version

> **⚠ WARNING: If you are installing BGS-Tally for the first time, these are **NOT** the instructions for you.  [Take a look here instead &rarr;](Installation-and-Setup).**
>
> **If you are upgrading from a previous version, carry on!**


### Step 1 - Download the BGS Tally Plugin

The latest version of the plugin can always be downloaded [by clicking this link](https://github.com/aussig/BGS-Tally/releases/latest/download/BGS-Tally.zip) - this will download a zip file called `BGS-Tally.zip`.

### Step 2 - Extract the Zip file

Once this is downloaded, go to your `Downloads` folder and right-click the `BGS-Tally.zip` file, then select _Extract All..._

It will ask you where to extract the contents, just click _Extract_, which will put them inside a `BGS-Tally` folder inside your `Downloads` folder.

### Step 3 - Keeping your Current Data

The plugin saves some data to the `BGS-Tally` folder, so if you want to keep your progress you'll need to make sure this data is copied across to the new version. If you don't know where your old `BGS-Tally` folder is, you can find it in the Plugin Settings panel in EDMC: See [Steps 5-7 in the Installation instructions page](Installation-and-Setup#step-5---open-the-edmc-settings-screen) for info on how to do this.

#### Upgrading from v1.x

Before v2, the plugin used to write your activity to three files in the `BGS-Tally` folder, so to keep your progress, after quitting EDMC copy these three files across from your old `BGS-Tally` folder to the new one you extracted in Step 2:

* `Today.txt`
* `Yesterday.txt`
* `MissionLog.txt`

#### Upgrading from v2.0 Onwards

The plugin writes your activity to the `MissionLog.txt` file in the `BGS-Tally` folder, and also to individual files, one per tick, in the `activitydata` folder.  So to keep your progress, after quitting EDMC copy the following file and folder across from your old `BGS-Tally` folder to the new one you extracted in Step 2:

* `MissionLog.txt`
* `activitydata\`

#### Upgrading from v2.1 Onwards

The plugin writes your activity to files in the `activitydata` and `otherdata` folders.  So to keep your progress, after quitting EDMC copy the following folders across from your old `BGS-Tally` folder to the new one you extracted in Step 2:

* `activitydata\`
* `otherdata\`

### Step 4 - Replace the Old with the New

Finally, just replace your old `BGS-Tally` folder with the new one you just downloaded, and relaunch EDMC.
