A **backend squeeze** is a point squeeze that is possible when there are notes very close to where a Star Power activation ends. These borderline notes, or backends, are scored with the SP multiplier if hit early; so if hit late, it can be considered a point loss compared to optimal play.

The difficulty of a backend squeeze depends on how early or late the note is relative to the end of SP. A lot of notes that are technically backends are so early that you'll never miss them. 

> [!IMPORTANT]
> In the current version of Hydra, difficult backends (which require squeezing very late notes into the end of SP) are not counted in scores because (until logic improves) each one may or may not be possible.
>
> Therefore, finding and hitting one of these **extended backends** in addition to all of the other scoring mechanics can cause you to exceed your path's listed score. This can even result in "above optimal" scores.

The longer the path, the more that backend squeezes add up. Point values usually range from `200`–`1240` points per activation, which makes backend squeezes (in a song with Star Power) a lot more impactful than [multiplier squeezes](https://github.com/DragonDelgar/hydra/wiki/Multiplier-Squeeze) and slightly more impactful than [frontend squeezes](https://github.com/DragonDelgar/hydra/wiki/Frontend-Squeeze).

> [!TIP]
> Habitually hitting activation notes a bit late makes SP end a bit later, which can help make backend squeezes more likely even when you're not "going for them" near the end of SP.

# Example

<img width="500" height="300" align="right" alt="A screenshot of a backend squeeze encountered in Clone Hero." src="https://github.com/user-attachments/assets/6e986f37-c706-4ed9-bd9c-482b43b38b24" />

In this picture, a Star Power activation is ending, exactly on `Kick` + `Yellow Cymbal`. Therefore, the timing for this backend is `0 ms`.

The point difference is the `4x` value of each note squeezed, so here it's `460`.

There are two player inputs that work together to ensure that these notes are hit inside active SP. First is the activation note, which happened earlier at the start of this SP. Let's say we hit it late, with a timing of `34 ms`, thereby making the end of Star Power also late by `34 ms`.

The second input is the backend chord itself. We want to hit the `Kick` + `Yellow Cymbal` early. But let's say we fumble and hit it slightly late, with a timing of `10 ms`.

Even though the direct note timing is later than what the backend squeeze requires, accounting for the activation timing is like subtracting it:

`0 ms` (the squeeze's timing) + `10 ms` - `34 ms` = `-24 ms`, meaning that putting everything together, we hit the backend chord 24 milliseconds before the end of SP, successfully getting the backend squeeze.

Math aside, the later the backend squeeze is, the more you need a late activation or an early hit on the backend. For extremely late backends, you'll need to push both timing windows to the limit.

# In Hydra

Scores in Hydra include backend squeezes up to `3 ms`, erring on the side of caution when it comes to late backends that may or may not be possible.

Backends are listed in a table in each activation's details. Backends that are SqOuts are noted, as well as uncounted backends.

> [!NOTE]
> The timings in the backend table are relative to the end of SP. To turn it into the hit timing that you need to be earlier than, flip the sign (change negative to positive and vice versa).

<details>

<summary>Click to view image</summary>

<br><img align="right" alt="Screenshot of Hydra with backend squeeze details highlighted (a table in an activation's details)." src="https://github.com/user-attachments/assets/30b3d5f6-61de-40d7-a9c6-bb6385f257a7" />

</details>

# Details

The point difference of a backend squeeze is the `4x` value of the notes that were squeezed, i.e. increments of `200` or `260`.

The later you hit the activation note in the name of hitting backends, the harder that activation's frontend squeeze becomes.

[SqIn/SqOuts](https://github.com/DragonDelgar/hydra/wiki/Squeeze-In-and-Squeeze-Out) are when a backend also grants SP. Hitting a SqIn has the same feel as a backend squeeze, while SqOuts are like doing the opposite.

> [!IMPORTANT]
> Backends *after* a SqOut chord are not counted as backend squeezes because they are also squeezed out. However, if the SqOut chord *itself* has more than 1 note, the optimal way to hit it is to squeeze out only one of the notes (the least valuable one); the rest can still be backend squeezes if they're hit earlier, thanks to the timing window.

The activation timing that adds to your backend timing is affected by tempo and time signature changes. For example, if you activate `30 ms` late, and then the tempo doubles, SP will end `15 ms` late.