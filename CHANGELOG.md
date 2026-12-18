1.6.6.3

- Nothing

1.6.6.2

- Small internal fix for TOP integration
- Made fluid-container hand interactions server-authoritative

1.6.6.1

- Fixed public fluid API getters returning null for registered fluids
- Fixed ignoble status carrying over between custom hive drops
- Fixed automated Industrial Apiaries putting offspring in princess/queen slot in exact circumstances
- Fixed tool's redstone charging recipe consuming extra tools and losing tool metadata
- Fixed Scoop silk harvesting accepting less than the configured energy cost
- Fixed repair effects treating Scoop and Grafter power bars as repairable durability
- Fixed empty Scoop and Grafter power bars appearing only after hovering in some GUIs (upstream #301)
- Fixed Scoop and Grafter rejecting small RF charges, (EIO Wired Chargers e.g) (upstream #290)
- Fixed Scoop and Grafter energy tooltips ignoring the configured display units (in client.config.cfg)
- Fixed English capitalization and spelling inconsistencies

1.6.6.0

- Industrial Apiary should no longer query six sides for redstone every tick when redstone mode does not need it
- Skip cover ticking in Industrial Apiaries without installed covers
- Added The One Probe integration based on the original Waila integration design
- Adopt Forestry Apiary flower cache refresh when opening Industrial Apiary GUI
- Fixed Advanced Mutatron sapling duplication when double-clicking the output (upstream #299)
- Improved Industrial Apiary performance when inventories are full by skipping unnecessary NBT comparisons
- Fixed cover duplication when breaking and replacing machines (upstream #240, #261)
- Fixed startup crash when langfile metadata is unavailable (upstream #271, #274, #276, #277, #279, #283, #284, #286, #291, #292, #296; PR #280).
- Fixed uranium mutagen recipes for IC2 and other mods (upstream #259, #263)