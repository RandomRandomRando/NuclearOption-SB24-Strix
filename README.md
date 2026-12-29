# SB-24 Strix (preview)

A new two seat stealth bomber for Nuclear Option. This is an unofficial fan mod, not made or endorsed by Shockfront Studios.

> **Made entirely by AI.** The 3D model, textures, code, sounds and texts of this mod were all made with AI. I chose the direction, gave feedback, test flew it and decided what went in.
>
> **This is a preview.** It is not finished, and anything in it can still change.

<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/95a744db-0f59-4830-9f79-aca091c31696" />
<img width="3423" height="1438" alt="image" src="https://github.com/user-attachments/assets/7ce95a2c-6fe0-42f9-88ef-862425d2a02f" />
<img width="3424" height="1437" alt="image" src="https://github.com/user-attachments/assets/97911c06-3d85-4033-9044-4619839903c9" />

## About the aircraft

The SB-24 Strix is an interdiction stealth bomber, made for striking high value targets behind enemy lines. In size and payload it sits between the Vortex and the Darkreach.

The SB-24 Strix is designed to be a plausible aircraft that could exist in the near future, fitting the game's future setting. The shape, structure, balance and flight dynamics were calculated and checked against real aircraft and papers. 

## What sets it apart from the game's own aircraft

- **Wings that bend:** they flex under load in flight. This is a new feature added to the game, and so far only the C-75 has it.
- **High quality texturing:** sharp panel lines and markings on 8K paint sheets, one for each half of the aircraft.
- **Auxiliary power unit:** an APU with doors, sound and exhaust that starts the engines.
- **Top intake doors:** extra air intakes on top that open up at low speeds and close in cruise.
- **Modeled weapon bays:** the main bay and both outer bays have detailed insides. 
- **Modeled racks for the munitions:** weapons hang on real racks and launchers instead of floating in the bay. Bombs hang in two layers, and the rack arms swing away before the upper ones drop.
- **Modeled flare dispensers:** they sit behind their own doors, which open when you drop flares.
- **Frost and mist:** frost forms on the side windows and on the skin over the cold fuel, depending on height, speed and weather.
- **More detailed flight model:** extra drag near the speed of sound, ground effect, and controls that get weaker at high speed.
- **Gear doors that close in order**, one leaf after the other, with rubber seals.

## Armament (WIP)

| Type | Main Bay, front half | Main Bay, rear half | Main Bay, whole | Outer Bays (each side) |
|:---|:---:|:---:|:---:|:---:|
| **Gun** | - | - | - | - |
| **Bombs** | 8x GPO-500 | 8x GPO-500 | 24x PAB-250<br>24x PAB-250LR<br>4x GBM-500LR<br>4x GPO-2P Auger<br>8x GPO-N (nuclear, 1.5 kt) | 2x PAB-250 |
| **A2G Missiles** | - | - | 8x AGM-68<br>8x AGM-99<br>3x Tusko-B<br>2x ALM-C450 | 4x AGM-48 |
| **A2A Missiles** | - | - | - | 2x AAM-29 Scythe<br>2x IRM-S2<br>2x MMR-S3 |

## What you need

- Nuclear Option, tested with version 0.35.4 in single player
- [BepInEx 5](https://github.com/BepInEx/BepInEx/releases)
- Blueprinter, tested with version 2.2.2

The Strix is a new aircraft. It is not for multiplayer with players who don't have the mod.

## Install

1. Install BepInEx 5 and start the game once, then close it.
2. Install Blueprinter.
3. Download the zip from the [releases page](https://github.com/RandomRandomRando/NuclearOption-SB24-Strix/releases) and unpack it into your `Nuclear Option` folder, so that you get `BepInEx/plugins/SB-24 Strix`. Keep all files in that folder together.
4. Start the game and pick the SB-24 Strix in the hangar of a land base.

To remove it, delete the folder `BepInEx/plugins/SB-24 Strix`.

## Known limits of the preview

- **More weapons are planned.** The weapon bay has to be reshaped for them, which means modifying the model. The shape, size and weapons will change in later versions.
- **The cockpit is a first version.** It was made by AI without any human design input so far, it's subject to change as I need to review the design. 
- **Damage is early.** Parts that break off still look like solid blocks, and the landing gear forgives harder landings than it should. This is the next big job.
- **One paint scheme:** matte gray, on both sides. Skins for both factions are planned.
- **Not tested with other mods**, such as other new aircraft or vehicles. It may work, but please report any problems.
- **Formation lights** do not glow when the aircraft is seen from further away.

## Reporting a problem

Tell me what you were doing, what you saw, the game version and which other mods you use. A picture and the file `BepInEx/LogOutput.log` help a lot.

## Credits

- Engine sound based on an [F110 engine test recording](https://www.dvidshub.net/video/512154/177th-fighter-wing-gas-turbine-engine-testing) by the US Air National Guard, public domain. Its use does not imply endorsement by the US Department of Defense.
- Door motor sounds based on recordings by Joseph Sardin, [BigSoundBank](https://bigsoundbank.com), CC0.
- Built with Blueprinter.

## Licence

Share it, change it, give credit, do not sell it: see [LICENSE.md](LICENSE.md). Shockfront's notice is in [NOTICE.txt](NOTICE.txt).
