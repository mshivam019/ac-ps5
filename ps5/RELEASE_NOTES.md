# Animal Crossing for PS5 — v1.0.1

This release fixes the black screen that appeared if you left the title screen
alone for about a minute. The game now returns to the Nintendo logo and starts
the next title scene.

The fixes were tested in a Linux build of the same game code. They have not been
tested on a PS5 yet.

## Fixes

- Fixed the permanent black screen after the title screen fades out.
- Fixed a possible crash while it rains.
- Fixed several places where a 64-bit address was cut to 32 bits: the train,
  villager houses, insects, the town tune editor and sound messages.
- Includes the October 20 color fix from v1.0.0.

## Updating

Save and close Animal Crossing. Merge the new `PPSA99660` files into your
installed `PPSA99660` folder and keep your `data` folder and saves. You do not
need to prepare the ISO or HD textures again.

## Downloads

- `PPSA99660.zip` contains the app folder for manual or store installation.
- The Windows and Linux ZIPs contain the same PS5 app with installer tools.
- `PS5-Install-Helper-v1.2.0.zip` is an optional helper that prepares your game
  files. It has not changed.

## Requirements

- A PS5 that can run homebrew titles.
- Your own Animal Crossing USA GAFE01 revision 0 ISO/GCM. No game data, HD
  texture pack or saves are included.
