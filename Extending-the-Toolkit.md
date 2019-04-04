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

You can turn anything into a purchasable event. First create an IncidentHelper

    public class CallForAid : IncidentHelper
    {
        public override bool IsPossible()
        {
            return true;
        }

        public override void TryExecute(string quote)
        {
            var incident = new IncidentWorker_CallForAid(quote);
            
            FactionManager manager = Find.FactionManager;

            Faction ofPlayer = Faction.OfPlayer;
            
            Faction tryAlly = manager.RandomAlliedFaction(false, false, true, TechLevel.Industrial);

            if (tryAlly == null)
            {
                (from x in manager.AllFactions
                where !x.IsPlayer && (false || !x.def.hidden) && (false || !x.defeated) && (true || x.def.humanlikeFaction) && (x.def.techLevel >= TechLevel.Industrial) && x.PlayerRelationKind == FactionRelationKind.Neutral
                select x).TryRandomElement(out tryAlly);
            }
            
			IncidentParms incidentParms = new IncidentParms();
			incidentParms.target = Helper.AnyPlayerMap;
			incidentParms.faction = tryAlly;
			incidentParms.raidArrivalModeForQuickMilitaryAid = true;
			incidentParms.points = DiplomacyTuning.RequestedMilitaryAidPointsRange.RandomInRange;
			tryAlly.lastMilitaryAidRequestTick = Find.TickManager.TicksGame;
            incident.TryExecute(incidentParms);
        }
    }


and then define a Def

    <Defs>
      <TwitchToolkit.Incidents.StoreIncident>
        <defName>MilitaryAid</defName>
        <label>military aid</label>
        <abbreviation>militaryaid</abbreviation>
        <cost>700</cost>
        <eventCap>2</eventCap>
        <incidentHelper>TwitchToolkit.Store.CallForAid</incidentHelper>
        <karmaType>Good</karmaType>
      </TwitchToolkit.Incidents.StoreIncident>
    </Defs>