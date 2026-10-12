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


# Widescreen
Displays a cinematic widescreen effect for players with an optional title card in the bottom right corner. Should be spawned locally to each player that should see it.

Can be used to good effect in the Event System [VMF_fnc_missionUpdate](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/wiki/Event-System#configuration) function.

## Example
The function has 1 parameter:

	["Fire for Effect"] spawn VMF_fnc_widescreen;

# Fade Effect
A slightly modified version of [BIS_fnc_fadeEffect](https://community.bistudio.com/wiki/BIS_fnc_fadeEffect) to make it compatible with things like [VMF_fnc_showSubtitles](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/wiki/Presentation-Features#subtitles) and the base game [titleText](https://community.bistudio.com/wiki/titleText) command. Should be spawned locally to each player that should see it. Note that once it has faded in it will remain until another function call fades it out again.

Can be used to good effect in the Event System [VMF_fnc_missionUpdate](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/wiki/Event-System#configuration) function.

## Example
The function has 5 parameters:

0. Fade in (Bool)
1. Fade Colour (String) - Only accepts "BLACK" or "WHITE"
2. Fade Duration (Number)
3. Blur (Bool)
4. Music (String)

Fade in a black screen over 5 seconds with blur and play music with classname "bloodOnTheRisers"
	
	[
		true,
		"BLACK",
		5,
		true,
		"bloodOnTheRisers"
	] spawn VMF_fnc_fadeEffect;

Fade out a black screen back to normal vision over 5 seconds
	
	[
		false,
		"BLACK",
		5
	] spawn VMF_fnc_fadeEffect;
