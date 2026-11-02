# description.ext

The description.ext file contains numerous configurations for the mission, setting a number of overall mission attributes, as well as defining all the functions and UI used by the Void Mission Framework.

Within the template this file defines numerous things:
* Mission player count
* Mission name, author, and loading screen
* Respawn system
* Automatic cleanup
* Custom mission endings
* ACEX Fortify
* Mission Functions
* Mission UI

For the average person the only things that will need changing in here are the maximum player numbers, mission name, and custom endings.

# Event Scripts

A number of files can be found in the mission template that automatically execute code when the mission starts. These files are known as [event scripts](https://community.bistudio.com/wiki/Event_Scripts), and are a base part of Arma 3, running when certain events happen during the mission. Note that these files execute in a certain [order](https://community.bistudio.com/wiki/Initialisation_Order), and that can change depending on if the mission is in singleplayer or multiplayer.

The following files are present in the template, these specific ones all run at the start of a mission, but you can add other event files that run at other times if so desired:
* init.sqf
* initServer.sqf
* initPlayerLocal.sqf
* initPlayerServer.sqf

## init.sqf

This file is executed on both the server and each client when the mission starts, as well as those clients that JIP.

Within the template this file is used to activate the **briefing** and **roster** for each player, as well as disabling ambient animal life and player character talking.

## initServer.sqf

This file is executed only on the server when the mission starts.

Within the template this file is used to activate numerous features such as Random Group Spawner, the Event System, Inventory Swap, and Vehicle Spawners.

## initPlayerLocal.sqf

This file is executed only on each client when the mission starts, as well as those clients that JIP.

Within the template this file is used to save the player loadout for respawning, and activates various features such as Medical Notifications, Team and Group BFT, Safe Start Arsenal, and Ambient Battlefield Sounds.

## initPlayerServer.sqf

This file is executed only on the server when the mission starts, as well as when a client JIPs.

Within the template this file is used to activate Safe Start, and to properly assign Zeus to those units that should have it.