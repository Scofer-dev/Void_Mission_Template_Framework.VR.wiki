# [VMF_fnc_battlefieldSounds](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/custom/fnc_battlefieldSounds.sqf)
Plays distant battlefield sound for players during the mission.

# Execution & Locality
The function should be executed using either _**spawn**_ for local execution, or _**remoteExec**_ for individual remote or global execution.

Using _**call**_ is not recommended as the function is an infinite loop, and therefore any code after it won't be executed.

Executing this function on the server does nothing.

# Syntax

`[enableFirefightSounds,enableExplosionSound,enableAircraftSounds] spawn VMF_fnc_battlefieldSounds;`

## Parameters

0. enableFirefightSounds (Bool) - Adds base game distant firefight sounds to the array of playable sounds
1. enableExplosionSound (Bool) - Adds base game distant explosion sounds to the array of playable sounds
2. enableAircraftSounds (Bool) - Adds base game distant aircraft sounds to the array of playable sounds

# Example
The framework mission template executes the function by default in [initPlayerLocal.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initPlayerLocal.sqf), which executes it for each player individually.

	[
		true,
		true,
		false
	] spawn VMF_fnc_battlefieldSounds;