## Discord Server Setup

The plugin generates Discord-ready text for copying-and-pasting manually into Discord and it also supports direct posting into a Discord server of your choice using a webhook. You will need to create this webhook on your Discord server first.

The steps are as follows:

1. In your Discord server, click the Cog / Gear icon &#9881; alongside the channel name.
2. In the menu that appears, click _Integrations_.
3. In the Webhooks panel, click _Create Webhook_.  (If you have any webhooks already set up on the channel, instead click _View Webhooks_ and then _New Webhook_).
4. In the _Name_ field, give your webhook a name, for example 'BGS Tally' would be sensible.
5. Click _Copy Webhook URL_.
6. In EDMC, go to _File_ &rarr; _Settings_ &rarr; _BGS Tally_ and paste the Webhook URL into the approriate _Webhook URL_ field in the _Discord Webhooks_ table. You can overwrite an existing entry, or create a new line for this webhook by right-clicking on one of the existing row numbers and selecting _Insert Rows_. The _Nickname_ field is for your own use, it would be sensible to use the name of the Discord server.
7. Optionally, you can also set a username that the Discord post will appear as - type this into the _Post to Discord as_ field.  It would be sensible to type in your Discord username, but you can use anything you like.  You can also optionally set an avatar image to use alongside your Discord posts - just enter an image URL into the _Discord Avatar URL_ field.
8. Use the checkboxes in the table to set which types of information go to each Discord server.
Once the connection is configured, a new button will appear on the BGS Tally windows titled _Post to Discord_. This will automatically send your report to your Discord server via the Webhook you have configured.

If you post again within the same tick, the plugin will **update** your previous post, rather than creating a second post.

### Threads

Discord supports threads within channels, and you can configure BGS-Tally to post to a thread if you prefer. To do this, follow the above steps to generate the webhook first, but then as a final step you will need to add the Thread ID to the webhook URL. The easiest way to do this is:

1. Switch 'Developer Mode' on in Discord User settings &rarr; Advanced
2. Right-click the thread name, and select 'Copy Thread ID'
3. Append `?thread_id=xxxxx` to the webhook URL in the BGS-Tally settings, replacing `xxxxx` with the Thread ID you copied in the previous step.
