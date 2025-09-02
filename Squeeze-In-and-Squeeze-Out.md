**Squeeze in** (SqIn) and **squeeze out** (SqOut) are pathing mechanics that happen when active Star Power ends right on an SP phrase's final note. By adjusting the hit timing of the SP-granting note, the player can control whether active SP chains or not.

In paths, if an activation has a SqIn on it, hitting it is required, otherwise you've done the SqOut instead and that is a different path. And vice versa.

# Example

<img width="500" height="300" align="right" alt="A screenshot of a SqIn/SqOut opportunity encountered in Clone Hero." src="https://github.com/user-attachments/assets/ff274a21-59f1-4bf8-8c88-a452f0ed0aa5" />

In this picture, SP is about to end on the Kick-Yellow-Green chord. However, that chord is also an SP phrase, which means it's a SqIn/SqOut opportunity.

To SqIn, all three notes have to be hit early, causing active SP to extend by one bar.

To SqOut, at least one note has to be hit late, so that active SP runs out and _then_ this bar of SP is gained. For maximum points, only the kick should be hit late, so that the other two notes can still get the Star Power multiplier.

# In Hydra

In Hydra's [path notation](https://github.com/DragonDelgar/hydra/wiki/Path-Notation-Quick-Reference), `+` indicates a SqIn and `-` indicates a SqOut, at the end of the activation that the symbol is attached to.

If an activation has a SqIn or SqOut, it'll be described in that activation's details.

Note that when a SqIn timing is expressed as a difficulty, such as next to an activation or path, the sign is flipped for the consistency of negative = easy and positive = hard. When viewing the SqIn's description (highlighted in this image), the non-flipped timing is given, which you can compare to the millisecond value given by Clone Hero's note accuracy window.

<details>

<summary>Click to view image</summary>

<br><img align="right" alt="Screenshot of Hydra with SqIn/SqOut details highlighted." src="https://github.com/user-attachments/assets/b1f149db-6cf6-4f27-a08b-cc9bb1cbe0d7" />

</details>

# Details

SqIns are similar to backend squeezes: The best way to hit them is to activate SP late, then hit the SqIn chord early.

Since SqOuts are the opposite, it can be hard to leave out _only_ one SqOut note while still hitting as many backends as possible. And activating a bit late, which is normally a good habit for hitting backends, will make SqOuts harder.

SqIn/SqOuts are the most common source of timing difficulty: the millisecond values in Hydra that indicate just how early or late the SqIn/SqOut note has to be hit. A value of `0.0ms` is perfectly 50/50, where hitting early results in a SqIn and hitting late results in a SqOut. But a lot of SqIn/Out timings are positive due to charting conventions, meaning that hitting a bit late will still be a SqIn and only hitting _really_ late will be a SqOut.