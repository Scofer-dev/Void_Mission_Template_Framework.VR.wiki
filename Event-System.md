# Introduction

This system allows a mission maker to code custom made events then easily activate them with Zeus.

# Configuration

Events are created in [initServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initServer.sqf) using [VMF_fnc_addEvent](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/eventSystem/fnc_addEvent.sqf). Each event you want needs to be added with its own addEvent function call.

Events are located **local** to the Zeus that executes them, so bear in mind that when code needs to be executed on the server or all players you'll need to use commands such as [setVariable](https://community.bistudio.com/wiki/setVariable) with its public parameter, [publicVariable](https://community.bistudio.com/wiki/publicVariable), or [remoteExec](https://community.bistudio.com/wiki/remoteExec).

Some pre-made events for player respawn waves, disabling safe start, completing the mission and failing the mission are provided in [initServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initServer.sqf).

To simplify things I make use of a customisable function called [VMF_fnc_missionUpdate](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/eventSystem/fnc_missionUpdate.sqf). There you can see how I set up each event with its own client and server code execution.

Note that you don't have to use the event system itself, but you can still use and call [VMF_fnc_missionUpdate](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/eventSystem/fnc_missionUpdate.sqf) directly using triggers or whatever other system you want to use, it can simply act as a centralised place for all your custom code.

## Event Example

In [initServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initServer.sqf) the following is written to add the Mission Live event, it does a global remoteExecute of the missionUpdate function with the parameter 1.

<img width="531" height="124" alt="image" src="https://github.com/user-attachments/assets/4c23b849-c1bb-4bf1-9eb2-9121f45fbd0d" />

In [VMF_fnc_missionUpdate](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/eventSystem/fnc_missionUpdate.sqf) the event in switch case 1 has two code blocks, one for clients under [hasInterface](https://community.bistudio.com/wiki/hasInterface), and one for the server under [isServer](https://community.bistudio.com/wiki/isServer).

By default this event only calls the mission start function on the server that disables safe start, but code can be added in the client block to do things such as play music, show subtitles, or anything else that you want each client to do.

<img width="414" height="304" alt="image" src="https://github.com/user-attachments/assets/16d18fda-578a-4bd6-a136-c192925541a2" />

If you want mutually exclusive events then the function [VMF_fnc_removeEvent](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/eventSystem/fnc_removeEvent.sqf) can be used to remove an event without executing it.

Examples of this can be seen in the templates [initServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initServer.sqf) with the Mission Success and Mission Failure events.

<img width="522" height="268" alt="image" src="https://github.com/user-attachments/assets/a8d27273-af06-45d9-8295-fa099716e781" />

In [VMF_fnc_missionUpdate](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/eventSystem/fnc_missionUpdate.sqf) those events end the mission with different debriefs defined in the [description.ext](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/description.ext), and also remove the event for the other ending so both cannot be called in the same mission.

<img width="733" height="651" alt="image" src="https://github.com/user-attachments/assets/1d3544ab-4ec5-4da8-b40e-a77fb529143e" />

# Usage during mission

Events can be called in Zeus by placing a **Call Custom Event** module listed under the **Void Mission Framework** category. You select which event you want to execute, confirm it, and the event will execute.

# Removing Event System

If you do not wish to use the event system then all of the pre-defined events in [initServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initServer.sqf) can be removed.

<img width="550" height="551" alt="image" src="https://github.com/user-attachments/assets/0d3d7a34-13aa-4733-af3e-d0db481d371d" />

Additionally, you can also remove the following from [initPlayerLocal.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initPlayerLocal.sqf) to get rid of the module, however this module won't do anything anyway if no events have been defined.

<img width="333" height="145" alt="image" src="https://github.com/user-attachments/assets/f68feb90-e38b-42b9-812f-772d54703b2a" />
