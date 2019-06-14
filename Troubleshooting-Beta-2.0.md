Before you start troubleshooting, make sure you have gone through the chat setup at least once. If you have never seen a chat setup window you are on the old version of the toolkit. Unsubscribe or disable, and install the new version of [Twitch Toolkit](https://steamcommunity.com/sharedfiles/filedetails/?id=1718525787).

# New Connection or Connect isn't working
If you are on the main menu this will not work. This is a known issue.

You may be using a storyteller that doesn't exist anymore. Go to main game options, storyteller settings, and switch to one that does exist. Then tried clicking the connect button again and it should work.

# Commands Not Working
Try a command like !modinfo, if you get a response it's likely you have the Store turned off or Coin rewards. Toggle both of these in Twitch Toolkit Settings, in the Store tab.

If the first command doesn't work, troubleshoot your connection at bottom of this page.

# Event didn't work / Vote didn't work
Sometimes events don't happen due to an unforeseen problem. Please try to gather as much context as possible about what happened and report it as a bug https://github.com/hodldeeznuts/twitchtoolkit/issues . If you are able to, please provide any errors from debug log.

# Votes are not showing up
Make sure you have at least one StorytellerPack enabled in storyteller settings. Then within that StorytellerPack's settings, also check the average days between events setting.

Learn more about [Storyteller Packs](https://github.com/hodldeeznuts/twitchtoolkit/wiki/Storytellers#storyteller-packs).

# Votes are not being counted
Try a command like !modinfo, do you get a response? If not your connection is wrong and you need to redo chat setup.

# Votes are being counted wrong
You probably have subscribers's votes being counted twice. This can be changed in Toolkit Settings -> Viewers if you would like.

# Items / Events Cannot Be Purchased
Try using a command in your chat like "!lookup item a". Do you get any results? If not you may need to reset your items to default.

Another way to test this is "!lookup event p". Same thing, if you get no results reset events to default.

If it still not working, join the discord help section.

# My Store List isn't Updating / No items or Events
As of Beta 2.0, your list of events and items are automatically updated the first time you open the edit menu for these. The two files can be founded by going to your main game options (press escape) and pressing open save data folder. All Twitch Toolkit files are stored in it's folder. Within the folder there are two files with your store info, StoreItems.json & StoreIncidents.Json. These replace files from earlier versions, you may delete any unused files.

You can learn how to create your own price sheet hosted on github at by watching this [Tutorial Video](https://www.youtube.com/watch?v=Ih59NDQPNlU&feature=youtu.be). Then you can check out the [Store](https://github.com/hodldeeznuts/twitchtoolkit/wiki/Store#link-to-custom-pricing-sheet) page for how to link it to your chat command.

If you have no items or events in your lists, make sure to do a reset to default.

# Separate Chat Room Not Working
Make sure you follow the instructions for separate chat room in [Chat Settings](https://github.com/hodldeeznuts/twitchtoolkit/wiki/Chat-Settings#use-separate-chatroom).

# Disconnects Randomly
Next, make sure you are on the latest beta update available through steam.

Check your error log for errors from other mods.

If it is not a common fix, check the [Issues](https://github.com/hodldeeznuts/twitchtoolkit/issues) page. If it is not there either, submit a [bug report](https://github.com/hodldeeznuts/twitchtoolkit/issues/new/choose).

# No Connection
Use the Chat Setup in ToolkitSettings -> Chat, to be walked through how to correctly setup the chat.

When connecting you will see a window that gives you the output of the connection. If you see Invalid Nick or Invalid Oauth, double check your chat settings. You may need to re-generate your [oauth key](https://twitchapps.com/tmi/).

# Coins are not being reward to Viewers / Viewers cannot purchase anything
You may using the Toolkit - Delegates patch and you probably didn't read the description, so go do that.

# Something Still Not Working?
Join the #help text channel in my discord to get some extended help.

https://discord.gg/qrtg224