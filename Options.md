**Section under construction, "Options" have been depcreated. explanations will be moved to their proper sections**


## Whispers
With the whisper settings you can make it so viewers can whisper their commands or votes to the Username you put in your [Chat Settings](https://github.com/hodldeeznuts/twitchtookit/wiki/Chat-Settings). You can also require viewers to whisper their commands but this is not recommended over the separate chatroom option you can also setup in [Chat Settings](https://github.com/hodldeeznuts/twitchtookit/wiki/Chat-Settings).

## Enable feedback messages to confirm purchases
This setting toggles whether or not a message will appear letting the viewer know their item purchase was accepted. When this setting is off the user will get only a message if their purchase was rejected for not having enough coins, hitting a specific cooldown, or not hitting the minimum purchase value in your [Coins Settings](https://github.com/hodldeeznuts/twitchtookit/wiki/Coins).

## Re-use viewer names during purchased raids/aid? (Recommended to have RuntimeGC)
This setting will allow viewers to show up repeat times in purchased raids. Viewer names will only currently show in purchased events. The amount of pawns named the same thing can stack up after a long time, which is why it is recommend to use the mod RuntimeGC to clean up old dead pawns when possible.

## Enable notification for unnamed colonist?
This enables the side notification you get when a colonist needs a name from your viewer queue. This feature is heavily in construction and not currently supported. Use at your own risk.

## Include items that shouldn't be included in the item list?
This setting was included to help prevent items that shouldn't be there form appearing but allow streamers who liked the "glitchy" items. It is highly recommended to keep this off.

## How long should viewers have to vote for events?
This is nothing else but the minutes your votes will accept viewer ballots.

## Maximum amount of vote options generated
The max options any event vote will generate. The more options you generate the more lag you will experience from certain event votes. Votes such as raids can cause your game to stutter and is completely normal. In the vanilla game you experience the same lag late game when generating larger more complex raids. This lag is multiplied by your vote options since you now need to generate more incident types.

### Well why would you generate the raids before the vote is completed?
The simple answer is that changing when the raiders are generated is changing quite a bit in the base game. I have worked in a future fix that can hopefully take advantage of extra threads from your CPU to generate these votes, while still allowing your game to tick forward.

## Make event votes to happen on a timed schedule
This changes the storyteller from a "is it time for an event random chance" to "has it been a certain amount of time since last event". So this will not make it so you get votes every **5 minutes** for example. It'll be closer to 5 minutes plus a storyteller tick. A storyteller tick is a rare tick that happens only so often in your game. This setting is recommended if you feel things are happening to fast you can set a slower pace.

## Send vote options to chat
This setting turned on will output a message showing your viewers each of the different options they can vote on.

## Show voting window for new votes
This setting turned on will show the window during votes that displays timer and current vote counts.

## Enlarge the voting window
This setting turned on makes the voting window have large and easy to read text. This on by default because I have found most viewers to prefer this.

## Only reward viewers who participate in chat?
**This is currently not supported due to some unfixed bugs and is fixed in an un-released version**