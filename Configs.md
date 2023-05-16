**All configs explained** (work in progress)
-----

-----

**Config.StartMSGT = (true/false)** - toggles on or off the message that is sent in the players console (f8) when the script is started.

**Config.StartMSG = ("Message")** - what message will be displayed in the players (f8) console when the script is started.

-----

**Config.TFtoggle = (true/false)** - toggle on or off the /wheelfix command (Config.Tyrefixcommand).

**Config.ABPtoggle =  (true/false)** - toggle on or off the /addbulletprooftyres command (Config.ABPtyrescommand).

**Config.RBPtoggle = (true/false)** - toggle on or off the /removebulletprooftyres command (Config.RBPtyrescommand).

-----

**Config.Tyrefixcommand = ("Command")** - what the command will be for the wheelfix for example "command123" then wheelfix will be /command123. (default = "wheelfix")

**Config.ABPtyrescommand = ("Command")** - what the command will be for the addbulletprooftyres for example "command123" then it will be /command123. (default = "addbulletprooftyres")

**Config.RBPtyrescommand = ("Command")** - what the command will be for the removebulletprooftyres for example "command123" then it will be /command123. (default = "removebulletprooftyres")

-----

**Config.ABPFW = (true/false)** - toggles on or off the addbulletprooftyres (Config.ABPtyrescommand) command also fixing the tyres. (default = true)

**Config.RBPFW = (true/false)** - toggles on or off the removebulletprooftyres (Config.RBPtyrescommand) command also fixing the tyres. (default = false)

-----

**Config.TyreSwap = ("item")** - what item will be used for the normal tyre swap. (item must be in qb-core\shared\items.lua) (default = "ntyre")

**Config.BpTyreSwap = ("item")** - what item will be used for the bulletproof tyre swap. (item must be in qb-core\shared\items.lua) (default = "bptyre")

-----

**Config.TSUDT = (true/false)** - toggles on or off the progressbar for the normal tyre swap. (false = instant application of tyres). (default = true)

**Config.BPTSUDT = (true/false)** - toggles on or off the progressbar for the bullletproof tyre swap. (false = instant application of tyres). (default = true)

-----

**Config.TSUD** = (INT in MS) - How much time in miliseconds will it take for the progressbar to finish and to install the tyres. (default = 10000).

**Config.BPTSUD** = (INT in MS) - How much time in miliseconds will it take for the progressbar to finish and to install the bulletproof tyres. (default = 10000).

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