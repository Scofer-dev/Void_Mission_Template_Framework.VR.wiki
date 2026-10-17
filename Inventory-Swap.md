This system allows a mission maker to save custom loadouts from equipped template units and apply them to players through scripting or a Zeus module. Loadouts can be selected automatically from the player's role or chosen manually.

Template units can be deleted after their inventories are saved. Applying a swapped loadout also updates the player's respawn loadout.

# Setting Up invSwap

1. Place a logic entity in Eden and give it the variable name `invSwapLogic`.
2. Place AI units and equip each one with a loadout you want to save.
3. Disable **Player** and **Playable** on these template units.
4. Give each template a unique variable name, such as `kit_rifleman` or `kit_medic`.
5. Synchronise the template units to `invSwapLogic`.
6. Configure the kits and player role mappings in [invSwap/fnc_invSwapConfig.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/invSwap/fnc_invSwapConfig.sqf).

The framework already includes the following activation line in [initServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initServer.sqf):

```sqf
[missionNamespace getVariable ["invSwapLogic", objNull]] call VMF_fnc_invSwapCapture;
```

At mission startup, configured inventories are saved on the server and successfully captured template units are deleted. Client initialization is started automatically, including for players joining later.

**Note:** Capturing loadouts does not apply them to players. Players keep their existing equipment until a script or Zeus requests a swap. Players joining later receive the client setup, but are not automatically given a previously applied swap.

# [fnc_invSwapConfig.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/invSwap/fnc_invSwapConfig.sqf)

Defines the available kits, the player descriptions that select those kits, and the fallback role. The file runs automatically on every machine through `CfgFunctions` with `preInit = 1`.

## VMF_invSwapKits

Defines **which loadouts are available**. Each entry contains:

```sqf
[roleKey, templateSource, displayName]
```

### Parameters

* roleKey: String - A unique key used to select this kit in scripts and role mappings. Use consistent lowercase keys, such as `"medic"`.
* templateSource: String/Array - The quoted variable name of an equipped template unit, or a complete `getUnitLoadout` array.
* displayName: String (Optional) - The name displayed in the Zeus dropdown. Defaults to the role key when omitted.

### Example

```sqf
missionNamespace setVariable ["VMF_invSwapKits", [
    ["rifleman", "kit_rifleman", "Rifleman"],
    ["medic", "kit_medic", "Medic"],
    ["antitank", "kit_antitank", "AT Rifleman"]
]];
```

For example, `"medic"` selects the inventory saved from the unit named `kit_medic`, and appears as **Medic** in Zeus.

To use an exported inventory instead, replace the quoted template name with the complete loadout array. Keep the array as an array rather than a quoted string. Array sources do not require a corresponding template unit.

## VMF_invSwapRoles

Defines **which kit a player's role selects automatically**. Each entry contains:

```sqf
[playerDescription, roleKey]
```

### Parameters

* playerDescription: String - The player's Eden role description, written in lowercase.
* roleKey: String - A key defined in `VMF_invSwapKits`.

### Example

```sqf
missionNamespace setVariable ["VMF_invSwapRoles", [
    ["rifleman", "rifleman"],
    ["medic", "medic"],
    ["combat medic", "medic"],
    ["at rifleman", "antitank"]
]];
```

Both **Medic** and **Combat Medic** select the `"medic"` kit. Matching ignores capitalization and text after `@`, so **Combat Medic@Alpha** also selects that kit. The remaining description must match the configured text.

The role mapping uses the unit's role description, rather than its variable name or display name.

## VMF_invSwapDefaultRole

Selects the kit used when no role description matches:

```sqf
missionNamespace setVariable ["VMF_invSwapDefaultRole", "rifleman"];
```

The default role must refer to a configured kit.

## Overriding a Player's Role

Set `VMF_invSwapRole` on a playable unit to override description matching. For example, put this in the unit's Eden Init field:

```sqf
this setVariable ["VMF_invSwapRole", "medic", true];
```

The override takes priority over the role description and fallback. Set it to `""` to return to automatic description matching.

# [fnc_invSwapCapture.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/invSwap/fnc_invSwapCapture.sqf)

Saves configured inventories to the server cache and optionally deletes their template units. It also enables the client respawn support and Zeus module.

For named template sources, only configured, synchronised, non-playable person units are captured. Unconfigured synchronised objects are not deleted.

The cache stores inventory data for the current mission session.

## Execution & Locality

The function **must** execute on the **server**, after Eden objects have initialized. The template calls it from [initServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initServer.sqf).

Repeated calls after a completed capture return without recapturing the inventories.

## Syntax

```sqf
[syncObject, deleteTemplates] call VMF_fnc_invSwapCapture;
```

### Parameters

* syncObject: Object - The logic that the template units are synchronised to.
* deleteTemplates: Boolean (Optional, default true) - Deletes successfully captured template units after the inventories are saved.

## Examples

Save inventories and delete captured templates:

```sqf
[invSwapLogic] call VMF_fnc_invSwapCapture;
```

Save inventories and keep the templates:

```sqf
[invSwapLogic, false] call VMF_fnc_invSwapCapture;
```

**Note:** Keeping the templates does not make their saved kits update automatically. Later swaps use the captured inventory first.

## Returns

Boolean - `true` when the capture pass completes or has already completed; `false` when rejected or missing required setup. A completed pass can still contain failed kits. Missing templates, playable templates and invalid inventories are reported using `BIS_fnc_error`.

# [fnc_invSwap.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/invSwap/fnc_invSwap.sqf)

Applies a configured loadout to a connected, living player. The player can be identified by their unit object or a quoted Steam UID.

When no role key is supplied, the function selects a kit using the player's override, role description, then fallback role.

## Execution & Locality

The function **must** execute on the **server**. Server scripts can use **call** or **spawn**. An assigned Zeus can request a swap using **remoteExecCall** with server target `2`.

Remote requests from clients without an assigned curator are rejected. For an ordinary player interaction, arrange for the mission's server-side logic to request the swap.

The server resolves the inventory and sends it to the machine that owns the player, where the equipment is applied.

## Syntax

```sqf
[target, roleKey] call VMF_fnc_invSwap;
```

### Parameters

* target: Object/String - The connected, living player unit or their quoted Steam UID.
* roleKey: String (Optional, default "") - A configured kit key. An empty string uses automatic role matching.

## Examples

Apply the player's automatically selected kit from a server script:

```sqf
[playerUnit] call VMF_fnc_invSwap;
```

Apply a specific kit, regardless of the player's mapped role:

```sqf
[playerUnit, "medic"] call VMF_fnc_invSwap;
```

Apply a kit to a connected player using their UID:

```sqf
["PLAYER_STEAM_UID", "antitank"] call VMF_fnc_invSwap;
```

Apply automatically matched kits to all living players from a server script:

```sqf
{
    if (alive _x && {_x isKindOf "CAManBase"}) then {
        [_x] call VMF_fnc_invSwap;
    };
} forEach allPlayers;
```

Request a specific kit from an assigned Zeus client:

```sqf
[playerUnit, "medic"] remoteExecCall ["VMF_fnc_invSwap", 2];
```

**Note:** A UID request only searches players who are currently connected and alive. It does not queue equipment for a future login or respawn. If the requested kit cannot be resolved, the player's current equipment is retained.

## Returns

Boolean - `true` when the server dispatches the inventory to the player's machine; `false` when the request is rejected or no valid kit is found. A `true` result is not confirmation that the receiving machine has finished applying it.

# Applying Loadouts Through Zeus

With ZEN loaded, use **Swap Player Loadout** under the **Void Mission Framework** category. Place the module on a living player to open the loadout dropdown.

The dropdown initially selects the player's mapped role. Zeus can choose another configured kit before confirming. Cancelling applies no changes.

Selecting a different kit does not change the player's role mapping. For example, giving an AT Rifleman the Medic kit leaves AT Rifleman as their automatic selection when the dialog is opened again.

ZEN is required for the module and dropdown. Scripted swaps and respawn support also work without ZEN.

# Respawn Behaviour

After a swap, the applied inventory is saved in `VMF_invSwapLoadout` and `VMF_LoadoutStart`. This updates the inventory used by the normal VMF respawn handler.

The invSwap respawn handler carries the saved kit and any `VMF_invSwapRole` override onto the new unit. It reapplies the inventory saved when the swap was performed, rather than the inventory the player carried immediately before death.

# Supporting Functions

These functions support capture, role matching, the Zeus dialog and local application. Most mission scripts should apply kits through [VMF_fnc_invSwap](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/invSwap/fnc_invSwap.sqf).

## [fnc_invSwapRole.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/invSwap/fnc_invSwapRole.sqf)

Resolves a player's role key without changing their equipment. Can be called on any machine.

```sqf
private _role = [playerUnit] call VMF_fnc_invSwapRole;
```

Resolution order is the unit's `VMF_invSwapRole` override, a matching description in `VMF_invSwapRoles`, then `VMF_invSwapDefaultRole`.

## [fnc_invSwapLoadout.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/invSwap/fnc_invSwapLoadout.sqf)

Returns `[loadout, roleKey]` without applying the inventory. Call on the server when using the captured cache or named templates.

```sqf
private _resolved = [playerUnit, "medic"] call VMF_fnc_invSwapLoadout;
_resolved params ["_loadout", "_role"];
```

It checks the captured inventory first, then the configured array or live named template. On failure, the loadout is `[]` and an error is reported.

## [fnc_invSwapLocal.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/invSwap/fnc_invSwapLocal.sqf)

Applies a complete inventory on the machine that owns the unit and updates the saved respawn inventory. Remote calls must originate from the server.

```sqf
// Server script; _loadout is a complete getUnitLoadout array.
[playerUnit, _loadout, "medic"] remoteExecCall ["VMF_fnc_invSwapLocal", playerUnit];
```

This function receives an inventory array, rather than looking up a kit from its role key. Use [VMF_fnc_invSwap](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/invSwap/fnc_invSwap.sqf) for normal configured-kit requests.

## [fnc_invSwapInit.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/invSwap/fnc_invSwapInit.sqf)

Initializes each player client's respawn support and registers the Zeus module when ZEN is available. The server dispatches it automatically through [VMF_fnc_invSwapCapture](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/invSwap/fnc_invSwapCapture.sqf), including for clients joining later. Duplicate initialization is guarded against.

## [fnc_invSwapDialog.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/invSwap/fnc_invSwapDialog.sqf)

Opens the loadout selection dialog on a Zeus client with ZEN. Normally called by the Zeus module.

```sqf
[playerUnit] call VMF_fnc_invSwapDialog;
```

# Disabling invSwap

Remove the following line from [initServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initServer.sqf) before starting the mission:

```sqf
[missionNamespace getVariable ["invSwapLogic", objNull]] call VMF_fnc_invSwapCapture;
```

This disables startup capture and automatic client initialization, including registration of the Swap Player Loadout Zeus module.

Remove any mission-specific scripts that explicitly request swaps, and delete unused template units and the logic from Eden. Removing the startup call leaves those units in the mission because they are no longer captured and deleted.
