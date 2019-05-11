* RealTime track of the number of workers assigned to Minerals and same for Gas.
* RealTime track of the number of killed enemies.
* Customizable notification sound and period when worker production stopped (1s), idle worker exist (5s) or you've missed multitasking (10s).
* RealTime track of the number & type of idle production buildings, and warning when one idle for 10s (for Zerg, only the number of Larvae displayed).
* RealTime track of the number & type of idle fighting units (only non-worker units that canAttackMove: HT, Siege-Mode Tank, Lurker cannot, Medics can !, also note that Hold position units aren't idle), and warning when one idle for 20s.
* RealTime intel about all current enemies.
* RealTime track of the number until supplies blocked and the number of supply units needed to max army.
* autoTrainWorkers which train 1 worker @time from each base until 50 workers exist (for Zerg only 1 Hatchery is used for producing).
* autoMine makes workers gather Minerals/Gas automatically like in SC2, so there is no idle worker.
* autoBuildSuppliesBeforeBlocked when its 6 from being blocked (for Zerg only 1 Hatchery is used for producing), to disable it you can set this value to something like -200.
* Detecting the game speed, by just looking at the FPS value: 24=Fastest, 21=Faster, 18=Fast, 15=Normal, etc..
* Prevent the player from queuing 3 units from the same production building.
* AnyRace_CoachAI.json:
* Allows the player to modify/disable/enable many values, also this config file can display a text block that appear constantly during the game (most of us might forget what was planned before the game, so a written BO and tips on the game screen might be a good practice for memory).
* Message shortcuts the player can input and UDAI can understand:
* c1="show me the money", c2="black sheep wall", c3="operation cwal", c4="power overwhelming", c5="staying alive", c6="there is no cow level".
* UDAI=only in multiplayer (ICCUP/LAN) to acknowledge superiority from the non-CoachAI player, and that the CoachAI-player is not cheating by having intel about him.
* RealTime track and record of the Macro actions build/train/upgrade and its time (the MacroLog).
* Hotkeys tracker/counter to encourage more actions (more APM).
* New hotkeys:
* F5=Toggle between the display of the MacroLog & the Hotkeys tracker/counter. Up,Down=Scroll through the MacroLog when more than one page exists.
* While on the Hotkeys tracker screen, you can press Control to display more of the enemies killed, Shift to briefly look at the multitask measures.
* F6=Displays units/buildings info, toggle the display mode of in progress units/buildings.
* F7=Switches between the preset game plans.
* F8=Switches between the current enemies infos, and also drawing the selected enemy army in the dark/fog, also pressing Shift toggles the display mode.
* F9=Finds the idle workers (similar to SC2).
* F11=Displays some walling tips.
* Game info is drawn even when the game is paused.
* Multitasking++:
* + Show Spoiler +
* WorkersCut log (only 2+ seconds cut is calculated): to see when exactly in the game you've stopped making workers and for how long (I personally record my screen to see what I was doing, because replay is not always an option).
* Prevent making more workers after the default 9 min (to punish the player who doesn't make the ideal amount of workers early on), ofc you can change this default 9 min in the config file (workersProductionStoppedDuring).
* Custom countdownTimer: just like seen in some missions, but you can use it in any map to practice/polish specific task/timing, when the timer ends the game will too, you can set the countdownTimer to whatever value you like (in seconds), it works whether its a game start or a saved game, use the "dontDrift" value in the config file to change it.