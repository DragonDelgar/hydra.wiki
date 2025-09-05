A path spells out a series of Star Power activations. Each activation has a number of skips and possibly additional symbols indicating other mechanics that need to be executed in order to follow the path's usage of Star Power.

## Skips

Skip an SP activation by letting the glowing activation note go by.

You can hit a different pad from the activation note and it won't be an overhit. This can be helpful if you have to skip during a complex pattern, where it'd throw you off to leave out the activation note.

| Path | Meaning |
| --- | --- |
| `1 2 0` | Skip 1, then activate.<br>Next, skip 2, then activate.<br>Finally, skip 0 (activate right away without skipping). |
| `0 0 0 0` | Activate without skipping for the whole song.<br>(Hydra will always show trailing 0s.) |

## Squeeze In / Squeeze Out (+/-)

| Path | Meaning |
| --- | --- |
| `2+` | Squeeze in: Skip 2, then activate, and when Star Power is about to run out make sure to chain the SP phrase. |
| `1-` | Squeeze out: Skip 1, then activate, and when Star Power is about to run out make sure to not chain the SP phrase. |
| `3++-` | `+` can chain with itself and with `-`, but it's rare. |

[Check out the full page on SqIn/SqOuts.](https://github.com/DragonDelgar/hydra/wiki/Squeeze-In-and-Squeeze-Out)

## Early Fills (E)

`E0` is the only `E` where triggering the early fill is required or else you miss the path. For `E1`, `E2`, and so on, the early fill is being skipped whether it appears or not; it's just trickier to count since it might not show up.

| Path | Meaning |
| --- | --- |
| `E3` | When you gain the 2nd bar of SP, if the early fill appears, this will be 3 skips including the early fill.<br>If the early fill doesn't appear, count it as an invisible skip, OR count to 2 skips instead of 3. |
| `E0` | When you gain the 2nd bar of SP, hit the SP-granting note early to trigger the early fill, then activate on it. |

[Check out the full page on E fills.](https://github.com/DragonDelgar/hydra/wiki/Early-Fills-(E))