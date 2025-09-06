A **frontend squeeze** is a Star Power squeeze that is possible when an SP activation note is part of a chord. In a frontend squeeze, the player hits the activation note first, allowing the remaining notes in the chord to be scored in Star Power. This results in bonus points relative to the opposite outcome, where those notes are left out of Star Power.

The longer the path, the more that frontend squeezes add up. Point values usually range from `200`–`720` points per activation, which makes frontend squeezes (in a song with Star Power) more impactful than [multiplier squeezes](https://github.com/DragonDelgar/hydra/wiki/Multiplier-Squeeze) and slightly less impactful than [backend squeezes](https://github.com/DragonDelgar/hydra/wiki/Backend-Squeeze).

> [!TIP]
> Frontend squeezes are identifiable during gameplay even without any preparation, since Clone Hero signals upcoming activation notes. Habitually hitting activation notes a tiny bit early can be an easy way to tap into some bonus points by default.

# Example

<img width="500" height="300" align="right" alt="A screenshot of a frontend squeeze encountered in Clone Hero." src="https://github.com/user-attachments/assets/8815d8b2-dd97-4b87-8dd9-408c175a6693" />

In this picture, a Star Power activation is incoming, on `Kick` + `Green Cymbal`. The green cymbal is the activation note, which means the kick can either be scored with or without the Star Power multiplier depending on which note is hit first.

Kick then cymbal: `4*50 + (activation) 8*65 = 720 points`

Cymbal then kick: `(activation) 8*65 + 8*50 = 920 points`

The point difference ends up being `200`, which is the `4x` value of that kick note.

# In Hydra

Scores in Hydra include all frontend squeezes.

Frontends are listed first in an activation's details, indicating what chord the activation is on. If the chord has multiple notes, then it has a frontend squeeze. But as mentioned above, you don't really have to worry about memorizing these, as you can just see them coming on each activation.

<details>

<summary>Click to view image</summary>

<br><img align="right" alt="Screenshot of Hydra with frontend squeeze details highlighted (first section in an activation's details)." src="https://github.com/user-attachments/assets/3d16c99e-4142-4f19-81d1-01a33b19006f" />

</details>

# Details

The point difference of a frontend squeeze is the `4x` value of the notes that were squeezed, i.e. increments of `200` or `260`.

Because hitting the activation note earlier makes that Star Power duration end earlier too, going for a frontend squeeze can make that activation's backend squeeze more difficult. This is why the best strategy for getting both squeezes at once is to hit the activation note late in its hit window, and then hit the other frontend notes _even later_, and then hit the backend notes as early as possible. The same applies for hitting a SqIn if an activation has one.

Notes that are a tiny bit before the activation note (within the hit window) can probably also be frontend squeezed, making it even harder to also hit the backend. Hydra doesn't consider this yet, but this should be rare... or else...