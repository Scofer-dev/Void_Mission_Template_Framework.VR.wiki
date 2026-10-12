The function [VMF_fnc_deleteVehicle](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/custom/fnc_deleteVehicle.sqf) is a simple function that deletes a vehicle and all its crew. The main intention is for use in vehicle waypoints to delete the vehicle when all waypoints are complete, and as such requires the group leader to be passed to it.

# Parameters
This function has 1 parameter, and should ideally be executed where the vehicle is local.

# Examples
Delete vehicle commanded by unit with the variable name tankCommander

	[tankCommander] call VMF_fnc_deleteVehicle;

Delete vehicle commanded by unit with the variable name vehicleLeader, remoteExecuted to where that unit is local

	[vehicleLeader] remoteExec ["VMF_fnc_deleteVehicle",vehicleLeader];


Code put in the On Activation field of a vehicles final waypoint:

	[this] call VMF_fnc_deleteVehicle