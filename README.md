# Atlantis

A new neutral town for [VCMI](https://vcmi.eu), the open-source engine for Heroes of Might and Magic III.

![Atlantis town screen](screenshots/01-town.png)

Atlantis was an empire of mage-engineers that sank beneath the sea, yet endured under a crystal dome in the depths. Now the waters are receding, and Atlantis returns to the shores.

- 14 creatures (7 levels with upgrades), 2 hero classes, 16 heroes
- Own town screen, siege, puzzle map, creature animations and sounds, and town music
- English and Polish texts

The full list of creatures and buildings is in [description.md](atlantyda-town/description.md).

![Creatures](screenshots/02-creatures.png)

![Siege](screenshots/03-siege.png)

![Heroes](screenshots/04-heroes.png)

The pictures above are put together from the mod's own files, without the game interface.

## Requirements

- VCMI 1.8.0 or newer
- Heroes III data files (Shadow of Death or Complete), as for every VCMI game

HotA is not required.

## Installation

1. Download this repository as a ZIP file (Code → Download ZIP).
2. In the VCMI launcher open Mods, choose to install from a file and select the ZIP.
3. Enable **Atlantis** and start the game.

To install it by hand, copy the folder `atlantyda-town` to the `Mods` folder of VCMI, so that `Mods/atlantyda-town/mod.json` exists.

If you have version 1.0.0, delete the folder `Mods/atlantis-town` first. The mod ID changed in 1.0.1, so saved games made with 1.0.0 do not work with newer versions.

## Known limitations

- Hero figures on the adventure map and in battle are borrowed by name from the original game.
- The Coral Gardens and the Hippocampus Stables are drawn as part of the dwelling they belong to, and clicking them opens that dwelling.
- The town has no shadow on the adventure map.
- Balance has not been tested widely yet.

Bug reports and balance feedback are welcome in the Issues tab. Please attach `VCMI_Client_log.txt`.

## Credits and license

Made by Smismas. Most graphics and creature sounds were made with the help of generative AI tools. The town music was composed for this mod.

The mod is released under [CC BY-NC-SA 4.0](LICENSE.md). It contains no files from Heroes III or other mods and refers to assets of the original game only by name.
