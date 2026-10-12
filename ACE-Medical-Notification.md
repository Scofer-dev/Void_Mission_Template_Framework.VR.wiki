# Introduction
This system shows a notification to players if they are receiving ACE Medical Treatment.

At the time of writing a recent ACE update added something similar, however players received the notification even when the medical menu has been opened. Our system only shows a notification if an actual treatment action has started.

# Configuration
The ACE Medical Notification is activated in [initPlayerLocal.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initPlayerLocal.sqf). It's JIP compatible.

# Usage during mission
When a player receives treatment from another player they will get a notification telling them who is treating them.

# Removing Ace Medical Notification
If you don't want our custom ACE Medical Notification system in your mission it can be removed by deleting the following line from [initPlayerLocal.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initPlayerLocal.sqf):

<img width="273" height="27" alt="image" src="https://github.com/user-attachments/assets/4938c546-0010-49c2-91a9-0bc5decff836" />

