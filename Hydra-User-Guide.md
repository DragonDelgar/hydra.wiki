This is a guide for Hydra's UI, which is developed alongside the analysis code and [periodically released as an executable](https://github.com/DragonDelgar/hydra/releases).

The Hydra app is a standalone program that doesn't interact with Clone Hero or modify song files.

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

## Reference Image: Main Window (Library)

<img alt="Image of Hydra's main window, a song library." src="https://github.com/user-attachments/assets/bfd0bb26-c287-4762-bf74-9e90acc5d4c2" />

1. Remove song folder button.
2. Add folder button.
3. Refresh scan button. Sets the song library to the songs found within the added song folders.
4. Analysis view mode (difficulty/pro/2x). Created and viewed paths will be for this combo of settings. If your paths seem to missing, double check these.
5. Search filter for the song list.
6. Song list. Click a song to go to Song Details. In each row, the displayed path is the optimal path.
7. Page view controls for the song list.

## Reference Image: Song Details

<img alt="Image of Hydra's song details window." src="https://github.com/user-attachments/assets/6d75da2b-5372-441f-b4ca-a35cd2777629" />

1. Song information: Title, Artist, Charter, Hash (unique identifier).
2. Optimal score and optimal path(s). Click a path to view path details on the right.
3. More Paths ordered as score tiers decreasing from optimal. Click a path to view path details on the right. This list is customizable with the settings in this window (label 5).
4. The hardest timing difficulty for each path. The higher the number, the more you have to push a timing window in order to hit a SqIn, SqOut, or E0. The more negative the number, the more it's like the SqIn/SqOut/E0s will hit themselves if you hit with normal timing. No number at all means that there are no timing mechanics in that path.
5. Score range setting. More Paths consists of scores/paths that are less than optimal, but within this range. High values here will slow down analysis.
<br>&ensp;Limit timings setting. During analysis, More Paths will ignore paths with timing difficulty harder than this limit (see label 4). See [this section](https://github.com/DragonDelgar/hydra/wiki/Hydra-User-Guide/_edit#ignoring-paths-with-sqinssqoutse0s-that-are-too-hard) for more details.
6. Analyze button. Click to analyze using the current settings, creating a list of paths that you can view at any time later when revisiting this song. If you already had path results, clicking this will fully replace the old results.
7. Copy path string button. Saves the path and its score to clipboard.
8. Path details: Multiplier squeezes. Expand each one for instructions on how to hit it.
9. Path details: Every activation in the path. The SP meter when activating, the measure number when activating, and the timing difficulty are given. Expand each one for details on how to hit it, including frontends and backends. 
10. Path details: Leftover SP. Sometimes even top paths have leftover bars of SP at the end of the song.
11. Path details: Score breakdown. This can be directly compared to the score breakdown in Clone Hero's results screen.