# Introduction
The Safe Start system makes players immune to damage at mission start, and stops them doing various actions such as shooting, throwing grenades, and being damaged by WebKnights Melee.

While this is active players also have access to their limited Personal Arsenal so they can alter loadout before the mission starts.

# Configuration
Safe Start is activated in [initPlayerServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initPlayerServer.sqf). It's JIP compatible, checking if Safe Start has been disabled before enabling it for a player.

You know Safe Start is active if you see this in the bottom left corner:

<img width="229" height="41" alt="Capture" src="https://github.com/user-attachments/assets/34287d39-f753-4dbb-b5f0-38235b6130ed" />
