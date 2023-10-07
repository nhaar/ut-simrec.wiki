Visualization for how the Ruins segments compose a run with the standard route. {} indicates a random variable.
Keywords refer to the segment names, except for a few special words:
* blcon - The random encounter time
* steps - Number of steps in current room and kill count
* steps* - Means that the steps require fixing, as the encounter may be encountered before the end of the room or after reaching the end
* encounter - Time to clear current encounter, which is undetermined until a dice roll happens

Step indication always comes after its downtime/room segment is declared

Bracket notation: something enclosed in brackets refer to something that happen a number of times

[1, ...] -> 1 time
[?, ...] -> number of times is actually random

Inside the brackets, a number with colon means it happens only a number of times (implied to be unknown when it happens exactly)

(segment - segment) : represents a delta addition to the time

```C#
{def: frogskip-save
EITHER 0
OR not-frogskip - frogskip)
}

{def: first-half-encounter
EITHER whim
OR froggit-lv2 {frogskip-save}
OR froggit-lv3 {frogskip-save}
}

{def:2x-mold
EITHER dbl-mold
OR dbl-mold-19
}

{def:3x-mold
EITHER tpl-mold
OR tpl-mold-18
OR tpl-mold-19
}

{def:froggit-whimsun
EITHER frog-whim
OR frog-whim-19
}

{def:2x-frog
EITHER dbl-frog
OR dbl-frog-19
}

{def: second-half-encounter
EITHER sgl-mold
OR {2x-mold}
OR {3x-mold}
OR {froggit-whimsun}
OR {2x-frog}
}

ruins-start
{blcon}
ruins-hallway
ruins-leaf-pile
{steps*}
{blcon}
{first-half-encounter}
leaf-pile-transition

// kills 2-11 in the first half
[10,
1: (lv-up - you-won)
{steps}
{blcon}
{first-half-encounter}
ruins-first-transition]

leaf-fall-downtime
{steps}
{blcon}
{first-half-encounter}
leaf-fall-transition
ruins-one-rock
{steps}
{blcon}
{first-half-encounter}
one-rock-transition
ruins-maze
three-rock-downtime
{steps}
{blcon}
{second-half-encounter}
three-rock-transition
{steps}
{blcon}
{second-half-encounter}

// second half encounters, excluding the first two ones
[?,
ruins-second-transition
{steps}
{blcon}
{second-half-encounter}]

ruins-napsta
{blcon}
nobody-came
ruins-switches
{blcon}
perspective-a
{blcon}
perspective-b
{blcon}
perspective-c
{blcon}
perspective-d
{blcon}
ruins-end
```