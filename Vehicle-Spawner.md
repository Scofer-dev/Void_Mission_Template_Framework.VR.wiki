This systems allows a mission maker to define a pool of vehicles that players can spawn from a set vehicle spawner owner.

<img width="785" height="606" alt="Capture" src="https://github.com/user-attachments/assets/98c77f01-0c88-4b2e-a2f8-e003f9622a17" />

# [VMF_fnc_defineVehicles](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/vehicleSpawner/fnc_defineVehicles.sqf)
Saves vehicles synchronised to a passed object to a pool of vehicles that can be spawned from.

The following information about vehicles is saved:
* Class Name
* Appearance
* Equipment Storage
* Pylons
* ACE Wheel and Track Cargo
* ACE Rearm Cargo
* ACE Fuel Cargo Volume
* ACE Is Repair Vehicle
* ACE Is Medical Vehicle

The following variables can optionally be set on individual vehicles in their init:
* `this setVariable ["VMF_vehicleName","NAME HERE"];` - Sets vehicle name, if unset default vehicle name is used
* `this setVariable ["VMF_vehicleInit",{CODE HERE}];` - Code executed when particular vehicle spawns, refer to vehicle with __vehicle_ or __this_
* `this setVariable ["VMF_camoSelection",["CAMO","CLASSNAMES","HERE"]];` Selection of camos players can choose between 

## Execution & Locality
This function can be executed using _**call**_, _**spawn**_, or _**remoteExec**_.

The function **must** be executed on the **server**, with an execution per event.

In the mission template the function is executed in [initServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initServer.sqf)

## Syntax
`[syncObject,poolName,disableNVG,disableThermals,vehicleInit,deleteVehicles] call VMF_fnc_defineVehicles;`

### Parameters
* syncObject: Object - The object vehicles to be saved are synchronised to
* poolName: String (Optional, default "Vehicles") - The name of the pool the vehicles will be saved to
* disableNVG: Bool (Optional, default false) - Disables nightvision sights for vehicles
* disableThermals: Bool (Optional, default false) - Disables thermal sights for vehicles
* vehicleInit: Code (Optional, default {}) - Code executed when any of the vehicles are spawned
* deleteVehicles: Bool (Optional, default true) - Deletes the template vehicles once they're saved

## Examples
Defines vehicles synchronised to object playerVehicles with minimum parameters, vehicles will be saved to the default pool "Vehicles":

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

# [VMF_fnc_vehicleSpawner](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/vehicleSpawner/fnc_vehicleSpawner.sqf)
Allows players to spawn vehicles from a predefined vehicle pool from a spawner object.

## Execution & Locality
This function can be executed using _**call**_, _**spawn**_, or _**remoteExec**_.

The function **must** be executed on the **server**, with an execution per event.

In the mission template the function is executed in [initServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initServer.sqf)

## Syntax
`[spawnerObject,poolName,spawnPosition,actionCondition] call VMF_fnc_vehicleSpawner;`

### Parameters
* spawnerObject: Object/Array of Objects - The object(s) players interact with to spawn vehicles
* poolName: String (Optional, default "Vehicles") - The predefined vehicle pool vehicles will be spawned from
* spawnPosition: Object (Optional, default objNull) - Where vehicles will spawn, if unset or `objNull` then players choose where vehicles spawn
* actionCondition: Bool/Code/String (Optional, default true) - Custom condition for if a player can use the vehicle spawner

## Examples
Players can interact with the vehicleSpawner object to spawn vehicles from "VehiclePool", the vehicle will spawn on the vehicleSpawnPos object:

	[
		vehicleSpawner,
		"VehiclePool",
		vehicleSpawnPos
	] call VMF_fnc_vehicleSpawner;

Group leaders can interact with the vehicleSpawnerOne or vehicleSpawnerTwo object to spawn vehicles from "damagedPlayerTanks", they can choose where the vehicles spawn:


	[
		[vehicleSpawnerOne,vehicleSpawnerTwo],
		"VehiclePool",
		objNull,
		{leader player isEqualTo player}
	] call VMF_fnc_vehicleSpawner;

***

A number of safeguards are in place to limit the ability for vehicles to explode when spawned.

* If a spawn position is set then any existing vehicle in the spawn position will first be deleted.
* If a spawn position hasn't been set and players can choose where a vehicle spawns, then a bounding box system is used to prevent players from spawning the vehicle if its spawn position collides with another object.




# Removing Vehicle Spawner
The Vehicle Spawner system is not enabled by default in the template, however some cleanup should be done if you don't want to use it.

Within the template mission the example setup should be deleted.

<img width="925" height="700" alt="image" src="https://github.com/user-attachments/assets/0cf4f78f-a170-4777-b5c7-7eb5ec9c5867" />

Additionally, the following commented out lines can be removed from [initServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initServer.sqf):

<img width="625" height="163" alt="image" src="https://github.com/user-attachments/assets/c0f079a5-4c26-4fd4-b6ed-395a6bee5ca5" />



