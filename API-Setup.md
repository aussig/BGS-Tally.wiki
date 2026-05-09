## API Setup

If your squadron or group has a central server that is used to track BGS and/or Thargoid War activity across CMDRs, and the central server is integrated with BGS-Tally, then you can configure BGS-Tally to connect to it.


### Step 1 - Open the EDMC Settings Screen (again)

Open the EDMC settings screen again:

[[/images/basic-setup/settings-menu.png| width=373px | alt=EDMC Settings Menu]]


### Step 2 - Open the BGS Tally Settings Panel

Open the BGS Tally settings tab:

[[/images/basic-setup/settings-tab.png| width=500px | alt=BGS Tally Settings]]


### Step 3 - Open the Remote Server Configuration Window

Click _Configure Remote Server_ in the _Integrations_ section:

[[/images/api-setup/api-config-button.png| width=500px | alt=BGS Tally Settings, Remote Server Highlighted]]


### Step 4 - Enter the Server Details

Enter the four required items, ask your group's administrator for this information:

1. _Server URL_
2. _API Key_
3. _Enable Activities_
4. _Enable Events_

[[/images/api-setup/configure-server.png| width=500px | alt=API Server Settings]]

If you are connecting to [Comguard](https://comguard.app/), [EICo](https://eicgaming.com/) or [Sinistra](https://dashboard.sinistra-ciu.space/), click the appropriate quick access button for fast setup - this automatically sets the URL, _Enable Activities_ and _Enable Events_ checkboxes, so you only need to enter your _API key_ which will be provided by the website you're connecting to:

[[/images/api-setup/quick-access.png| width=500px | alt=API Server Settings, quick access buttons]]

If you want to connect the API to multiple servers, this is not directly possible with BGS-Tally although it is planned for a future version. However, CMDR JanJonTheo has built a very flexible and useful alternative: A [local relay server](https://github.com/JanJonTheo/VALKBGSTallyRelayServer) that can be configured to pass your data on to other servers. Once you have set this up, just click the 'Local Server' button to configure BGS-Tally to send data locally.


### Step 5 - Establish Connection

Click _Establish Connection_ and BGS-Tally will try to connect to the server. If this succeeds, information will be shown in the bottom panel describing the remote server and listing any game events this server is requesting.

> [!WARNING]
> **Review this information to ensure you are happy sending it to the server**. **Specifically note that activity sent via the API is not affected by the same filters applied to Discord posts. i.e. Even if you disable a particular system from posting to Discord, work you do in that system will still be sent over the API.**
>
> Also If you want to find out more about each game journal event and what it contains, [documentation is provided here](https://jixxed.github.io/ed-journal-schemas/).

[[/images/api-setup/api-information.png| width=500px | alt=Connection established, awaiting approval]]


### Step 6 - Approve the Connection

If you are happy, click the _I Approve_ button and BGS-Tally will start sending information to your server.

[[/images/api-setup/api-approved.png| width=500px | alt=Connection approved]]

If at any time you want to stop sending data, return to this screen, click the _Establish Connection_ button and then click _I Do Not Approve_.

> [!NOTE]
> If the server is later changed so it starts requesting different data, a warning is shown in the main BGS-Tally window, the connection is immediately stopped and you will need to re-approve it before any data is sent. This is to protect you from a server changing the data is is asking you to send, which you didn't initially review and approve.