# Simple Missile & Bomb Tracker + Tac Map Trails

A BepInEx mod for Nuclear Option that shows where your missiles and bombs travel. It draws smooth flight trails on the tactical map and cockpit radar, then marks where each weapon hit, missed, or was intercepted.

## 1.0.2

- Works with game version 0.35.
- Trails no longer disappear from the map when the view is far from the map center on large maps.

## Installation

Requires BepInEx 5 and Nuclear Option 0.35.

Install or update through NOMM.

For manual installation, close the game and extract the release ZIP into `BepInEx/plugins/SimpleTracker` inside your game folder. Remove the old tracker folder first if updating; keep your config file.

## Configuration

Start the game once with the mod installed, then edit:

`Nuclear Option/BepInEx/config/nuclearoption.simplemissilebombtrackerandtacmaptrails.cfg`

Settings are also available in the BepInEx configuration menu. Optional 3D trails are off by default.

Only tracks your aircraft's weapons. Does not change weapon damage or guidance.

By HillMangYo. MIT license.
