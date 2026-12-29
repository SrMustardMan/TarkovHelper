TARKOV HELPER
Maps, tasks, extracts and hideout planning for Escape from Tarkov


WHAT IT IS
----------
A separate desktop window for planning your raids. It does not read the game's
files, logs or screenshots, has no hotkeys and does not stay on top of the game.
It does not show your position.

This is an unofficial fan tool. It is not made or approved by Battlestate Games,
and only they can say what they allow. Use it at your own risk.


GETTING STARTED
---------------
If you have TarkovHelper.exe:
  Double-click it. Python is not needed.
  Windows may warn that the publisher is unknown, and some antivirus programs
  flag apps built this way. Only run a copy from someone you trust.

If you have the source files:
  1. Install Python 3.10 or newer from python.org and tick "Add to PATH".
  2. Keep all the files in one folder.
  3. Double-click run.bat.

You need an internet connection, especially the first time. The first launch is
slower while data downloads, and the window may pause while a new map loads.


MAPS
----
  Pick a map and floor      Drop-downs at the top
  Zoom                      Scroll wheel
  Move around               Click and drag the map
  Go back to the full map   Reset view

Switches:
  PMC extracts, Scav extracts, Transits, Places
  Tasks        Orange dots for objectives of your checked tasks
  Kill areas   Red areas for eliminate objectives. Tasks that count kills
               anywhere on the map are listed in the top-left corner.

All possible extracts are shown, not only the ones open to you in a raid.


TASKS
-----
  - Choose PvE or PvP. Each keeps its own list.
  - The first time you open PvE, every task is checked. To tidy the map, click
    "Uncheck all shown" with no filters, then check the tasks you are doing.
  - Filter by trader or map, or search by name, objective, key or item.
    "Any map tasks" shows the ones not tied to a map.
  - Click a task to see the keys and items it needs, its objectives and a wiki
    link.
  - "New custom task" adds your own notes to the list.

Tasks are not ticked off automatically when you finish them in game.


HIDEOUT
-------
  Upgrades by station       Items, quantities, build time and requirements
  All items still needed    One shopping list for everything not yet built
  Found in raid             "Yes" means the item must be found in raid

Tick each level you have already built, including any that came with your game
edition. The tab follows the PvE/PvP choice on the Tasks page.


SETTINGS
--------
Theme, accent colour, themed background, task marker colour, realistic or drawn
maps, and task names on or off.


YOUR SAVED DATA
---------------
Saved in the .tarkov_overlay folder inside your Windows user folder. Paste
%USERPROFILE%\.tarkov_overlay into File Explorer's address bar to open it.

  my_tasks.json   Your checked and custom tasks
  hideout.json    Your built hideout levels
  log.txt         Error messages from the .exe

Back up the first two if you want to keep your progress.


IF SOMETHING GOES WRONG
-----------------------
Window closes immediately
  Use run.bat so the error stays on screen. Only overlay.py starts the app; the
  other .py files do nothing on their own.

A map is blank or will not download
  Check your connection, then pick the map again.

Tasks or hideout are empty
  Check your connection and click Reload.

Maps look out of date
  Task, extract and hideout data refresh about once a day, but map pictures are
  kept. Close the app, back up my_tasks.json and hideout.json, delete the
  .tarkov_overlay folder, start the app, then close it and copy the two files
  back.


CREDITS
-------
Map and game data: tarkov.dev and the-hideout community project.
Map artwork is licensed CC BY-NC-SA 4.0: credit the authors, and do not sell it
or this app.

Escape from Tarkov is a trademark of Battlestate Games.
