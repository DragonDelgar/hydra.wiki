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

# Double Offsetting (wip)

Hitting an activation note late will make that Star Power usage end slightly late—which makes its backends slightly easier to get. This means that whether you get a backend or not depends on not just the backend note's hit timing, but also the activation's hit timing.

Therefore, the best way to hit backend squeezes is to activate late and hit the backend early, since those two offsets add up. I don't know if this very specific detail has a name, so I'm calling it double offsetting.

### Complete formula (wip)

Activating SP early or late adjusts the backends' ms values by a corresponding amount. So to check with numbers whether you hit a backend, you'd check whether this expression is true:

`(backend_ms_value - activation_hit_timing) + backend_hit_timing < 0`

But to make things simpler, with the backend value as a static number to hit, this arrangement is nicer:

`activation_hit_timing - backend_hit_timing > backend_ms_value`

For example, if a backend is `100 ms`, then you know that to hit it your activation/backend timings need to be something like `+50/-50`, which agrees with our intuition to activate late and hit the backend early. This math also shows how if one offset doesn't quite make it, the other offset can compensate, like hitting the squeeze with `+30/-70` (although that `-70` is way harder).

There's one further complication, which is that delaying Star Power activation by X milliseconds technically doesn't delay the end of Star Power by X milliseconds. Star Power duration works in measures, so to determine the correct impact of the activation timing, we have to convert that timing to measures at the moment of activation, and then convert that tiny sliver of a measure back into milliseconds at the moment where SP runs out.

Converting back and forth like that is doable using the time signatures and BPMs at those points in time. Skipping ahead to the final formula:

`activation_hit_timing * (activation_bpm/backend_bpm) * (backend_timesig/activation_timesig) - backend_hit_timing > backend_ms_value`

The unit conversions work with time signatures as beats-per-measure values, but you'll get the same result if you abuse notation and just use them like they're fractions.

Example: You're trying to hit a `100 ms` backend. The whole song is a constant 130 BPM, but between your SP activation and the backend, the time signature changes from 4/4 to 3/4.

`activation_hit_timing * (130/130) * (0.75/1.0) - backend_hit_timing > 100 ms`

Now we can see that the time signature change has basically put a scaling factor on the activation offset:

`activation_hit_timing * 0.75 - backend_hit_timing > 100 ms`

(To do: add diagrams? Separate page?? Oof)

# Other Details

The point difference of a backend squeeze is the `4x` value of the notes that were squeezed, i.e. increments of `200` or `260`.

The later you hit the activation note in the name of hitting backends, the harder that activation's frontend squeeze becomes.

[SqIn/SqOuts](https://github.com/DragonDelgar/hydra/wiki/Squeeze-In-and-Squeeze-Out) are when a backend also grants SP. Hitting a SqIn has the same feel as a backend squeeze, while SqOuts are like doing the opposite.

> [!IMPORTANT]
> Backends *after* a SqOut chord are not counted as backend squeezes because they are also squeezed out. However, if the SqOut chord *itself* has more than 1 note, the optimal way to hit it is to squeeze out only one of the notes (the least valuable one); the rest can still be backend squeezes if they're hit earlier, thanks to the timing window.

The activation timing that adds to your backend timing is affected by tempo and time signature changes. For example, if you activate `30 ms` late, and then the tempo doubles, SP will end `15 ms` late.