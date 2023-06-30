**All configs explained**
-----

-----

**Config.StartMSGT = (true/false)** - toggles on or off the message that is sent in the players console (f8) when the script is started. (default = true)

**Config.StartMSG = ("Message")** - what message will be displayed in the players (f8) console when the script is started.

-----

**Config.FixtyreConsoleLog = (true/false)** - if players using the fix tyre command will log in the server console. (default = true)

**Config.ABPtyreConsoleLog = (true/false)** - if players using the add bulletproof tyres command will log in the server console. (default = true)

**Config.RBPtyreConsoleLog = (true/false)** - if players using the remove bulletproof tyres command will log in the server console. (default = true)

**Config.NormaltyreSwapConsoleLog = (true/false)** - if players swaping tyres with the normal tyres kit item will log in server console. (default = true)

**Config.BulletprooftyreSwapConsoleLog = (true/false)** - if players swaping tyres with the bulletproof tyres kit item will log in server console. (default = true)

**Config.BPTyreSwapConsoleMSG = ("Message")** - the message that will appear in the server console if Config.BulletprooftyreSwapConsoleLog is enabled. (default = "BulletProof Tyre Swap")

**Config.NormalTyreSwapConsoleMSG = ("Message")** - the message that will appear in the server console if Config.NormaltyreSwapConsoleLog is enabled. (default = "Normal Tyre Swap")

-----

**Config.TFtoggle = (true/false)** - toggle on or off the /wheelfix command (Config.Tyrefixcommand). (default = true)

**Config.ABPtoggle =  (true/false)** - toggle on or off the /addbulletprooftyres command (Config.ABPtyrescommand). (default = true)

**Config.RBPtoggle = (true/false)** - toggle on or off the /removebulletprooftyres command (Config.RBPtyrescommand). (default = true)

-----

**Config.Tyrefixcommand = ("Command")** - what the command will be for the wheelfix for example "command123" then wheelfix will be /command123. (default = "wheelfix")

**Config.ABPtyrescommand = ("Command")** - what the command will be for the addbulletprooftyres for example "command123" then it will be /command123. (default = "addbulletprooftyres")

**Config.RBPtyrescommand = ("Command")** - what the command will be for the removebulletprooftyres for example "command123" then it will be /command123. (default = "removebulletprooftyres")

-----

**Config.ABPFW = (true/false)** - toggles on or off the addbulletprooftyres (Config.ABPtyrescommand) command also fixing the tyres. (default = true)

**Config.RBPFW = (true/false)** - toggles on or off the removebulletprooftyres (Config.RBPtyrescommand) command also fixing the tyres. (default = false)

-----

**Config.FixTyreCommandDescription = ("description")** - The command description for the fixwheel command. (default = "Fixes Your Car's Tires (Admin only)")

**Config.AddBulletproofTyresCommandDescription = ("description")** - The command description for the addbulletprooftyres command. (default = "Adds Bulletproofing To Your Car's Tires (Admin only)")

**Config.RemoveBulletproofTyresCommandDescription = ("description")** - The command description for the removebulletprooftyres command. (default = "Removes Bulletproofing From Your Car's Tires (Admin only)")

**Config.FixTyreCommandRequirement = ("admin"/"god")** - What permission level is needed to use the Fixwheels command. (default = "admin")

**Config.AddBulletproofTyreCommandRequirement = ("admin"/"god")** - What permission level is needed to use the addbulletprooftyres command. (default = "admin")

**Config.RemoveBulletproofTyreCommandRequirement = ("admin"/"god")** - What permission level is needed to use the removebulletprooftyres command. (default = "admin")

-----

**Config.TyreSwap = ("item")** - what item will be used for the normal tyre swap. (item must be in qb-core\shared\items.lua) (default = "ntyre")

**Config.BpTyreSwap = ("item")** - what item will be used for the bulletproof tyre swap. (item must be in qb-core\shared\items.lua) (default = "bptyre")

-----

**Config.TSUDT = (true/false)** - toggles on or off the progressbar for the normal tyre swap. (false = instant application of tyres). (default = true)

**Config.BPTSUDT = (true/false)** - toggles on or off the progressbar for the bullletproof tyre swap. (false = instant application of tyres). (default = true)

-----

**Config.TSUD = (INT in MS)** - How much time in miliseconds will it take for the progressbar to finish and to install the tyres. (default = 10000).

**Config.BPTSUD = (INT in MS)** - How much time in miliseconds will it take for the progressbar to finish and to install the bulletproof tyres. (default = 10000).

-----

**Config.FWCTT = (true/false)** - Toggles on or off the fix tyres command notification. (default = true)

**Config.ABPTCT = (true/false)** - Toggles on or off the add bulletproof tyres command notification. (default = true)

**Config.RBPTCT = (true/false)** - Toggles on or off the remove bulletproof tyres command notification. (default = true)

**Config.NRTIUST = (true/false)** - Toggles on or off the normal replace tyres item use Start notification. (default = true)

**Config.NRTIUDT = (true/false)** - Toggles on or off the normal replace tyres item use Done notification. (default = true)

**Config.BPRTIUST = (true/false)** - Toggles on or off the bulletproof replace tyres item use Start notification. (default = true)

**Config.BPRTIUDT = (true/false)** - Toggles on or off the bulletproof replace tyres item use Done notification. (default = true)

-----

**Config.FWCT = ("message")** - Fix tyres command notification text. (default = "Tyres Fixed!")

**Config.ABPTC = ("message")** - Add bulletproof tyres command notification. (default = "Added Bulletproof Tyres!")

**Config.RBPTC = ("message")** - Remove bulletproof tyres command notification (default = "Removed Bulletproof Tyres!")

**Config.NRTIUS = ("message")** - Normal replace tyres item use Start notification (default = "Replacing Tyres!")

**Config.NRTIUD = ("message")** - Normal replace tyres item use Done notification. (default = "Tyres Have Been Replaced!")

**Config.BPRTIUS = ("message")** - Bulletproof replace tyres item use Start notification. (default = "Replacing Tyres!")

**Config.BPRTIUD = ("message")** - Bulletproof replace tyres item use Done notification. (default = "Tyres Have Been Replaced!")

-----

**Config.NRTIBP = (true/false)** -- If the standard tyre swap will REMOVE bulletproofing (true = remove bulletproof) (defualt = true).

**Config.BPRTIBP = (true/false)** -- If the bulletproof tyre swap will ADD bulletproofing (true = add bulletproof) (defualt = true).

-----

**Config.Nfixtyremustbestopped = (true/false)** - if using the normal tyres swap item will require the car to be stopped. (default = true)

**Config.BPfixtyremustbestopped = (true/false)** - if using the bulletproof tyres swap item will require the car to be stopped. (default = true)

-----

**Config.NSwapOnlyWhenNeeded = (true/false)** -- when true you can only swap tyres with the normal tyre swap when the tyres are burst or are bulletproof. when false you can use it allways. (default = true)

**Config.BPSwapOnlyWhenNeeded = (true/false)** -- when true you can only swap tyres with the bulletproof tyre swap when the tyres are burst or are not bulletproof. when false you can use it allways. (default = true)

-----