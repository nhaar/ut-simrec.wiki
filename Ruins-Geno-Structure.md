Visualization for how the Ruins segments compose a run with the standard route. {} indicates a random variable.
Keywords refer to the segment names, except for a few special words:
* blcon - The random encounter time
* steps - Number of steps in current room and kill count
* encounter - Time to clear current encounter

```
ruins-start
{blcon}
ruins-hallway
{steps}
ruins-leafpile
{blcon}
{encounter}
ruins-leafpile-transition

// this notation: repeat below 10 times
[x10
{steps}
{blcon}
{encounter}
ruins-first-transition
]

{steps}
ruins-leaf-fall
{blcon}
{encounter}
leaf-fall-transition
{steps}
ruins-one-rock
{blcon}
{encounter}
ruins-maze
ruins-three-rock
{steps}
{blcon}
{encounter}
three-rock-transition
{steps}
{blcon}
{encounter}

[{?} // random number of times
ruins-second-transition
{steps}
{blcon}
{encounter}
]

ruins-napsta
{blcon}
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