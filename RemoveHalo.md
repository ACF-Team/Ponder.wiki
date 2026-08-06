Removes any halos from a named model within the environment.

## Properties
### ``Time:number``
⠀⠀⠀⠀The time to start removing the halo at.
### ``Length:number`` (default 0.5)
⠀⠀⠀⠀The time it takes for the halo to transition to its expected color and 0 passes.

***

### ``Target:string``
⠀⠀⠀⠀The named model's name. Must be unique throughout the storyboard.

***

### ``Easing:function`` (default math.ease.InOutQuad)

⠀⠀⠀⠀An easing function for the removal length that takes in a 0 - 1 number and returns a 0 - 1 number. Linear movement can be accomplished using a simple lambda: `function(x) return x end`