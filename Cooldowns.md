Cooldowns are split into two sections that work separately.

## Limit the amount of events by type?
This setting turned on makes it so there is a limit to the events by Karma type. You can set the Karma type of each event in the [Event Settings](https://github.com/hodldeeznuts/twitchtookit/wiki/Events). The way the cooldown is calculated is based on the amount of times the event type has happened in the cooldown period. So the instant a viewer purchases an event, it is added to a cooldown counter list. When that event's cooldown counter reaches 0 it is removed from the list, allowing another event to take it's place.

**This does not mean once a certain amount of events are purchased you must wait the cooldown period to purchase events of that type again**

To further illustrate, let's say we have a cooldown period of 10 and limited bad events to 3.

**at 0:00 Viewer A purchases a bad event (raid)**

Bad Event Counter - 1
 - (raid) 10 mins

**at 0:05 Viewer B purchases a bad event (disease)**

Bad Event Counter - 2
 - (raid) 5 mins
 - (disease) 10 mins

**at 0:06 Viewer C purchases a bad event (mechanoids)**

Bad Event Counter - 3
 - (raid) 4 mins
 - (disease) 9 mins
 - (mechanoids) 10 mins

**at 0:09 Viewer D attempts to purchase a bad event (raiddrop) but is blocked since the cooldown has been reached**

Bad Event Counter - 3
 - (raid) 1 mins
 - (disease) 6 mins
 - (mechanoids) 7 mins

**At 0:10 Viewer D again attempts to purchase bad event (raiddrop) and it goes through this time since the first raid has been cleared off the list, the next bad event can be purchased in 5 mins when (disease) is dropped and frees up a slot.**
**Bad Event Counter - 3**
 - (disease) 5 mins
 - (mechanoids) 6 mins
 - (raiddrop) 10 mins

## Limit the times individual events can be used?
This setting works the exact same way as the previous method, however it limits events to their individual caps in the [Event Settings](https://github.com/hodldeeznuts/twitchtookit/wiki/Events).