This system allows a mission maker to save custom made units/vehicles and spawn them as Zeus using a module, with the ability to spawn random groups/vehicles, and randomise the loadouts of units.

# [RGS_fnc_defineGroup](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/randomGroupSpawner/fnc_defineGroup.sqf)
Saves groups synchronised to a passed object to a pool of groups that can be spawned from.

The following information about units in the groups is saved:
* Loadout
* Rank
* Face
* [Skills](https://community.bistudio.com/wiki/Arma_3:_AI_Skill)

## Execution & Locality
This function can be executed using _**call**_, _**spawn**_, or _**remoteExec**_.

The function **must** be executed on the **server**.

In the mission template the function is executed in [defineRGS.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/defineRGS.sqf) via [initServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initServer.sqf).

## Syntax
`[syncObject,poolName(s),deleteGroups,unitInit,helmets,facewear,uniforms,vests,vackpacks] call RGS_fnc_defineGroup;`

### Parameters
* syncObject: Object - The object groups to be saved are synchronised to
* poolName(s): String/Array of Strings - The name(s) of pools groups will be saved to.
* deleteGroups: Bool (Optional, default true) - Deletes the template groups once they're saved
* unitInit: Code (Optional, default {}) - Code executed on each unit when it spawns. Refer to unit with _**_unit**_
* helmets: Array of Strings (Optional, default []) - Helmets that units can randomly be given
* facewear: Array of Strings (Optional, default []) - Facewear that unit can randomly be given
* uniforms: Array of Strings (Optional, default []) - Uniforms that unit can randomly be given
* vests: Array of Strings (Optional, default []) - Vests of vest that units can randomly be given
* backpacks: Array of Strings (Optional, default []) - Backpacks that units can randomly be given, units without a backpack originally don't get one

## Examples
Defines groups synchronised to object opforSquads to a pool called "OPFOR Squads" with minimum parameters:
`[opforSquads,"OPFOR Squads"] call RGS_fnc_defineGroup;

Defines groups synchronised to object opforTeams to a pool called "OPFOR Teams", units will have 50% damage on spawn, and their loadouts will be randomised with the passed equipment:

	[
		opforTeams,["OPFOR Teams"],
		true,
		{_unit setDamage 0.5},
		["H_Bandanna_camo","H_Booniehat_khk","H_Hat_grey"],
		["G_Balaclava_Halloween_01","G_Bandanna_RedFlame1","G_Sport_BlackWhite"],
		["U_C_Journalist","U_Rangemaster","U_I_G_Story_Protagonist_F"],
		["V_HarnessOGL_brn","V_TacVest_brn","V_PlateCarrier1_blk"],
		["B_TacticalPack_mcamo","B_FieldPack_ocamo","B_AssaultPack_dgtl"]
	] call RGS_fnc_defineGroup;

**Note**: While AI can be spawned as sides that they don't start as (for example spawning a CSAT unit as BLUFOR) this can cause unintended behaviour such as AI technically on the same side shooting at each other. To mitigate this it's recommended to define units that are the same side you intend to spawn them as.

# [RGS_fnc_defineVehicle](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/randomGroupSpawner/fnc_defineVehicle.sqf)
Saves vehicles synchronised to a passed object to a pool of vehicles that can be spawned from.

The following information about vehicles is saved:
* Textures
* Components
* Pylons
* Crew & Passengers

If a vehicle is empty it will spawn with its default crew.

The following information about units in vehicles is saved:
* Loadout
* Rank
* Face
* [Skills](https://community.bistudio.com/wiki/Arma_3:_AI_Skill)

## Execution & Locality
This function can be executed using _**call**_, _**spawn**_, or _**remoteExec**_.

The function **must** be executed on the **server**.

In the mission template the function is executed in [defineRGS.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/defineRGS.sqf) via [initServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initServer.sqf).

## Syntax
`[syncObject,poolName(s),deleteGroups,unitInit,vehicleInit,helmets,facewear,uniforms,vests,vackpacks] call RGS_fnc_defineVehicle;`

### Parameters
* syncObject: Object - The object groups to be saved are synchronised to
* poolName(s): String/Array of Strings - The name(s) of pools groups will be saved to.
* deleteGroups: Bool (Optional, default true) - Deletes the template groups once they're saved
* unitInit: Code (Optional, default {}) - Code executed on each unit when it spawns. Refer to unit with _**_unit**_
* vehicleInit: Code (Optional, default {}) - Code executed on each vehicle when it spawns. Refer to vehicle with _**_vehicle**_
* helmets: Array of Strings (Optional, default []) - Helmets that units can randomly be given
* facewear: Array of Strings (Optional, default []) - Facewear that unit can randomly be given
* uniforms: Array of Strings (Optional, default []) - Uniforms that unit can randomly be given
* vests: Array of Strings (Optional, default []) - Vests of vest that units can randomly be given
* backpacks: Array of Strings (Optional, default []) - Backpacks that units can randomly be given, units without a backpack originally don't get one

## Examples
Defines vehicles synchronised to object opforCars to a pool called "OPFOR Cars" with minimum parameters:
`[opforCars,"OPFOR Cars"] call RGS_fnc_defineVehicle;

Defines vehicles synchronised to object opforTransport to a pool called "OPFOR Transports", units will have 50% damage on spawn, vehicles will have 50% fuel on spawn, and units loadouts will be randomised with the passed equipment:

	[
		opforTeams,["OPFOR Teams"],
		true,
		{_unit setDamage 0.5},
		{_vehicle setFuel 0.5},
		["H_Bandanna_camo","H_Booniehat_khk","H_Hat_grey"],
		["G_Balaclava_Halloween_01","G_Bandanna_RedFlame1","G_Sport_BlackWhite"],
		["U_C_Journalist","U_Rangemaster","U_I_G_Story_Protagonist_F"],
		["V_HarnessOGL_brn","V_TacVest_brn","V_PlateCarrier1_blk"],
		["B_TacticalPack_mcamo","B_FieldPack_ocamo","B_AssaultPack_dgtl"]
	] call RGS_fnc_defineGroup;

**Note**: While AI can be spawned as sides that they don't start as (for example spawning a CSAT unit as BLUFOR) this can cause unintended behaviour such as AI technically on the same side shooting at each other. To mitigate this it's recommended to define units that are the same side you intend to spawn them as.

# [defineRGS.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/defineRGS.sqf)
To centralise defining multiple pools of groups and vehicles and making it easier the mission template files makes use of defineRGS.sqf which is executed via [initServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initServer.sqf).

In the file multiple arrays are provided for entering equipment classnames which are then passed to the define functions. These arrays can be set to [] if you don't want that equipment slot randomised.

Arrays with different variable names can be used for different define functions, so different pools of groups/vehicles have different randomised loadouts.

# Spawning Groups/Vehicles
Groups and Vehicles can be spawned in Zeus by making use of the **Spawn Group** and **Spawn Vehicle** modules under the *Random Group Spawner** category.

When placed the Zeus can choose which pre-defined pool of Groups or Vehicles to spawn from, and which side to spawn them as.

**Note**: While AI can be spawned as sides that they don't start as (for example spawning a CSAT unit as BLUFOR) this can cause unintended behaviour such as AI technically on the same side shooting at each other. To mitigate this it's recommended to define units that are the same side you intend to spawn them as.

<img width="660" height="206" alt="image" src="https://github.com/user-attachments/assets/95e0b742-dfef-4691-86f1-8ec107df85fa" />

# Removing Random Group Spawner
If you don't want to use the Random Group Spawner it can be disabled by removing the following line from [initServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initServer.sqf): 

<img width="214" height="29" alt="image" src="https://github.com/user-attachments/assets/d8430454-908d-4bad-b62a-81c5875f207d" />

Optionally, you can also removing the following lines from [initPlayerLocal.sqf] to remove the Spawn Group and Spawn Vehicle Zeus modules:

<img width="531" height="347" alt="image" src="https://github.com/user-attachments/assets/eb20e67c-1235-4834-9f54-adcd6aaf1a1a" />

Within the template mission the example setup should also be deleted:

<img width="1169" height="760" alt="image" src="https://github.com/user-attachments/assets/bf88da64-082f-476f-a42c-073729cf1ce4" />


