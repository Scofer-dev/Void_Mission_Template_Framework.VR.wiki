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
* `this setVariable ["VMF_vehicleName","NAME HERE"];` - Sets vehicle name, if unset default vehicle name is used
* `this setVariable ["VMF_vehicleInit",{CODE HERE}];` - Code executed when particular vehicle spawns, refer to vehicle with __vehicle_ or __this_
* `this setVariable ["VMF_camoSelection",["CAMO","CLASSNAMES","HERE"]];` Selection of camos players can choose between 
***

Once this has been done the vehicle pool can be defined with the following parameters in [initServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initServer.sqf):

0. Vehicle Sync Object (Object) - Required - The object created in step 1
1. Vehicle Pool Name (String) - Optional, defaults to "Vehicles" - The name of the vehicle pool that will be used later in the spawner
2. Disable NVGs (Bool) - Optional, defaults to false - Disables NVG sights on the vehicles
3. Disable Thermals (Bool) - Optional, defaults to false - Disables Thermals on the vehicles
4. Vehicle Code (Code) - Optional, defaults to {} - Executed when any of the vehicles is spawned
5. Delete Vehicle (Bool) - Optional, defaults to true - Deletes the template vehicles once they have been saved

### Examples
Define vehicles synchronised to object playerVehicles with minimum parameters, vehicles will be saved to a pool called "Vehicles":

`[playerVehicles] call VMF_fnc_defineVehicles`

Define vehicles synchronised to object playerVehicles to a pool called "damagedPlayerTanks", the vehicles will have their thermal sights disabled, and spawn with 50% damage, the template vehicles also won't be deleted:

	[
		playerVehicles,
		"damagedPlayerTanks",
		false,
		true,
		{_this setDamage 0.5},
		false
	] call VMF_fnc_defineVehiclesne 

## Creating Vehicle Spawner
Once you have defined a vehicle pool you can create a vehicle spawner.
1. Place an object that players will interact with to open the Vehicle Spawner, giving it a variable name
2. Optionally create an object that vehicles will spawn on, ideally something like a helipad or VR Area Helper, giving it a variable name

If you don't set an object where vehicles will spawn then players can choose where vehicles will spawn themselves.

***

A number of safeguards are in place to limit the ability for vehicles to explode when spawned.

* If a spawn position is set then any existing vehicle in the spawn position will first be deleted.
* If a spawn position hasn't been set and players can choose where a vehicle spawns, then a bounding box system is used to prevent players from spawning the vehicle if its spawn position collides with another object.

***

Once this has been done the vehicle spawner can be created with the following parameters in [initServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initServer.sqf):

0. Spawner Object (Object) - Required - What players interact with to open the Vehicle Spawner
1. Vehicle Pool (String) - Optional, defaults to "Vehicles" - The name of the pool of vehicles that have been previously defined
2. Spawn Position (Object) - Optional, defaults to objNull - Where vehicles will spawn, if unset or set as _objNull_ then players choose where vehicles spawn
3. Action Condition (Bool/Code/String) - Optional, defaults to true - Custom condition for if a player can use the vehicle spawner

### Examples
Players can interact with the vehicleSpawner object to spawn vehicles from "VehiclePool", the vehicle will spawn on the vehicleSpawnPos object:

	[
		vehicleSpawner,
		"VehiclePool",
		vehicleSpawnPos
	] call VMF_fnc_vehicleSpawner;

Group leaders can interact with the vehicleSpawner object to spawn vehicles from "damagedPlayerTanks", they can choose where the vehicles spawn:


	[
		vehicleSpawner,
		"VehiclePool",
		objNull,
		{leader player isEqualTo player}
	] call VMF_fnc_vehicleSpawner;


# Usage during mission

Players can interact with the Vehicle Spawner to open the Vehicle Spawn UI, where they can review the details of the defined vehicles, and choose one to spawn.

<img width="985" height="806" alt="Capture" src="https://github.com/user-attachments/assets/98c77f01-0c88-4b2e-a2f8-e003f9622a17" />

# Removing Vehicle Spawner

The Vehicle Spawner system is not enabled by default in the template, however some cleanup should be done if you don't want to use it.

Within the template mission the example setup should be deleted.

<img width="925" height="700" alt="image" src="https://github.com/user-attachments/assets/0cf4f78f-a170-4777-b5c7-7eb5ec9c5867" />

Additionally, the following commented out lines can be removed from [initServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initServer.sqf):

<img width="625" height="163" alt="image" src="https://github.com/user-attachments/assets/c0f079a5-4c26-4fd4-b6ed-395a6bee5ca5" />



