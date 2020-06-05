# **1.0.0.0**
First created.

# **1.0.0.1**
* **Fix:** Fixed the /cuff option from cuffing yourself
* **Fix:** Fixed my spelling mistakes what created a bug in the Keybinding (Default U)
* **Changed:** Changed the /cuff command to now accept both line of sight and player ID
* **Updated:** Updated the config file to reflect the new changes to the /cuff command so the chat now shows the /cuff and the help for the player ID, also updated the comments in the config to reflect this change.
* **Tweaked:** Tweaked the README to have a little more info on how to install like most scripts do.
* **Added Functions:** I added a new function to help with a fix and this function is useful for all users and your own scripts so we have added 	CuffsUP.TracePlayer() and CuffsUP.GetPedInFront() these functions have been added to the exports list to use in your own scripts I believe its **exports["CuffsUP"]:CuffsUP.TracePlayer()** & **exports["CuffsUP"]:CuffsUP.GetPedInFront()** but I haven't tested this yet it could be **exports["CuffsUP"]:TracePlayer()** - future testing will be done.

1. **CuffsUP.TracePlayer()** returns the player in front of you already with GetPlayerServerId or the NPC's ID Returns false if fails or the ID plus if it's a AI or not.

![image|576x191](https://i.imgur.com/BZWGret.png)

2.**CuffsUP.GetPedInFront()** This one just returns the ped without any conversion - This was created by [Xander1998](https://github.com/xander1998/cuff-handsup), just changed in to a tabled function to fit CuffsUP better. 