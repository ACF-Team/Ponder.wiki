Adds a halo to a named model within the environment.

## Properties
### ``Time:number``
⠀⠀⠀⠀The time to start drawing the halo at.
### ``Length:number`` (default 0.5)
⠀⠀⠀⠀The time it takes for the halo to transition to its expected color and number of passes.

***

### ``Target:string``
⠀⠀⠀⠀The named model's name. Must be unique throughout the storyboard.

***

### ``Color:color`` (default 255, 255, 255)
⠀⠀⠀⠀The color of the halo.

***

### ``BlurX:number`` (default 2)
⠀⠀⠀⠀The strength of the halo's blur on the X axis.
### ``BlurY:number`` (default 2)
⠀⠀⠀⠀The strength of the halo's blur on the Y axis.

***

### ``Passes:number`` (default 1)
⠀⠀⠀⠀The number of times the halo should be drawn per frame.
### ``Additive:boolean`` (default true)
⠀⠀⠀⠀If true, sets the render mode of the halo to additive.
### ``IgnoreZ:boolean`` (default false)
⠀⠀⠀⠀If true, renders the halo through everything.

***

### ``Easing:function`` (default math.ease.InOutQuad)

⠀⠀⠀⠀An easing function for the addition length that takes in a 0 - 1 number and returns a 0 - 1 number. Linear movement can be accomplished using a simple lambda: `function(x) return x end`