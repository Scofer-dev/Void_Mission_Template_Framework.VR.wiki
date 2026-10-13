# [VMF_fnc_deleteVehicle](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/custom/fnc_deleteVehicle.sqf)
A quick cleanup function to delete a vehicle and its crew.



# Execution & Locality
This function can be called using _**call**_, _**spawn**_, or _**remoteExec**_.

Ideally the function should be executed where the vehicle is local.

# Syntax
[groupLeader] call VMF_fnc_deleteVehicle

## Parameters
* groupLeader: Object - The group leader of the vehicle to be deleted.

The main intention is for use in vehicle waypoints to delete the vehicle when all waypoints are complete, and as such requires the group leader to be passed to it.

# Examples
Delete vehicle commanded by unit with the variable name tankCommander

	[tankCommander] call VMF_fnc_deleteVehicle;

Delete vehicle commanded by unit with the variable name vehicleLeader, remoteExecuted to where that unit is local

	[vehicleLeader] remoteExec ["VMF_fnc_deleteVehicle",vehicleLeader];


Code put in the On Activation field of a vehicles final waypoint:

	[this] call VMF_fnc_deleteVehicle