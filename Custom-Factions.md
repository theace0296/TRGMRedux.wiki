To set up custom factions, you have to modify the corresponding files for the side.
|   | Enemy | Friendly | Militia |
|---|---|---|---|
| Vehicles | [Enemy Faction Vehicles File](https://github.com/theace0296/TRGM2.Malden/blob/refactor/CustomMission/SetEnemyFaction.sqf) | [Friendly Faction Vehicles File](https://github.com/theace0296/TRGM2.Malden/blob/refactor/CustomMission/SetFriendlyFaction.sqf) | [Militia Faction Vehicles File](https://github.com/theace0296/TRGM2.Malden/blob/refactor/CustomMission/SetMilitiaFaction.sqf) |
| Loadouts | [Enemy Faction Loadouts File](https://github.com/theace0296/TRGM2.Malden/blob/refactor/CustomMission/CustomEnemyLoadouts.hpp) | [Friendly Faction Loadouts File](https://github.com/theace0296/TRGM2.Malden/blob/refactor/CustomMission/CustomFriendlyLoadouts.hpp) | [Militia Faction Loadouts File](https://github.com/theace0296/TRGM2.Malden/blob/refactor/CustomMission/CustomMilitiaLoadouts.hpp) |

***

# Vehicles

Each vehicle file has a list of variables being set, each variable corresponds to a specific class of vehicle. The classes are the following: 
- Unarmed Cars
- Armed Cars
- APCs
- Tanks
- Artillery
- Anti-Air
- Turrets
- Unarmed Helicopters
- Armed Helicopters
- Planes
- Boats
- Mortars

To edit the vehicles for the given faction, type the desired vehicle **class names** into the brackets. For example, if you wanted to add the CSAT Ifrit GMG to the list of Enemy unarmed cars, you would do the following:

1. Get the class name for the Ifrit GMG, you can usually copy this from the editor by selecting "Copy class names" from the right-click menu with the vehicle selected. In this case the class name is `O_MRAP_02_gmg_F`.
2. Paste the class name inside of quotation marks in the list (the quotation marks are important, you also should make sure the list is comma-separated, the default lists are set-up as examples).

Before: 
```
TRGM_VAR_EastUnarmedCars  =  ["O_MRAP_02_F", "O_G_Offroad_01_F", "O_Truck_02_transport_F"]; publicVariable "TRGM_VAR_EastUnarmedCars";
```

After: 
```
TRGM_VAR_EastUnarmedCars  =  ["O_MRAP_02_gmg_F", "O_MRAP_02_F", "O_G_Offroad_01_F", "O_Truck_02_transport_F"]; publicVariable "TRGM_VAR_EastUnarmedCars";
```

3. Lastly, to use the custom vehicles in your mission, set the mission parameter "Enable Custom X Faction Vehicles" to "Enabled". Where 'X' is a placeholder for the side you want to have the custom vehicles set for. 

***

# Loadouts

TBD...