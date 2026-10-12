# Introduction
Various features have been added to the framework that focus on presentation to improve the cinematic and ambiance of a mission.



# Subtitles
Displays custom subtitles at the top of the screen for players. Should be spawned and formatted the same way as [BIS_fnc_EXP_camp_playSubtitles](https://community.bistudio.com/wiki/BIS_fnc_EXP_camp_playSubtitles) with as many subtitles as needed for a sequence.

Can be used to good effect in the Event System [VMF_fnc_missionUpdate](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/wiki/Event-System#configuration) function.

## Example
	[
		["ION HQ", "Knight Flight, clear for take-off",0],
		["Knight 1-1", "Howdy folks. Welcome to Knight Flight. Please keep your hands and feet inside the aircraft and remain seated at all times. We hope you have a pleasant flight today.",6],
		["Knight 1-1", "The local military has already got the enemy boxed in, but they're poorly trained. You better do this right and secure those hostages before the bloodbath starts.",25],
		["Knight 1-1", "30 seconds to touchdown",45],
		["Knight 1-1", "10 seconds",65],
		["Knight 1-1", "Touchdown. Thank you for flying ION Airlines.",75]
	] spawn BIS_fnc_EXP_camp_playSubtitles;

