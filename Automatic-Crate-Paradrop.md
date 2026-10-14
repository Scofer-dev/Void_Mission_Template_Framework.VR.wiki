# [VMF_fnc_playerParadrop](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/custom/fnc_playerParadrop.sqf)
The Automatic Crate Paradrop system allows a mission maker to have a pre-made crate of equipment paradropped to a location of their choice.

# Execution & Locality
The function can be executed using _**call**_, _**spawn**_, or _**remoteExec**_.

The function **must** be executed on the **server**.

# Syntax
`[aircraftClass,crate,dropPosition,direction,side,parachuteClass,parachuteOffset] remoteExec ["VMF_fnc_playerParadrop",2];`

## Parameters
* aircraftClass: String - Classname of the type of aircraft that will drop the crate
* crate: Object - Variable name of pre-made crate to be paradropped
* dropPosition: Array - Where the drop will happen. Z-pos is the drop height. Note that planes typically complete waypoints from further away
* direction: Number - Direction plane will fly
* side: Side (Optional, default west) - The side the plane will be on, set as civilian if you want no risk of it being shot by AI
* parachute: String (Optional, default "B_Parachute_02_F") - Classname of a parachute to be attached to the crate
* parachuteOffset: Array (Optional, default [0,0,2]) - Position [offset](https://community.bistudio.com/wiki/attachTo) of parachute attachment

# Example

Local execution on server

	[ 
		"LIB_C47_Skytrain",
		supplyBox_1,
		[1082,1829,100],
		180, 
		civilian, 
		"B_Parachute_02_F",
		[0,0,2]
	] call VMF_fnc_crateParadrop;

Remote execution onto server

	[ 
		"LIB_C47_Skytrain",
		supplyBox_1,
		[1082,1829,100],
		180, 
		civilian, 
		"B_Parachute_02_F",
		[0,0,2]
	] remoteExec ["VMF_fnc_crateParadrop",2];