The function [VMF_fnc_battlefieldSounds](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/custom/fnc_battlefieldSounds.sqf) starts a loop that randomly plays distant battlefield sounds for players during the mission.

This should be spawned locally to players and is called in [initPlayerLocal.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initPlayerLocal.sqf) by default.

# Parameters
The function has 3 parameters to determine what kinds of sounds are played.

0. Enable Distant Firefight Sounds (Bool)
1. Enable Distant Explosion Sounds (Bool)
2. Enable Distant Aircraft Sounds (Bool)

# Example
Enable distant firefight and explosion sounds, but not distant aircraft sounds.

	[
		true,
		true,
		false
	] spawn VMF_fnc_battlefieldSounds;

