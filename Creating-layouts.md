Before creating presets for fights, it is highly reccomended to acquire the [A Realm Recorded](https://github.com/UnknownX7/ARealmRecorded) plugin by [UnknownX7](https://github.com/UnknownX7) as it allows the replay of any duty while in an inn room. This can help to nail down specific triggers and timing of layouts.

To create a preset, click the + button at the top left of the **Layouts** tab, type in a name, and click Add. The new layout will then show up in the list on the left of the window.

![image](https://github.com/sader4/Splatoon/assets/35018982/20466a38-00d1-4b61-8236-6bb830e0e90b)

A list of options will then be presented in the right pane when you click on the layout.

<u>**Group:**</u> Groups are the yellow categories shown on the left side that group presets together, usually based on the specific fight. Either select a group or type in a new group name and press Add.

<u>**Enabled and Phase Selection:**</u> Enable can be checcked or unchecked to enable or disable the entire layout. Phase selection only works for _certain_ fights which have multiple phases but it's generally safe to just leave it on Any Phase.

<u>**Display Conditions:**</u> This determines when and how the layout will be shown. Most of these are self explainatory except triggers which will be touched upon down below.

<u>**Zone Whitelist or Blacklist:**</u> This determines in which zones of the game the layout will operate in. It defaults to whitelisiting the current zone the layout is created in. When in whitelist mode, it will only appear in the selected zones, and when in blacklist mode, it will appear in every zone except the zones selected.

<u>**Job Lock:**</u> Can be used to make the selected layout only work when on a specific job.

<u>**Distance Limit:**</u> Enable this to make the layout only show when your character is within a certain distance from either a) Distance to current target or b) Distance to element (the stuff that is drawen on the screen).

<u>**Freeze:**</u> This option can cause elements on the screen to freeze in place regardless of other interactions such as the triggering actor moving. Freeze for x amount of seconds. Refreeze interval is the amount of time before it can be refrozen. Display delay is the amount of time before the frozen element is shown.

<u>**Enable triggers:**</u> The bread and butter of causing elements to appear at specific times in the fight. Checking this will allow you to Add new trigger. Can be set to Show at time in combat, Hide at time in combat, Show at log message, or Hide at log message. Can also set other options such as duration shown and delay until shown.



Triggers will trigger based upon the Splatoon log function which can be found in the **Tools>Log** tab.

![image](https://github.com/sader4/Splatoon/assets/35018982/367246ad-1ad9-4bd1-a7bb-a0935fd86ebb)

Some common types of triggers include casting triggers such as (12377>33540). 12377 is the Name ID of the actor and 33540 is the ID of the ability being cast. Another type is a VFX trigger in which a marker showing over a player's head can be used to cause an element to appear. Boss voice lines that appear on the screen are another common usage to indicate things such as a specific mechanic about to happen, or a phase change.


