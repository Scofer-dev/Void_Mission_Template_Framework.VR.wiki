# Introduction
Various features have been added to the framework that focus on presentation to improve the cinematic and ambiance of a mission.

# Battlefield Sounds
Starts a loop that randomly plays distant battlefield sounds during the mission.

This should be spawned locally to players and is called in [initPlayerLocal.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initPlayerLocal.sqf) by default.

## Example
The function has 3 parameters:

	[
		true,	//Enable firefight sounds
		true,	//Enable explosion sounds
		false	//Enable aircraft sounds
	] spawn VMF_fnc_battlefieldSounds;

