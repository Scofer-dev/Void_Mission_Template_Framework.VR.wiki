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

Within the template a number of sections and subsections have been laid out detailing what kind of information should be provided. The briefing can be altered however you wish depending on the mission:
* Situation - Provides an outline of what's going on, what's happened before the mission started, and any other relevant background information.
* Mission - A summary of the objectives the players are expected to complete.
* Execution - An outline of what direction and information the overall commander of the mission may give.
* Administration - Outline of logistics and any mission specific features.
* Credits - Credit yourself or others who helped make the mission so people know who to blame. ;)
* Admin Notes - Notes that only server admin and Zeus will see. Give direction of how the mission may play out, any triggers or events that can happen, and what the potential outcomes of the mission are. Ideally someone else should be able to read this run the mission without much issue.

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