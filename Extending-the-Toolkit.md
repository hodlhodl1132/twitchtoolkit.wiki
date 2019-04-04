**This page is for a future build and will not work with the current toolkit. You can reach out to me and I can provide a development build**

# Receiving Commands

To create custom commands you can create your own GameComponent that extends TwitchInterfaceBase.

    public class CommandParser : TwitchInterfaceBase

    {

      public override void ParseCommand(IRCMessage msg)

      {

        Log.message($"{msg.User}: {msg.Message}";

      }

    }

You can also test incidents easily with a command like this

    if (user == "hodlhodl" && message == "!bloodbowl")
    {
       var incident = new IncidentWorker_BloodBowl();
       Ticker.Incidents.Enqueue(incident);
    }
# Getting Data from Toolkit
You can quickly call the static class that comes with toolkit to find the instance of the mod.

# Making Incidents Purchaseable

