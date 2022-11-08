# Do not update yet

**In case of an update, make sure Steam won't download and override any files just yet.**

With that out of the way, the rest of the guide assumes:
* ERDB is set up and ready to receive commands, cwd is the directory cloned to.
* ERDB is run in a Git Bash shell on Windows.
* Current game version is 1.06.0 and update 1.07.0 just released but is not yet installed.
* [UXM Selective Unpacker](https://www.nexusmods.com/eldenring/mods/1651) is downloaded.

# Generating param changelog

### Before updating

1. Check whether directory `./gamedata/_Extracted/1.06.0/` exists, then:
   * if `./gamedata/_Extracted/manifest.json` received no changes after that directory was created -- skip to downloading the update;
   * if you are unsure or it did receive updates -- delete the directory and continue.
1. Unpack the game item info using UXM:
   1. open UXM and make sure `Executable Path` points to the current ELDEN RING exe,
   1. click `View Files`, navigate to `EldenRing > msg > engus` and check `item.msgbnd.txt`,
   1. OK out of the menu and make sure `Use Selected Files` is checked,
   1. click `Unpack` and wait for it to finish, patching is not required.
1. Source the current version of the game, specifying that version explicitly:
   ```bash
   $ python erdb.py source --game-dir '/c/path/to/ELDEN RING/Game' --version 1.06.0
   ```
   The `--version` argument will be new directory name in `./gamedata/_Extracted/`. You could specify any version you want (ex. `1.99.0` for a modded "version"), just make sure the ordering of the versions is as desired.

### After updating

1. Repeat steps 2 & 3 from _Before updating_ section. For extra safety, delete the `msg` folder that UXM unpacked for 1.06.0.
1. Generate the changelog, specifying the newest version:
   ```
   $ python erdb.py changelog 1.07.0 --out CHANGELOG.md --formatter markdown
   ```
   Using internal version comparisons, 1.06.0 will be selected automatically as the version to compare the specified one to. If you wish you set that yourself, you can provide the `--from-version` argument. For all formatter options, see `python erdb.py changelog --help`

# Downpatching ELDEN RING for ERDB

You can download files off Steam for any ELDEN RING version to be used in ERDB. As of Aug 2022 (AFAIK) without any third party tools. **This won't cover running the downpatched game.**

This is largely based on [SpeedSouls' Downpatching](https://wiki.speedsouls.com/eldenring:Downpatching) guide.

### Overview

Steam [_depots_](https://steamdb.info/faq/#depot) are sets of files assigned to a Steam game, ELDEN RING has a couple of them but we are interested in two:
* `ELDEN RING Content` (ID: 1245621) [[history]](https://steamdb.info/depot/1245621/history/)\
   Large (45GB+) depot containing all the game assets and data
* `ELDEN RING ROW` (ID: 1245624) [[history]](https://steamdb.info/depot/1245624/history/)\
   Only the executable and some AntiCheat stuff

### Download

1. View the linked SteamDB history of each depot and much the release date to the game version.
1. Notice the manifest ID (long number, ex. 5066567240613001448 for 1.07 content released 13 Oct 2022).
1. Hit `Win` + `R` on your keyboard, type `steam://open/console` and hit Enter.
1. Download both depots of desired version **one by one** by typing `download_depot 1245620 {depot ID} {manifest ID}`.\
   ex. `download_depot 1245620 1245621 5066567240613001448`; 1245620 is ELDEN RING's Steam app ID.
1. No Steam download will happen, hit `Ctrl` + `Shift` + `Esc` to open Task Manager and monitor Steam's network usage to check whether it's finished.

### Install

1. Depots will be downloaded to `steam/installation/steamapps/content/app_1245620` directory, both as individual folders.
1. Each depot folder will contain the `Game` folder, merge the `Game` folders together.
1. The `Game` folder is now ready to be unpacked by UXM and parsed by ERDB.

# Depots and versions table

This is a table of all depot IDs for all versions of ELDEN RING

| app version | regulation version | release date     | ELDEN RING CONTENT | ELDEN RING ROW |
| :---------: | :----------------: | ---------------: | :----------------: | :------------: |
| 1.02.1      | 1.02.1             | 26 February 2022 | [1407168856170856990](https://steamdb.info/depot/1245621/history/?changeid=M:1407168856170856990)  | [7247269162244593852](https://steamdb.info/depot/1245624/history/?changeid=M:7247269162244593852) |
| 1.02.2      | 1.02.1             | 2 March 2022     | [6547132897495116539](https://steamdb.info/depot/1245621/history/?changeid=M:6547132897495116539)  | [356983854802015533](https://steamdb.info/depot/1245624/history/?changeid=M:356983854802015533) |
| 1.02.3      | 1.02.1             | 4 March 2022     | [8390693081119963338](https://steamdb.info/depot/1245621/history/?changeid=M:8390693081119963338)  | [2484355486124511110](https://steamdb.info/depot/1245624/history/?changeid=M:2484355486124511110) |
| 1.03.0      | 1.03.1             | 17 March 2022    | [4121984677645683704](https://steamdb.info/depot/1245621/history/?changeid=M:4121984677645683704)  | [1984118169889838981](https://steamdb.info/depot/1245624/history/?changeid=M:1984118169889838981) |
| 1.03.1      | 1.03.1             | 18 March 2022    | [4184470574449278742](https://steamdb.info/depot/1245621/history/?changeid=M:4184470574449278742)  | [1818823056518338435](https://steamdb.info/depot/1245624/history/?changeid=M:1818823056518338435) |
| 1.03.2      | 1.03.2             | 23 March 2022    | [651592403601971015](https://steamdb.info/depot/1245621/history/?changeid=M:651592403601971015)   | [4044806403270059785](https://steamdb.info/depot/1245624/history/?changeid=M:4044806403270059785) |
| 1.03.2      | 1.03.3             | 4 April 2022     | [1350518633714853355](https://steamdb.info/depot/1245621/history/?changeid=M:1350518633714853355)  | [720109551070512102](https://steamdb.info/depot/1245624/history/?changeid=M:720109551070512102) |
| 1.04.0      | 1.04.1             | 19 April 2022    | [8069659878263483524](https://steamdb.info/depot/1245621/history/?changeid=M:8069659878263483524)  | [3842441351441332671](https://steamdb.info/depot/1245624/history/?changeid=M:3842441351441332671) |
| 1.04.1      | 1.04.2             | 27 April 2022    | [5549404803804930418](https://steamdb.info/depot/1245621/history/?changeid=M:5549404803804930418)  | [5791124707785218756](https://steamdb.info/depot/1245624/history/?changeid=M:5791124707785218756) |
| 1.05.0      | 1.05.0             | 13 June 2022     | [669913989806054276](https://steamdb.info/depot/1245621/history/?changeid=M:669913989806054276)   | [4098090331125924085](https://steamdb.info/depot/1245624/history/?changeid=M:4098090331125924085) |
| 1.06.0      | 1.06.0             | 9 August 2022    | [7390308227620828825](https://steamdb.info/depot/1245621/history/?changeid=M:7390308227620828825)  | [3543133264392777007](https://steamdb.info/depot/1245624/history/?changeid=M:3543133264392777007) |
| 1.07.0      | 1.07.0             | 13 October 2022  | [5066567240613001448](https://steamdb.info/depot/1245621/history/?changeid=M:5066567240613001448)  | [7989360415560356133](https://steamdb.info/depot/1245624/history/?changeid=M:7989360415560356133) |
| 1.07.0      | 1.07.1             | 25 October 2022  | [1553405179048183344](https://steamdb.info/depot/1245621/history/?changeid=M:1553405179048183344)  | [312006607626313969](https://steamdb.info/depot/1245624/history/?changeid=M:312006607626313969) |

