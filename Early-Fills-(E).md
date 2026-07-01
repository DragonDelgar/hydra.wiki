**Early fills**, also known as **calibration fills** or simply **E**, are activation fills that occur at just the right time after the player gets a second bar of Star Power; if that bar of SP is gained early, the fill will appear, and if the SP is gained late, the fill won't appear.

When the E fill is also the fill that the path wants to activate on, that activation will be called `E0` in the path. As in: make the early fill appear, and then activate on it immediately.

E fills can happen in paths but be skipped anyway. Hydra paths keep track of these as `E1`, `E2`, and so on. The skip number includes the E fill, so if the early fill doesn't appear then the player should treat it like a skip happened anyway OR reduce the skip number by 1. 

E timings tend to be biased towards not appearing, requiring significantly early hits to make them appear. 

> [!IMPORTANT]
> An `E0` is the only E number where the early fill is **required** to appear, since it's the activation fill.
>
> For any other E number, the path can be followed whether the E fill shows or not, and it's up to you how much you want to control the E fill with your note timing.

# Example

<img width="500" height="300" align="right" alt="A screenshot of the end of a Star Power phrase encountered in Clone Hero." src="https://github.com/user-attachments/assets/326984ee-632c-4807-9b63-49df0b5da6d0" />

E fills are difficult to see coming; this example image is really just any SP phrase. The important thing is that this is the 2nd bar of SP, so right after gaining this SP is the small window where E fills occur. For this example let's say we're about to begin doing an `E4`.

When we gain this SP, we're at the 50% meter needed for fills to start appearing. If one appears really soon (usually within 2 measures), that was the E fill and we know to skip it and also the next 3 fills.

If a fill noticeably didn't appear in the next 2-ish measures, then there are a couple of ways to think about it depending on which feels easier:
* The fill didn't appear, but that's still skip 1 out of 4.
* The fill didn't appear, so there will be 3 skips instead of 4.
* Or, maybe we've memorized / got muscle memory for the fill where SP is eventually activated, so we don't have to count how many fills to skip at all—we just know when in the song to activate.

If we replay this path and notice the E fill sometimes appears and sometimes doesn't, we'd want to consider hitting the Kick-Yellow-Green chord early or late, just so that it becomes consistent and we don't have to do the above logic every single time.

> [!TIP]
> Even though E fills can be handled reactively using the above logic, getting the E fill to show every time, or not show every time, simplifies it completely.
>
> For example, if a path's `E2` early fill keeps not appearing, that `E2` is essentially a plain old `1` as far as you're concerned.

On the other hand, if this was an `E0`, we would want to definitely hit the Kick-Yellow-Green chord early, so that the E fill consistently appears.

# In Hydra

In Hydra's path notation, the namesake E appears as a prefix on any activation that has an E fill. For `E0` the early fill _is_ the activation, whereas for other E numbers the early fill is the first counted skip.

Similarly to [SqIn/SqOuts](https://github.com/DragonDelgar/hydra/wiki/Squeeze-In-and-Squeeze-Out), `E0` has a timing requirement in milliseconds for the note that it happens at, and Hydra uses this to express difficulty. So if a path has a millisecond value, it might come from an `E0`. E numbers greater than 0 don't use their timings to express difficulty, since forcing those early fills to appear is optional.

> [!NOTE]
> When an E timing is expressed as a difficulty, such as next to an activation or path, the sign is flipped for the consistency of negative = easy and positive = hard. When viewing the E's description (highlighted in this image), the non-flipped timing is given, which you can compare to the millisecond value given by Clone Hero's note accuracy window.

<details>

<summary>Click to view image</summary>

<br><img align="right" alt="Screenshot of Hydra with an E0's details highlighted." src="https://github.com/user-attachments/assets/1f6abd78-430c-41cd-a106-ae413ccd335a" />

</details>

# Details

When you gain your second bar of SP, the game makes sure that even though you can activate SP now, if an activation is already coming up (in the next measure or two), it won't suddenly appear and surprise you. This timing condition is based not on the charted positions of notes, but on real time.

So in some charts, when the spacing is just right, whether you hit that second bar of SP early or late can control whether an activation appears or not. For paths where this happens, the number of skips on that activation is no longer fixed—it can be off by the 1 fill that either appeared or didn't. Whether it appears by default or not depends on both the exact timing in the chart and your typical note accuracy.

Controlling the early fill by forcing it to appear is only required for `E0`, but in all cases you can benefit from forcing it to be consistent since that also makes the skips consistent.

Your audio/video calibration affects E fills in the sense that your calibration is capable of making you hit everything early/late. A calibration that has you hitting every note really early may make more E fills show up by default, but in terms of the hit window, the difficulty of the E fill is the same.

