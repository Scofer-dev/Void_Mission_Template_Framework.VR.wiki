# [VMF_fnc_zeusHint](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/adminMenu/fnc_zeusHint.sqf)
Displays a hint only visible to logic entity players, likely those playing as Zeus.

The original inspiration for this was having an easy way to let a Zeus know if a task update with triggered as logic entities do not see tasks.

# Execution & Locality
This function can be called using _**call**_, _**spawn**_, or _**remoteExec**_.

The function can be executed globally and it will only show the hint to logical Zeus'.

Executing this function on the server does nothing.

# Syntax

`[title,text,duration] remoteExec ["VMF_fnc_zeusHint",[0,-2] select isDedicated];`

## Parameters
* title: String - Hint title
* text: String - Hint body text
* duration: Number - (Optional, default 5) - How long the hint is displayed for

Note that a different hint is displayed depending on if the curator camera is open or not at the time.

If the Zeus is in the curator camera then an advanced hint with the title and text will be displayed for the duration, otherwise only a regular hint will be shown using the text.

# Example
The only place in the framework where this is present by default is [VMF_fnc_missionUpdate](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/eventSystem/fnc_missionUpdate.sqf), where it tells the Zeus which event was executed, useful if you're sometimes calling VMF_fnc_missionUpdate events with triggers.

	[
		"Event Activated",
		format ["Event: %1",_messageType],
		5
	] remoteExec ["VMF_fnc_zeusHint",[0,-2] select isDedicated];

The function can be remoteExecuted globally, and will only display the hint to Zeus.

	["Task Update","Objective Task Completed",5] remoteExec ["VMF_fnc_zeusHint",0];