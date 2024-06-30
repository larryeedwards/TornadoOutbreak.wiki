Tornadomgr is a common gameplay module responsible for handling various gameplay aspects in Tornado Outbreak.
## Cheat Sheet
| Name  | Function |
| ------------- | ------------- |
| tornadomgr.showtornadorank   | Displays the Category Level on the top left of the screen. Turned off in Vortex Races and Totem Battles.  |
| tornadomgr.firstactivetornado   | Functions that relate to Zephyr. i.e, spritecount in the training campground or a simple check for a tutorial's completion.  |
| tornadomgr.secondactivetornado   | Functions related to Wind Warrior.  |
| tornadomgr.setfujitamax()  | Sets the maximum size Zephyr can grow his tornado. In Totem Battles, this is set to 2.0  |
| tornadomgr.getcombinedfujita   | Should players share the same tornado size or separate?  |
| tornadomgr.toggletpotdriver  | Should the game run in driver/gunner mode?  |
| tornadomgr.enableskill()  | Enables the use of various abilities such as the Grab Move, Stone Stomp, and the Dash Move  |
| tornadomgr.showwindsoldiermeter()  | Shows the Wind Warrior health meter that is used in Totem Battles.  |
| tornadomgr.displayfirespritegoalinfo  | Displays the minimum number of Fire Flyers required in the area when the grab button is pressed.  |
| tornadomgr.displayfirespritetotalinfo  | Displays the total amount of Fire Flyers that are currently in the area determined by the growmission file.  |
| tornadomgr.enableaccoutrement(1)  | What should Zephyr wear in-game and during flythrough cinematics? 1 being the scarf, shoulder pads, and cape and 0 being nothing.  |
| tornadomgr.firstactivetornado:warp()  | Warps the tornado to an spawnpoint determined by the OID. Probably works for secondactivetornado too.  |
| tornadomgr.stormchambertimer:starttimerforboss()  | Supposed to be utilized during boss battles. Alternative method of implementing a timer in the level. Requires the usage of markcheckpoint and restorecheckpoint to function properly when the timer expires!  |
| tornadomgr.stormchambertimer.shouldhideduringgamestop   | Should the L.O.A.D. STARR's timer stop when the game is paused or if the criteria has been met?  |
| tornadomgr.stormchambertimer.isforcingdisplay   | Enables the L.O.A.D. STARR timer to appear on screen regardless if the always display timer option has been turned off.  |
| tornadomgr.isactionmatched()  | Checks to see if a specific button has been pressed to complete a function.  |
| tornadomgr.firstactivetornado.ignoreallinput   | Should the game ignore any inputs pressed on the controller? Typically utilized in the co-op tutorial portions for Carnival Chaos and Camelot Falls.   |