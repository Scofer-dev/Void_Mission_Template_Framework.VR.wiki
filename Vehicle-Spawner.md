# Introduction
This system allows a mission maker to define what vehicles players can spawn from a configured vehicle spawner.

# Configuration
The Vehicle Spawner is configured in [initServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initServer.sqf) with a couple of functions.

## Define Vehicles
The vehicles that can be spawned can be defined through use of [VMF_fnc_defineVehicles](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/vehicleSpawner/fnc_defineVehicles.sqf) using the following steps:
1. Place an object or game logic entity, giving it a variable name to be passed to the function.
2. Place whatever vehicles you want players to be able to spawn, and synchronise them to the previously created object/logic entity.
3. Customise the vehicle however you want, the following vehicle information will be saved:
* Appearance
* Equipment Storage
* Pylons
* ACE Wheel and Track Cargo
* ACE Rearm Cargo
* ACE Fuel Cargo Volume
* ACE Is Repair Vehicle
* ACE Is Medical Vehicle
4. The following variables can optionally be set on individual vehicles in the vehicle init:
* Custom Name, if unset default vehicle name is used
>this setVariable ["VMF_vehicleName","NAME HERE"];
* Spawn Code, is executed when particular vehicle spawns, refer to vehicle with __vehicle_ or __this_
>this setVariable ["VMF_vehicleInit",{CODE HERE}];
* Camo Selection, lets players choose what camo a vehicle spawns with
>this setVariable ["VMF_camoSelection",["CAMO","CLASSNAMES","HERE"]];
***
Once this has been done the vehicle pool can be defined with the following parameters:

0. Vehicle Sync Object (Object) - Required - The object created in step 1
1. Vehicle Pool Name (String) - Optional, defaults to "Vehicles" - The name of the vehicle pool that will be used later in the spawner
2. Disable NVGs (Bool) - Optional, defaults to false - Disables NVG sights on the vehicles
3. Disable Thermals (Bool) - Optional, defaults to false - Disables Thermals on the vehicles
4. Vehicle Code (Code) - Optional, defaults to {} - Executed when any of the vehicles is spawned
5. Delete Vehicle (Bool) - Optional, defaults to true - Deletes the template vehicles once they have been saved

Examples can be seen in the header of [VMF_fnc_defineVehicles](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/vehicleSpawner/fnc_defineVehicles.sqf) and [initServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initServer.sqf)

## Creating Vehicle Spawner
Once you have defined a vehicle pool you can create a vehicle spawner.
1. Place an object that players will interact with to open the Vehicle Spawner, giving it a variable name
2. Optionally create an object that vehicles will spawn on, ideally something like a helipad or VR Area Helper, giving it a variable name

If you don't set an object where vehicles will spawn then players can choose where vehicles will spawn themselves.

In [initServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initServer.sqf) call the [VMF_fnc_vehicleSpawner](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/vehicleSpawner/fnc_vehicleSpawner.sqf) function with the following parameters:

0. Spawner Object (Object) - Required - What players interact with to open the Vehicle Spawner
1. Vehicle Pool (String) - Optional, defaults to "Vehicles" - The name of the pool of vehicles that have been previously defined
2. Spawn Position (Object) - Optional, defaults to objNull - Where vehicles will spawn, if unset or set as _objNull_ then players choose where vehicles spawn
3. Action Condition (Bool/Code/String) - Optional, defaults to true - Custom condition for if a player can use the vehicle spawner

Only parameter 0 is required.

Examples can be seen in the header of [VMF_fnc_vehicleSpawner](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/vehicleSpawner/fnc_vehicleSpawner.sqf) and [initServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initServer.sqf)

# Usage during mission

# Removing Vehicle Spawner