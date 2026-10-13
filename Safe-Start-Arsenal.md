# [VMF_fnc_addArsenal](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/arsenal/fnc_addArsenal.sqf)
Adds a Personal Arsenal that players can access using ACE Self-Interact to alter their loadouts to suit their preferences. The Arsenal is limited, only allowing players to take equipment defined by the mission maker.

Players will always have access to the equipment they start with, additional equipment can be added with an array of equipment classnames passed to the function.

The Arsenal is only accessible when [Safe Start](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/wiki/Safe-Start) is active. You know Safe Start is active if you see this in the bottom left corner after loading into the mission:

<img width="229" height="41" alt="Capture" src="https://github.com/user-attachments/assets/34287d39-f753-4dbb-b5f0-38235b6130ed" />

# Execution & Locality
This function can be called using _**call**_, _**spawn**_, or _**remoteExec**_.

The function is **local** to each player, and should be executed individually by each player that needs the system.

In the mission template Safe Start Arsenal is activated in [initPlayerLocal.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initPlayerLocal.sqf). It's JIP compatible.

# Syntax
`[equipmentClassnames] spawn VMF_fnc_addArsenal;`

## Parameters
* equipmentClassnames: Array of Strings - (Optional, default []) - Classnames of equipment players can get in the Arsenal

***

All the function needs is an array of classnames, however this can be a rather large list, so an organisational file called [arsenalArrays.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/arsenalArrays.sqf) has been provided where a mission maker can add all the equipment they want players to have access to.

By default this is then be read and passed to the function at mission start.

There are various ways to get the classnames of equipment, personally I get it from the ACE Arsenal by pressing Ctrl+C after clicking on the equipment I want, then pasting it into the relevant array.

All equipment classnames must be in "quotation marks" and comma separated, which can be tedious if you have a lot of classnames. Many programs such as Visual Studio Code and Notepad++ allow you to easily edit multiple lines at once. Hold Shift+Alt then click and drag along the start of each line. Enter the first mark, hit end on your keyboard, enter the second mark, then add a comma. Finally, remove the comma from the final line item.

<img width="210" height="177" alt="Recording 2026-10-12 at 13 17 02" src="https://github.com/user-attachments/assets/b654becc-0cd9-4b89-bfdf-05b074432ecd" />

## Advanced Configuration
The Arsenal is added per player, but with the default setup of [arsenalArrays.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/arsenalArrays.sqf) all players will have the same items available (not including items specific players start with that others don't). However, as it is per player you can have checks in the file to check things about the player, such as what uniform they have or anything else, and change what equipment they get based on that.

An example from a previously run WW2 mission is shown below, where players got different helmets and uniforms available to them depending on what uniform they start with:

<img width="333" height="760" alt="image" src="https://github.com/user-attachments/assets/6ee83a2c-faa0-45a2-86f5-5f4c41919cc8" />

# RemoveSafe Start Arsenal
If you don't want the Safe Start Arsenal in your mission it can be removed by deleting the following lines from [initPlayerLocal.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initPlayerLocal.sqf)

<img width="566" height="43" alt="image" src="https://github.com/user-attachments/assets/85850e79-e00c-4877-8f3e-255515514d51" />
