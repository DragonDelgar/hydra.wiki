**Squeeze in** (SqIn) and **squeeze out** (SqOut) are pathing mechanics that happen when active Star Power ends right on an SP phrase's final note. By adjusting the hit timing of the SP-granting note, the player can control whether active SP extends by 1 bar (SqIn) or runs out before gaining 1 bar (SqOut).

In paths, if an activation has a SqIn on it, hitting it is required, otherwise you've done the SqOut instead and that is a different path. And vice versa.

# Example

<img width="500" height="300" align="right" alt="A screenshot of a SqIn/SqOut opportunity encountered in Clone Hero." src="https://github.com/user-attachments/assets/ff274a21-59f1-4bf8-8c88-a452f0ed0aa5" />

In this picture, SP is about to end on the `Kick + Yellow + Green` chord. However, that chord is also an SP phrase, which means it's a SqIn/SqOut opportunity.

To SqIn, all three notes have to be hit early, causing active SP to extend by one bar.

To SqOut, at least one note has to be hit late, so that active SP runs out and _then_ this bar of SP is gained. For maximum points, only the kick should be hit late, so that the other two notes can still get the Star Power multiplier.

# In Hydra

In Hydra's [path notation](https://github.com/DragonDelgar/hydra/wiki/Path-Notation-Quick-Reference), `+` indicates a SqIn and `-` indicates a SqOut, at the end of the activation that the symbol is attached to.

If an activation has a SqIn or SqOut, it'll be described in that activation's details.

> [!NOTE]
> When a SqIn timing is expressed as a difficulty, such as next to an activation or path, the sign is flipped for the consistency of negative = easy and positive = hard. When viewing the SqIn's description (highlighted in this image), the non-flipped timing is given, which you can compare to the millisecond value given by Clone Hero's note accuracy window.

<details>

<summary>Click to view image</summary>

<br><img align="right" alt="Screenshot of Hydra with SqIn/SqOut details highlighted." src="https://github.com/user-attachments/assets/b1f149db-6cf6-4f27-a08b-cc9bb1cbe0d7" />

</details>

# Details

If another SP phrase comes along while you're in active Star Power, and you hit it, that bar of SP immediately goes into your active SP, which you might call chaining or extending SP. In some cases, though, this SP phrase might come right when your active SP is running out, in which case you can actually _control_ whether the SP chains or not by hitting that SP phrase early or late.

**A skip with a minus on it** means squeeze out: This can be achieved by activating early (so your SP ends earlier), or hitting the last note in the SP phrase late. Or both.

**A skip with a plus on it** means squeeze in: This can be achieved by activating late (so your SP ends later), or hitting the last note in the SP phrase early. Or both. Hitting a SqIn is just like hitting a [backend squeeze](https://github.com/DragonDelgar/hydra/wiki/Backend-Squeeze).

> [!NOTE]
> For optimal scores, if a SqOut chord is more than 1 note then there is the added challenge of leaving out _only_ one SqOut note—the least valuable one—while still hitting the rest of that chord inside SP.

SqIn/SqOuts are the main source of timing difficulty: the millisecond values in Hydra that indicate just how early or late the SqIn/SqOut note has to be hit. A value of `0.0ms` is perfectly 50/50, where hitting early results in a SqIn and hitting late results in a SqOut. But a lot of SqIn/SqOut timings are positive due to charting conventions: in this case, hitting a bit late will still be a SqIn and only hitting _really_ late will be a SqOut.