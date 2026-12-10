# Platinum Trainer Editor

**A browser-based Pokémon Platinum (USA) trainer, Pokémon and wild encounter editor.**

Platinum Trainer Editor is a tool designed to edit trainer data, Pokémon data and wild encounters in Pokémon Platinum (USA). It runs directly in your browser, allowing you to load a ROM, modify trainer teams, Pokémon and encounter tables, and export a modified ROM without uploading your game to an external server.

**[Open Platinum Trainer Editor](https://kkvzn.github.io/Plat-Trainer-Editor/)**

---

## Features

**Trainers**

- **Trainer Editor** – Browse and edit trainers from Pokémon Platinum, with search and filtering by name, class, Pokémon, held items and moves.
- **Trainer Teams** – Change species, forms, levels, held items and moves of every Pokémon a trainer uses. Trainer AI flags and bag items are editable too.
- **Nature** – Choose the Nature of each trainer Pokémon, or leave it on *Default*.
- **IVs** – Set custom IVs for each trainer Pokémon.
- **Shiny** – Make any trainer Pokémon shiny.
- **Pokémon Conditions** – Starting HP and status conditions (burn, poison, bad poison, paralysis, sleep, freeze). Click a status to set it, click it again to turn it off.
- **Battle Settings** – Manage single and double battle configurations.

**Encounter Editor**

- Browse every location and edit its wild Pokémon: species and level of each slot, with search by location or Pokémon.
- **Tall grass** – The 12 grass slots with their real chances (20/20/10/10/10/10/5/5/4/4/1/1 %).
- **Morning, Day and Night** – Slots 3 and 4 (the two 10 % slots) are the only ones that change with the time of day: pick morning (base slots), day or night and edit the species used in each. The other slots never change.
- **Water** – Surf, Old Rod, Good Rod and Super Rod, each with its own encounter rate and species/min/max levels.
- **Encounter rate** – The same value shown by DSPRE, with an info tooltip.
- **Preview** – A summary of the species and their overall chance, following the time of day you selected.
- Changes are written to the ROM's `pl_enc_data.narc` on export and included in the changelog.
- Not covered yet: swarms, Poké Radar, dual-slot (GBA cartridge) Pokémon, Rock Smash, Great Marsh and honey trees.

**Pokémon Editor**

- Base stats, types, abilities and EV yield.
- Evolutions, TM/HM compatibility and learnsets.
- Catch rate, base experience yield, base friendship, growth curve and Pokédex color.
- Held items of wild Pokémon, with their chances.
- Egg groups, hatch steps and the species an egg hatches into.
- Gender ratio with a live ♂/♀ preview.
- Info tooltips that briefly explain the less obvious fields.

**Export and compatibility**

- **ROM Export** – Generate a modified Pokémon Platinum ROM directly in your browser. The Nature, IV, shiny, HP and status code is injected into DSPRE's synthetic overlay (the editor looks for free space on its own), so it does not conflict with other overlay patches.
- **DSPRE Compatibility** – Export modified trainer data files for use with DSPRE. Trainer data stays valid and readable in DSPRE (Nature and IVs are not shown there, since they live in the injected tables).
- **Changelog** – Download a readable text list of every change you made.
- **JSON Import and Export** – Export and import trainer data for easier editing and backup.
- **Reloading a patched ROM** – Natures, IVs, shiny, HP and status already in a ROM patched by this editor are read back when you load it again.
- **Mobile friendly** – The layout adapts to phones and tablets.
- **Local Processing** – Your ROM is processed locally and is never uploaded to a server.

## Requirements

- Pokémon Platinum (USA) ROM.
- A modern browser (Google Chrome or Microsoft Edge recommended).
- The **Expand ARM9** patch from DSPRE's Patch Toolbox, or allow the editor to apply the required patch during export.

The synthetic overlay functionality requires the ARM9 expansion. If the required patch is missing, the editor can offer to apply it to the exported ROM.

## How to Use

1. Open the [online editor](https://kkvzn.github.io/Plat-Trainer-Editor/).
2. Select your Pokémon Platinum (USA) ROM.
3. Browse the trainer list and select a trainer, or switch to the Encounter Editor to edit wild encounters.
4. Edit the trainer's Pokémon: species, level, item, moves, Nature, IVs, shiny and starting HP/status. In the Encounter Editor, edit the slots of a location.
5. Export the modified ROM or the trainer data files for DSPRE.
6. Test your modified ROM in an emulator.

## Desktop Version

A desktop version built with Electron is also available.

### Requirements

- [Node.js (LTS)](https://nodejs.org/)

### Running the application

Clone or download this repository, then open a terminal in the project directory and run:

```bash
npm install
npm start
```

### Building the Windows executable

```bash
npm run build
```

The portable executable will be generated in the `dist` directory.

For macOS and Linux, run the appropriate Electron Builder command on the target operating system.

## Project Status

The trainer editing and ROM export workflow is functional and has been tested with melonDS.

Nature and IV support has been checked by emulating the game's own party-building routine with the patched code, using the real trainer data of Pokémon Platinum (USA): the Nature and IVs chosen in the editor reach the right trainer and the right Pokémon slot. Checking the final stats in a real game is still recommended for important changes (for example, a level 100 Pokémon with distinct IVs makes every stat distinguishable).

The project is still under development. Additional features and improvements may be introduced in future releases.

## Future Plans

The following features are planned for future updates:

- **Expanded Trainer Settings** – Introduce additional options for configuring trainer battle parameters.
- **Improved Trainer Management** – Enhance trainer browsing, searching, filtering, and editing workflows.
- **Validation Tools** – Add checks to detect invalid or inconsistent trainer data before exporting.
- **Additional Export Options** – Improve compatibility and flexibility when exporting modified trainer data.

These plans may evolve as development progresses.

## Credits

- **DSPRE** – Tools and patching infrastructure for Pokémon ROM editing.
- **melonDS** – Nintendo DS emulator used for testing.

## Disclaimer

This project is intended for personal ROM editing, modding, and educational purposes.

You must provide your own legally obtained Pokémon Platinum (USA) ROM. The project does not distribute copyrighted game files.

Pokémon and all related trademarks are the property of Nintendo, The Pokémon Company, and their respective owners.
