# Introduction
Various features have been added to the framework that focus on presentation to improve the cinematic and ambiance of a mission.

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
