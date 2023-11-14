This page will attempt to explain how the endeavour system works and how to add new ones.

Note that from here onwards, 'endeavours' will be referred to as 'missions'. This is the internal name that the game uses and the Dawnshard codebase has kept this convention.

## Data

Missions are stored in the [`PlayerMissions` table](https://github.com/SapiensAnatis/Dawnshard/blob/076a33cf23ef87e352fec38cdc3ba9b7f8cf85f2/DragaliaAPI.Database/Entities/DbPlayerMission.cs). This table holds all of a player's missions that they have started. Missions have to be started before they can be progressed -- for example:

- changing to a compendium event which you haven't played before will start those missions
- progressing through a group in the Royal Regimen will start the next group's missions
- reaching certain points in the main campaign will start a set of story-blocking progression missions

The most important fields for a mission are: 

- `Id`, corresponding to that from the relevant mission type asset in the master asset
- `Type` e.g. `Normal`/`Daily`/`MemoryEvent`
- `State` e.g. `InProgress`/`Completed`/`Claimed`
- `Progress` indicating the amount of progress towards a mission

## Initial progress

When a mission is started, a check is performed to see how much progress has been made against that mission. For example, it is often possible to complete part of a Royal Regimen group before it is started due to actions like clearing a quest for the first time. It is also important to determine this for mission conditions which cannot be completed twice, such as buying a wyrmprint.

