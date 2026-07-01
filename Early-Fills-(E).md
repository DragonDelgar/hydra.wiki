**Early fills**, also known as **calibration fills** or simply **E**, are activation fills that occur at just the right time after the player gets a second bar of Star Power; if that bar of SP is gained early, the fill will appear, and if the SP is gained late, the fill won't appear.

When the E fill is also the fill that the path wants to activate on, that activation will be called `E0` in the path. As in: make the early fill appear, and then activate on it immediately.

E fills can happen in paths but be skipped anyway. Hydra paths keep track of these as `E1`, `E2`, and so on. The skip number includes the E fill, so if the early fill doesn't appear then the player should treat it like a skip happened anyway OR reduce the skip number by 1.

The magic distance from SP gain to fill start where `E` happens is 4 beats. But check Hydra for the exact timing on the SP note, in milliseconds.

> [!IMPORTANT]
> An `E0` is the only E number where the early fill is **required** to appear, since it's the activation fill.
>
> For any other E number, the path can be followed whether the E fill shows or not, and it's up to you whether you want to control the E fill with your note timing.

# Example

<img width="500" height="300" align="right" alt="A screenshot of the end of a Star Power phrase encountered in Clone Hero." src="https://github.com/user-attachments/assets/326984ee-632c-4807-9b63-49df0b5da6d0" />

E fills are difficult to see coming; this example image is really just any SP phrase. The important thing is that this is the 2nd bar of SP, so right after gaining this SP is the small window where E fills occur.

For this example let's say we're about to begin doing an `E4`.

When we gain this SP, we're at the 50% meter needed for fills to start appearing. If one appears really soon (around 4 beats later), that was the E fill and we know to skip it and also the next 3 fills.

If a fill didn't appear in the next handful of beats, then there are a couple of ways to think about it depending on which feels easier:
* The fill didn't appear, but that's still skip 1 out of 4.
* The fill didn't appear, so there will be 3 skips instead of 4.
* Or, maybe we've memorized / got muscle memory for the fill where SP is eventually activated, so we don't have to count how many fills to skip at all—we just know when in the song to activate.

If this was an `E0`, we would want to definitely hit the Kick-Yellow-Green chord early, so that the E fill appears for activation.

> [!TIP]
> While E fills near `0 ms` are sensitive to your note timing, E's with big ms values will always act the same way if you're not hitting early/late on purpose. So you can worry about them less, especially if they're not `E0`.
>
> For example, a `-50 ms` E will probably never appear if you're hitting it normally. Though Hydra will be thorough and show you a `-50 ms' 'E2', you might as well replace that 'E2' with '1'.
> In the other direction, a '+50 ms' 'E2' might as well be written as a '2'.

# In Hydra

In Hydra's path notation, the prefix `E` appears on any activation that has an E fill. For `E0` the early fill _is_ the activation, whereas for other E numbers the early fill is the first counted skip.

Similarly to [SqIn/SqOuts](https://github.com/DragonDelgar/hydra/wiki/Squeeze-In-and-Squeeze-Out), `E0` has a timing requirement in milliseconds for the note that it happens at, and Hydra uses this to express difficulty. So if a path has a millisecond value, it might come from an `E0`. For `E1`, `E2`, etc. those timings aren't counted as difficulty, since forcing those early fills to appear is optional.

> [!NOTE]
> When an E timing is expressed as a difficulty, such as next to an activation or path, the sign is flipped for the consistency of negative = easy and positive = hard. When viewing the E's description (highlighted in this image), the non-flipped timing is given, which is what you would compare to Clone Hero's note accuracy window.

<details>

<summary>Click to view image</summary>

<br><img align="right" alt="Screenshot of Hydra with an E0's details highlighted." src="https://github.com/user-attachments/assets/1f6abd78-430c-41cd-a106-ae413ccd335a" />

</details>

# Details

When you gain your second bar of SP, the game makes sure that even though you can activate SP now, if an activation is already coming up (in the next measure or two), it won't suddenly appear and surprise you. This timing condition is based not on the charted positions of notes, but on real time.

So in some charts, when the spacing is just right, whether you hit that second bar of SP early or late can control whether an activation appears or not. For paths where this happens, the number of skips on that activation is no longer fixed—it can be off by the 1 fill that either appeared or didn't. Whether it appears by default or not depends on both the exact timing in the chart and your typical note accuracy.

Controlling the early fill by forcing it to appear is only required for `E0`, but in all cases you can benefit from forcing it to be consistent since that also makes the skips consistent.

Your audio/video calibration affects E fills in the sense that your calibration is capable of making you hit everything early/late. A calibration that has you hitting every note really early may make more E fills show up by default, but in terms of the hit window, the difficulty of the E fill is the same.

