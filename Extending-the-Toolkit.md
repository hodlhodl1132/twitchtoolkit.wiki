**This page is for a future build and will not work with the current toolkit. You can reach out to me and I can provide a development build**

# Receiving Commands

To create custom commands you can create your own GameComponent that extends TwitchInterfaceBase.

    public class CommandParser : TwitchInterfaceBase

    {

      public CommandParser(Game game) {}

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

You can look at [Toolkit - Lootboxes](https://github.com/hodldeeznuts/Toolkit---DailyLootboxes) as an example.

# Getting Data from Toolkit
You can quickly call the static class that comes with toolkit to find the instance of the mod.

# Making Incidents Purchaseable
You can look at [Toolkit - RH Factions](https://github.com/hodldeeznuts/Toolkit---RH-Factions) as an example.

You can turn anything into a purchasable event. First create an IncidentHelper

    public class CallForAid : IncidentHelper
    {
        public override bool IsPossible()
        {
            worker = new IncidentWorker();
            worker.def = IncidentDef.Named("");

            parms = StorytellerUtility.DefaultParmsNow(IncidentCategoryDefOf.Misc, Helper.AnyPlayerMap);

            return worker.CanFireNow(parms);
        }

        public override void TryExecute()
        {
            worker.TryExecute(parms);
        }
        
        private IncidentWorker worker;
        private IncidentParms parms;
    }


and then define a Def

    <Defs>
      <TwitchToolkit.Incidents.StoreIncidentSimple>
        <defName>MilitaryAid</defName>
        <label>military aid</label>
        <abbreviation>militaryaid</abbreviation>
        <cost>700</cost>
        <eventCap>2</eventCap>
        <incidentHelper>TwitchToolkit.Store.CallForAid</incidentHelper>
        <karmaType>Good</karmaType>
      </TwitchToolkit.Incidents.StoreIncidentSimple>
    </Defs>

## Using Extra Variables
If your worker is more complex than the basic layout you can define your own incident with more options.

The layout for an InicidentHelperVariables is as follows:

    public class SpentPointsForXp : IncidentHelpersVariables
    {
        public override bool IsPossible(string message, Viewer viewer, bool separateChannel = false)
        {
            string[] command = message.Split(' ');

            // check if command has enough variables
            if (command.length - 2 < storeIncident.variables) // subtract 2 for the first part of the command (!buy item)
            {
                // let viewer know what correct way is
                Toolkit.client.SendMessage($"@{viewer.username} syntax is {this.storeIncident.syntax}", separateChannel);
                return false;
            }

            // if user specifies points to spend, check if the point wager is valid
            if (!VariablesHelpers.PointsWagerIsValid(
                    command[2], // where the points would be in the command
                    viewer,
                    ref pointsWager, // variable that will store the output from string
                    ref storeIncident,
                    separateChannel
                ))
            {
                return false;
            }

            // other checks

            return true;
        }

        public override void TryExecute()
        {
            // take actions for incident

            // take viewer coins
            viewer.TakeViewerCoins(pointsWager);

            // calculate new karma if needed
            viewer.CalculateNewKarma(this.storeIncident.karmaType, pointsWager);

            // send a purchase confirmation message
            VariablesHelpers.SendPurchaseMessage($"@{viewer.username} purchased xp", separateChannel);

            // send a letter to the player
            string letterText = $"{viewer.username} purchased xp";
            Find.letterStack.RecieveLetter("NewEvent", letterText, LetterDefOf.PositiveEvent);
        }
    }

As you can see this abstract class gives you lots of control on how events work, so heavily consider if you really need to do all the extra work. You will need to define a special Def as well. You will notice some fields such as minPointsToFire & maxWager. These are checked in the PointsWagerIsValid method but you can check them your self if needed. You can also just disclude them altogether.

    <TwitchToolkit.Incidents.StoreIncidentVariables>
        <defName>SpendPointsForXp</defName>
        <label>spend points for xp</label>
        <abbreviation>spendpointsforxp</abbreviation>
        <cost>1500</cost>
        <eventCap>2</eventCap>
        <incidentHelper>TwitchToolkit.IncidentHelpers.Special.SpendPointsForXP</incidentHelper>
        <karmaType>Good</karmaType>
        <minPointsToFire>1500</minPointsToFire>
        <maxWager>10000</maxWager>
        <syntax>!buy spendpointsforxp 1500</syntax>
        <variables>1</variables>
    </TwitchToolkit.Incidents.StoreIncidentVariables>

You may want to let the player change a variable within your event. There is a very specific way of registering your own setting. Say you wanted to add a float variable for how much XP is rewarded. You would first define the Keys in order from Strings - > Floats. Then define the default values.

    <TwitchToolkit.Incidents.StoreIncidentVariables>
        ...
        <customSettingKeys>
          <li>Namespace.IncidentName.XPMultiplier</li>
        </customSettingKeys>
        <customSettingFloatValues>
          <li>0.5</li>
        </customSettingFloatValues>
    </TwitchToolkit.Incidents.StoreIncidentVariables>

If you wanted to store a string value you need to make sure that it is defined in keys before any floats.

    <TwitchToolkit.Incidents.StoreIncidentVariables>
        ...
        <customSettingKeys>
          <li>Namespace.IncidentName.CustomString</li>
          <li>Namespace.IncidentName.XPMultiplier</li>
        </customSettingKeys>
        <customSettingStringValues>
          <li>My Custom String</li>
        </customSettingStringValues>
        <customSettingFloatValues>
          <li>0.5</li>
        </customSettingFloatValues>
    </TwitchToolkit.Incidents.StoreIncidentVariables>

You could then load those variables within your helper

    CustomSettings.LookupStringSetting("Namespace.IncidentName.CustomString")
    CustomSettings.LookupFloatSetting("Namespace.IncidentName.XPMultiplier")

If you have more complexity or lots of settings, consider creating a separate mod settings page instead.