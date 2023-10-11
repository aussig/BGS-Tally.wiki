## API Setup

If your squadron or group has a central server that is used to track BGS and/or Thargoid War activity across CMDRs, and the central server is integrated with BGS-Tally, then you will need to configure BGS-Tally to connect to it.


### Step 1 - Open the EDMC Settings Screen (again)

Open the EDMC settings screen again:

[[/images/basic-setup/1.png| width=373px | alt=EDMC Settings Menu]]


### Step 2 - Open the BGS Tally Settings Panel

This time, open the BGS Tally settings tab:

[[/images/basic-setup/2.png| width=500px | alt=BGS Tally Settings]]


### Step 3 - Open the Remote Server Configuration Window

Click _Configure Remote Server_ in the _Integrations_ section:

[[/images/api-setup/1.png| width=500px | alt=BGS Tally Settings, Remote Server Highlighted]]


### Step 4 - Enter the Server Details

Enter the four required items, ask your group's administrator for this information:

1. _Server URL_
2. _API Key_
3. _Enable Activities_
4. _Enable Events_

[[/images/api-setup/2.png| width=500px | alt=API Server Settings]]


### Step 5 - Establish Connection

Click _Establish Connection_ and BGS-Tally will try to connect to the server. If this succeeds, information will be shown in the bottom panel describing the remote server and listing any game events this server is requesting.

Review this information to ensure you are happy sending it to the server. If you want to find out more about each game journal event and what it contains, [documentation is provided here](https://elite-journal.readthedocs.io/en/latest/).


### Step 6 - Approve the Connection

If you are happy, click the _I Approve_ button and BGS-Tally will start sending information to your server.

If at any time you want to stop sending data, return to this screen, click the _Establish Connection_ button and then click _I Do Not Approve_.

Note that if the server is later changed so it starts requesting different data, a warning is shown in the main BGS-Tally window, the connection is immediately stopped and you will need to re-approve it before any data is sent.
