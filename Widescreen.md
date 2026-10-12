# [VMF_fnc_widescreen](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/custom/fnc_widescreen.sqf)
Displays a cinematic widescreen effect for players with an optional title card in the bottom right corner.

# Execution & Locality
The function should be executed using either _**spawn**_ for local execution, or _**remoteExec**_ for individual remote or global execution.

Using _**call**_ is not recommended in most cases as otherwise any code after it won't execute until the widescreen is complete.

Executing this function on the server does nothing.

# Syntax
[titleText,duration] spawn VMF_fnc_widescreen;

## Parameters
* titleText: String - (Optional, default "") - Title card text
* duration: Number - (Optional, default 8) - How long the widescreen lasts for


## Examples
Display widescreen on local machine

	["Fire for Effect"] spawn VMF_fnc_widescreen;

Display widescreen for all clients

	["Fire for Effect",6] remoteExec ["VMF_fnc_widescreen",[0,-2] select isDedicated];

