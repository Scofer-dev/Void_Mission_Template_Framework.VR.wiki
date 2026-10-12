# [VMF_fnc_subtitles](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/custom/fnc_subtitles.sqf)
Displays the given subtitles at the correctly defined moments. Each array added to the parameters represents one subtitle.

This is a custom alternative to the base Arma 3 [BIS_fnc_EXP_camp_playSubtitles](https://community.bistudio.com/wiki/BIS_fnc_EXP_camp_playSubtitles) that puts the subtitles at the top of the screen instead of the bottom where it sometimes overlaps with the DUI radar.

## Execution & Locality
The function should be executed using either _**spawn**_ for local execution, or _**remoteExec**_ for individual remote or global execution.

Using _**call**_ is not recommended in most cases as otherwise any code after it won't execute until the subtitles are complete.

Executing this function on the server does nothing.

# Syntax
`[[subtitleDetails1],[subtitleDetails2], ...] spawn VMF_fnc_subtitles;`

## Parameters 
subtitleDetailN: Array - Each array has the following parameters:

* Speaker: String - The subtitles title
* Text: String - The subtitle text
* Timing: Number - When the subtitle will be played

# Examples
Play subtitles on local machine:

	[
		["ION HQ", "Knight Flight, clear for take-off",0],
		["Knight 1-1", "Howdy folks. Welcome to Knight Flight. Please keep your hands and feet inside the aircraft and remain seated at all times. We hope you have a pleasant flight today.",6],
		["Knight 1-1", "The local military has already got the enemy boxed in, but they're poorly trained. You better do this right and secure those hostages before the bloodbath starts.",25],
		["Knight 1-1", "30 seconds to touchdown",45],
		["Knight 1-1", "10 seconds",65],
		["Knight 1-1", "Touchdown. Thank you for flying ION Airlines.",75]
	] spawn VMF_fnc_subtitles;

Play subtitles for all clients:

	[
		["ION HQ", "Knight Flight, clear for take-off",0],
		["Knight 1-1", "Howdy folks. Welcome to Knight Flight. Please keep your hands and feet inside the aircraft and remain seated at all times. We hope you have a pleasant flight today.",6],
		["Knight 1-1", "The local military has already got the enemy boxed in, but they're poorly trained. You better do this right and secure those hostages before the bloodbath starts.",25],
		["Knight 1-1", "30 seconds to touchdown",45],
		["Knight 1-1", "10 seconds",65],
		["Knight 1-1", "Touchdown. Thank you for flying ION Airlines.",75]
	] remoteExec ["VMF_fnc_subtitles",[0,-2] select isDedicated];

