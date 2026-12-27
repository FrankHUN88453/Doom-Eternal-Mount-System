# Doom Eternal - Mount System

A mod for DOOM Eternal that mounts other games: it reads the files of a game you already own and lets you play its maps inside DOOM Eternal's engine. The idea is similar to the mount system of s&box.

**Currently supported: Quake III Arena.** More id Tech games are planned.

> Work in progress. There is no download yet.

## How it works

- The whole mod is a single DLL. It does not modify DOOM Eternal's own game files.
- No game data is included. Maps, textures, models and sounds are read from your own Steam copy of Quake III Arena, converted in memory and never written into the game folder.
- DOOM Eternal's renderer draws the picture. The rules, the movement and the bots come from the original Quake III Arena source code that id Software released.

## What works with Quake III Arena

- The original maps as additional maps under their own names, for example `map q3dm1`
- Lightmaps, skies, animated textures, water, slime and lava
- Doors, lifts, crushers, jump pads and teleporters
- Quake weapons, items, powerups and movement
- Deathmatch, tournament, team and capture the flag matches against the original bots
- The Quake display, scoreboard, announcer, sounds and music
- Loading screens with the name and picture of the map
- A Custom Maps entry in the main menu; it shows "Not Installed" when the mounted game is missing

## Requirements

- DOOM Eternal (Steam, Windows)
- Quake III Arena (Steam)

## Usage

Installed games are found automatically through Steam, no launch option is needed.

| | |
|---|---|
| Main menu | Custom Maps |
| Console | `map q3dm1`, `mount_status` for the settings |
| Launch option | `+nomount` keeps DOOM Eternal original |

Single player only. It is not made for DOOM Eternal's online modes.

## Credits and legal

- Quake III Arena source code: Copyright (C) 1999-2005 id Software, Inc., released under the GNU General Public License, version 2 or later. The mod builds on it.
- This is an unofficial fan project. It is not affiliated with or endorsed by id Software, Bethesda or ZeniMax. DOOM, Quake and their logos are trademarks of their owners.
- You need to own both games.
