# [VMF_fnc_fadeEffect](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/custom/fnc_fadeEffect.sqf)
Easily carry out complex fading.

This is a custom alternative to [BIS_fnc_fadeEffect](https://community.bistudio.com/wiki/BIS_fnc_fadeEffect) to make it compatible with things like [VMF_fnc_showSubtitles](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/wiki/Presentation-Features#subtitles) and the [titleText](https://community.bistudio.com/wiki/titleText) command.

# Execution & Locality
The function should be executed using either _**spawn**_ for local execution, or _**remoteExec**_ for individual remote or global execution.

Using _**call**_ is not recommended in most cases as otherwise any code after it won't execute until the fade is complete.

Executing this function on the server does nothing.

Note that once you have faded in the black/white screen will remain until another function call fades it out again.

# Syntax

`[fadeIn,fadeColour,fadeDuration,blur,music] spawn VMF_fnc_fadeEffect;`

## Parameters
* fadeIn: Bool - (Optional, default true) - Fade in or out
* fadeColour: String - (Optional, default "BLACK") - Fade colour, only accepts "BLACK" or "WHITE"
* fadeDuration: Number - (Optional, default 0) - Fade duration in seconds
* blur: Bool - (Optional, default false) - Blur during fade
* music: String - (Optional, default "") - Music to start playing during fade

## Examples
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
	] remoteExec ["VMF_fnc_fadeEffect",[0,-2] select isDedicated];
