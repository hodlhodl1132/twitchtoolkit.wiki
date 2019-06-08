Items are the items in-game that viewers can purchase. The mod attempts to pull every **tradeable or earnable as quest reward** item into a list. The base cost of the item is calculated based on the baseMarketValue of the item. The search bar at the top allows you to find items quickly without scrolling. You can also use the "Reset to Default" button to get the price values re-calculated. This will also re-enable all items.

For each item you can change the the amount of coins it costs the viewer to purchase a single quantity of that item or you can use the "Disable" button to prevent the purchase of that item at all.

# Custom Item List
You will want to share any updates to pricing you make with your viewers. Also, if you have any custom items or use TwitchToolkit extensions that add more events you will want to have a different list than the public default. This setting box is where you paste the link that will be shown to viewers who use the !modinfo or !purchaselist command.

Your item list by default, is updated every time you make any changes to the item list. It is stored in your save data folder, in a folder call StoreItems.json.

You can watch the [video tutorial](https://www.youtube.com/watch?v=Ih59NDQPNlU&t=1s) or use the instructions here.

1. Fork the [public repo example list](https://github.com/twitchtoolkit). How to [Fork a Repo](https://help.github.com/en/articles/fork-a-repo).
2. Retrieve the raw links to your repo's eventlist and itemlist.
3. Edit the index.html to have your repo's raw links instead of the example repo. These are on line 14 & 15.
4. Edit the settings of the Repo to make the master branch a hosted github page.

# Item Research
As a default, items must be researched until they can be purchased by viewers. You can switch this off in the event settings for buy item. In the event editor, search for "care package" or "item" and edit the event. You will see a button for extra settings here where you can switch off the research requirement.