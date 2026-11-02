# description.ext

The description.ext file contains numerous configurations for the mission, setting a number of overall mission attributes, as well as defining all the functions and UI used by the Void Mission Framework.

Within the template this file defines numerous things:
* Mission player count
* Mission name, author, and loading screen
* Respawn system
* Automatic cleanup
* Custom mission endings
* ACEX Fortify Preset
* Mission Functions
* Mission UI

For the average person the only things that will need changing in here are the maximum player numbers, mission name, and custom endings.

# briefing.sqf
This file sets the briefing that each player in the mission.

Within the template a number of sections have been laid out detailing what kind of information should be provided, however sections can be added or removed depending on the mission.

# Event Scripts

Several files can be found in the mission template that automatically execute code when the mission starts. These files are known as [event scripts](https://community.bistudio.com/wiki/Event_Scripts), and are a base part of Arma 3, running when certain events happen during the mission.

Note that the files we use execute in a certain [order](https://community.bistudio.com/wiki/Initialisation_Order), and that can change depending on if the mission is in singleplayer or multiplayer.

The following files are present in the template, these specific ones all run at the start of a mission, but you can add other event files that run at other times if so desired:
* init.sqf
* initServer.sqf
* initPlayerLocal.sqf
* initPlayerServer.sqf

## init.sqf
Executes on both the server and each player at mission start, as well as on players that JIP.

Within the template this file activates the briefing and roster for each player, as well as disabling ambient animal life and player character talking.

## initServer.sqf
Executes on the server at mission start.

Within the template this file activates Random Group Spawner, the Event System, Inventory Swap, and Vehicle Spawners.

## initPlayerLocal.sqf
Executed on each player when the mission starts, as well as players that JIP.

Within the template this file save sthe player loadout for respawning, and activates Medical Notifications, Team and Group BFT, Safe Start Arsenal, and Ambient Battlefield Sounds.

## initPlayerServer.sqf
Executes on the server for each player at mission start, and again for each player that's JIP.

Within the template this file activates Safe Start, and properly assigns Zeus to those units that should have it.