# [VMF_fnc_medicalNotification](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/medical/fnc_medicalNotification.sqf)
Shows a notification to players if they are receiving ACE Medical Treatment.

At the time of writing a recent ACE update added something similar, however players received the notification even when the medical menu has been opened. Our system only shows a notification if an actual treatment action has started.

# Execution & Locality
This function can be called using _**call**_, _**spawn**_, or _**remoteExec**_.

This function adds an "ace_treatmentStarted" CBA EH to players, which then remoteExecs a notification to the player being treated, so it's best executed on everyone.

In the mission template ACE Medical Notifications is activated in [initPlayerLocal.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initPlayerLocal.sqf). It's JIP compatible.

# Syntax 

`call VMF_fnc_medicalNotification`

## Parameters
* N/A

# Removing Ace Medical Notification
If you don't want the custom ACE Medical Notification system in your mission it can be removed by deleting the following line from [initPlayerLocal.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initPlayerLocal.sqf):

<img width="273" height="27" alt="image" src="https://github.com/user-attachments/assets/4938c546-0010-49c2-91a9-0bc5decff836" />

