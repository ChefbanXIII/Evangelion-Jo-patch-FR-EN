Evangelion: Jo (PS2, SLPS-25932) – English translation patch
============================================================
Patch by ChefBanXIII.

This patch translates the game's text into English:
- story scenes, daily-life conversations and forms of address;
- menus, profiles, loading screens, missions and tutorials;
- episode titles, title cards and credits;
- memory card messages;
- subtitles added to the in-game 3D cutscenes (Eva launches, battles...),
  which had none in the Japanese version;
- subtitles added to the in-battle radio calls ("Unit-01 here",
  "Power building destroyed!"...), which had no on-screen text originally.

Voices stay in Japanese, with English subtitles.


1. What you need
----------------
The original, unmodified Japanese ISO of the game:
  Usual name : Evangelion - Jo (Japan).iso
  Size       : 1,254,031,360 bytes
  MD5        : d2295393df3d9b1003ff2d69c323a1dc
  SHA-1      : 43cbf43c88ea72d19a62f3c3bc1578f90e2a85b0

The patch will not work on any other version (an already patched ISO,
a compressed .chd or .cso image, etc.). Decompress it to .iso first.


2. Applying the patch
---------------------
Windows: use "Delta Patcher" or "xdelta UI".
  - Source / original file: Evangelion - Jo (Japan).iso
  - Patch: Evangelion_Jo_en.xdelta
  - Click "Apply patch" / "Patch".

Linux / macOS (command line):
  xdelta3 -d -s "Evangelion - Jo (Japan).iso" Evangelion_Jo_en.xdelta Evangelion_Jo_EN.iso

Resulting ISO:
  Evangelion_Jo_EN.iso – MD5 37b732f6e579b75ecbacc9719f37185a


3. Playing
----------
On an emulator (PCSX2), or on a console with your own way of running
backups. The translation was tested on PCSX2.


4. Known limitations
--------------------
- Pictures taken from the anime (gallery, transitions) keep their
  original Japanese text, as do the small kanji building icons on the
  map and the screenshots inside tutorial pages.
- In battle, long radio subtitles overlap the portrait and gauges,
  just as in the Japanese version.


5. Terminology
--------------
The translation follows the official English Evangelion terms:
Eva Unit-01, Angel, AT Field, Third Child, NERV, GeoFront...
Staff names in the credits are kept as in the Japanese version.

The original game belongs to its rights holders (Bandai Namco, khara).
This is a free fan translation. It contains no game data and must never
be distributed together with the ISO.
