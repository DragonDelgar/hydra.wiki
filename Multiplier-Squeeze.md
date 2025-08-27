A **multiplier squeeze** is a scoring interaction that can occur near the start of a song due to cymbals and dynamics. Bonus points from multiplier squeezes are small, but they can be present even in charts that don't have Star Power.

The telltale point difference of `15` is almost always due to a multiplier squeeze, though they can add up to other increments of `15` and `50`.

Multiplier squeezes on cymbals are the most common, and are also known as **cymbal squeezes**.

# Example

<img width="500" height="300" align="right" alt="A screenshot of a multiplier squeeze encountered in Clone Hero." src="https://github.com/user-attachments/assets/423263f1-ba47-41b8-bf2c-231213ff817c" />

In this picture, the player happens to be in a position where the next 2 notes are coming at the same time, but the first hit will have the `3x` combo multiplier and the second hit will have `4x`.

Using the leeway of the timing window, the player can control which note is hit first.

Cymbal, then kick: `3*65 + 4*50 = 395 points`

Kick, then cymbal: `3*50 + 4*65 = 410 points`

So this point difference can be thought of as a `+15` added to the total score if the player executes the multiplier squeeze correctly.

# In Hydra

Scores in Hydra include all multiplier squeezes.

Multiplier squeezes are listed in the first section of path details:
* Which multiplier increase the squeeze happens at (`2x`, `3x`, or `4x`)
* The squeeze's point value
* The chord that the squeeze happens at
* An instruction for exactly how to perform the squeeze

<details>

<summary>Click to view image</summary>

<br><img align="right" alt="Screenshot of Hydra with multiplier squeeze details highlighted (first section in a path's details list)." src="https://github.com/user-attachments/assets/67dc23c8-e2c5-4cc0-be6e-ea02ff9de053" />

</details>

# Details

Usually, the combo multiplier builds up to `4x` in a consistent way: The first 9 notes have `1x`, the next 10 notes have `2x`, and so on, giving you the same points every time. Sometimes, however, a 2-note chord will come at the right time, where the two notes aren't scored on the same multiplier. This happens because notes are scored individually, exactly when they're hit.

So even though the two notes are charted to be simultaneous, the first one to be hit will be on the lower multiplier and the later one will be on the higher multiplier. When the two notes also have different base values, suddenly there's a more-points and a less-points way to hit this chord. For more points we want to hit the higher-valued note last, so that it gets the higher multiplier.

The squeeze's point value is just the base point difference between the notes.

| Lower Note | Higher Note | Multiplier Squeeze |
| --- | --- | --- |
| `50` (normal) | `65` (cymbal) | `+15` |
| `50` (normal) | `100` (accent) | `+50` |
| `50` (normal) | `130` (cymbal accent) | `+80` |
| `65` (cymbal) | `100` (accent) | `+35` |
| `65` (cymbal) | `130` (cymbal accent) | `+65` |
| `100` (accent) | `130` (cymbal accent) | `+30` |

The same idea applies to 3-note chords, although the combinations involved are more complicated. Because of 3-note chords and the 4 different base values for notes, there are actually a lot of combinations for multiplier squeezes.

However, in terms of execution, every multiplier squeeze can be framed as picking out a single note to hit either early or late depending on the situation.

Multiplier squeezes can technically conflict with [frontend squeezes](https://github.com/DragonDelgar/hydra/wiki/Frontend-Squeeze), but you will probably not encounter this. Please don't encounter this...

Multiplier squeezes can also apply to notes that are not simultaneous but _very_ close together. Hydra doesn't consider this yet, but this should also be rare...