Xbox Cover Maker
================
Makes square 512x512 Xbox 360 style covers: green "XBOX 360" banner on the left
+ your art on the right (same layout as Omni360's library tiles).

Make the .exe (one time):
  1. Install Python from python.org (tick "Add python.exe to PATH").
  2. Double-click build_exe.bat
  3. Your program appears in dist\XboxCoverMaker.exe (copy it anywhere).

Or without building: double-click covermaker.py (or run: py covermaker.py).
Needs: py -m pip install pillow

Command line: py covermaker.py a.jpg b.png -o out --banner disc --mode front
Banners: disc, arcade, indie, xbox, homebrew
Modes: front, boxart, insert, auto

Banner art and tile geometry come from Omni360 (AGPL-3.0).

Using your covers in Omni360
----------------------------
1. Name each image after the game's Title ID (8 hex digits, e.g. 4D5307E6.jpg) -
   it's the folder name in your games folder, or type it into the tool's box.
2. Click "Export for Omni360 (.bin)..." (or: py covermaker.py 4D5307E6.jpg --bin -o Covers).
   This writes 4D5307E6.bin - just the front of the cover; Omni360 adds the banner itself.
3. Copy the .bin files into the Covers folder beside Omni360.xex on the console
   (e.g. Hdd1:\Apps\Omni360\Covers\), replacing any existing file of that name.
4. Restart Omni360. It reads Covers first and only downloads when nothing is cached.
   Deleting a .bin makes Omni360 download the original again.

Apps / homebrew with no Title ID
--------------------------------
Omni360 finds homebrew covers by the app's NAME, not a Title ID. Tick
"App has no Title ID" and type the name (or name the image file after it, e.g.
Aurora.png). The name must match what Omni360 shows: the name stored in the xex,
or if there is none, the name of the folder the xex is in. Case doesn't matter.
CLI: py covermaker.py Aurora.png --bin --homebrew -o Covers

Not sure which name Omni360 uses? (new)
---------------------------------------
Omni360 uses the name stored in the xex; if there is none, the name of the folder
the xex is in (it ignores any rename you did on screen). Type BOTH, separated by ;
e.g.  Super Mario 64;sm64  - the tool shows each resulting file name as you type
and writes one .bin per name; copy them all into Covers\ - an unused one is harmless.
CLI: py covermaker.py cover.png --bin --homebrew --name "Super Mario 64;sm64" -o Covers
