# [VMF_fnc_playerParadrop](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/custom/fnc_playerParadrop.sqf)
This system allows a mission maker to automatically paradrop chosen players onto a position of their choice.

The paradrop is **fully** automated, players will be teleported into a spawned plane, have their backpack data saved and replaced by a parachute, automatically ejected from the plane and automatically have their parachute opened. Once they land they get their original backpack restored.

# Execution & Locality
The function can be executed using _**call**_, _**spawn**_, or _**remoteExec**_.

The function **must** be executed on the **server**.

# Syntax
`[aircraftClass,dropPosition,direction,players,planeSide,parachuteBackpack] remoteExec ["VMF_fnc_playerParadrop",2];`

## Parameters
* aircraftClass: String - Classname of the type of aircraft that will carry and drop the players, ensure it has enough seats
* dropPosition: Array - Where the drop will happen. Z-pos is the drop height. Note that planes typically complete waypoints from further away
* direction: Number - Direction plane will fly
* players: Array - The players that will be dropped from the plane
* planeSide: Side (Optional, default west) - The side the plane will be on, can be civilian to prevent being shot by AI
* parachuteBackpack: String (Optional, default "B_Parachute") - Classname of a parachute backpack given to players

### Getting players
Entering all the players into the player array would be tedious, so you can do some things to automate it.

One way is to synchronise all your players to an object or logic entity, and get them all using the [synchronizedObjects](https://community.bistudio.com/wiki/synchronizedObjects) command, and passing the result of that to the function. You can synchronise different players to different objects if you want players to be paradropped using multiple function calls.

If you want/need more than one plane for all your players on a single drop you can split them between two using the following method:

	private _players = []; 
	if (isMultiPlayer) then { 
		_players = playableUnits select {!(_x isKindOf "VirtualMan_F")}; 
	} else { 
		//Makes it work in singleplayer for testing
		_players = switchableUnits select {!(_x isKindOf "VirtualMan_F")}; 
	}; 

	private _playerArray_1 = []; 
	private _playerArray_2 = []; 

	{ 
		if (_forEachIndex mod 2 == 1) then { 
			_playerArray_1 pushBack _x; 
		} else { 
			_playerArray_2 pushBack _x; 
		}; 
	} forEach _players;

You can then pass `_playerArray_1` and `_playerArray_2` to two separate calls of the function.


# Examples

Local execution on server

	[ 
		"LIB_C47_Skytrain",
		[1500,3050,300],
		90,
		[playerOne,playerTwo,playerThree],
		civilian,
		"B_Parachute"
	] call VMF_fnc_playerParadrop;

Remote execution onto server

	[ 
		"LIB_C47_Skytrain",
		[1500,3050,300],
		90,
		[playerOne,playerTwo,playerThree],
		civilian,
		"B_Parachute"
	] remoteExec ["VMF_fnc_playerParadrop",2];