# Commands Not Working
Try a command like !modinfo, if you get a response it's likely you have the Store turned off or Coin rewards. Toggle both of these in Twitch Toolkit Settings, in the Store tab.

If the first command doesn't work, troubleshoot your connection at bottom of this page.

# Event didn't work / Vote didn't work
Sometimes events don't happen due to an unforeseen problem. Please try to gather as much context as possible about what happened and report it as a bug https://github.com/hodldeeznuts/twitchtoolkit/issues . If you are able to, please provide any errors from debug log.

# Votes Not Working
* Make sure you are using one of the Mods Storytellers to enable voting. This can be done in the main game options (escape key) under storyteller options.

If you have just started a new game you may need to wait up to 20 ingame days to receive your first vote. Currently Tory Talker and Hodlbot are the fastest starting storytellers.

**Since the old storytellers will be going away in their current form, please read up on [Storyteller Packs](https://github.com/hodldeeznuts/twitchtoolkit/wiki/Storytellers#storyteller-packs).**

**Are normal commands working?**
Try a command like !modinfo, do you get a response? If not you need to go to Connection section below.

# My Store List isn't Updating / No items or Events
As of Beta 2.0, your list of events and items are automatically updated the first time you open the edit menu for these. The two files can be founded by going to your main game options (press escape) and pressing open save data folder. All Twitch Toolkit files are stored in it's folder. Within the folder there are two files with your store info, StoreItems.json & StoreIncidents.Json. These replace files from earlier versions, you may delete any unused files.

You can learn how to create your own price sheet hosted on github at by watching this [Tutorial Video](https://www.youtube.com/watch?v=Ih59NDQPNlU&feature=youtu.be). Then you can check out the [Store](https://github.com/hodldeeznuts/twitchtoolkit/wiki/Store#link-to-custom-pricing-sheet) page for how to link it to your chat command.

If you have no items or events in your lists, make sure to do a reset to default.

# Separate Chat Room Not Working
Make sure you follow the instructions for separate chat room in [Chat Settings](https://github.com/hodldeeznuts/twitchtoolkit/wiki/Chat-Settings#use-separate-chatroom).

# Disconnects Randomly
First make sure under integrations, You do not have streamlabs integration accidentally on.

Next, make sure you are on the latest beta update available through steam.

Check your error log for errors from other mods.

If it is not a common fix, check the [Issues](https://github.com/hodldeeznuts/twitchtoolkit/issues) page. If it is not there either, submit a [bug report](https://github.com/hodldeeznuts/twitchtoolkit/issues/new/choose).

# No Connection
You can check whether you are connected to the Twitch Server by going into Twitch Toolkit Settings. In Chat section, scroll to the bottom and look for a small _Connected_ label.

Before you do anything else make sure you go through the instructions again in [Chat Settings](https://github.com/hodldeeznuts/twitchtookit/wiki/Chat-Settings).

When in game, at the bottom of your screen you will see a _Toolkit_ Window. Opening this small window will show you direct output from the chat connection. If you see Invalid Nick or Invalid Oauth, double check your chat settings. You may need to re-generate your [oauth key](https://twitchapps.com/tmi/).

# Something Still Not Working?
Join the #help text channel in my discord to get some extended help.

https://discord.gg/qrtg224