(WIP)

This is a guide for Hydra's UI, which is developed alongside the analysis code and [periodically released as an executable](https://github.com/DragonDelgar/hydra/releases).

The Hydra app is a standalone program that doesn't interact with Clone Hero or modify song files.

# How-Tos

Quick instructions for the most common actions in the Hydra app.

## Installing Hydra

1. Download the [latest release](https://github.com/DragonDelgar/hydra/releases).
2. Extract the Hydra folder to any location.
3. To run the app, run `Hydra.exe`.

## Adding songs to Hydra

Song scans in Hydra are really similar to song scans in Clone Hero.

1. In Hydra, click `Add folder...` and then pick your Clone Hero songs folder (or whichever folder contains the songs you want to add).
2. Multiple folders can be added. An added folder can be removed with the red `X` next to it.
3. Click `Scan charts`.

## Getting the optimal path for a song

1. The song should be in Hydra's song library first.
2. Search for or find the page of the song you want to get the path for, then click on the song.
3. Click the `Analyze paths!` button.
4. Once it's done, paths should appear. The first path is optimal.

## Getting the next-best paths other than optimal

If the optimal path is too annoying or difficult, it can help to look at some backup paths: There's often a path that's easier but doesn't sacrifice that many points.

1. In Hydra, click into the song and look at the `More Paths settings` above the `Analyze paths!` button.
2. Set the `Score range` setting to `10` `scores`.
3. Click the `Analyze paths!` button.
4. If that wasn't enough and you want even more, just raise the `Score range` number and analyze again.

## Ignoring paths with SqIns/SqOuts/E0s that are too hard

Hydra can ignore paths that exceed a given timing difficulty, allowing the path list to not get filled up by them.

Paths that have no timing difficulty at all (because they don't have SqIns/SqOuts/E0s) are unaffected by this setting.

1. In Hydra, click into the song and look at the `More Paths settings` above the `Analyze paths!` button.
2. Enable the `Limit timings` setting checkbox.
3. Set the accompanying number setting to the hardest timing you want to allow. For example:
<br>&ensp;To only allow easy timings: `-20 ms`.
<br>&ensp;To allow easy and normal timings: `10 ms`.
<br>&ensp;To allow hard but not extreme timings: `50 ms`.
4. Click the `Analyze paths!` button.
5. The `More Paths` header in the path list will remind you what limit you used when you ran the paths.


## Clearing analyzed songs so all songs are new again

1. Browse on your file system to Hydra's folder.
2. Inside the `_internal` folder, delete `records.json`.
3. This will clear all your analyzed path results without affecting your settings or song library.

# Walkthrough

### Main Window (Library)



### Song Details