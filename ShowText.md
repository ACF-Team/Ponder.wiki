Creates a named text object in the environment.

## Properties
### ``Name:string``
⠀⠀⠀⠀The unique identifier for the text object.

***

### ``Text:string``
⠀⠀⠀⠀The text shown. If Markup isn't present, this will be used.
### ``Markup:string``
⠀⠀⠀⠀Markup variant of Text. Overrides Text.

***

### ``Position:vector``
⠀⠀⠀⠀The position of this text object. The behavior of this is defined by the Dimension property.
### ``Dimension:string`` (must be '3D', '2D')
⠀⠀⠀⠀The dimension of this text object. 2D mode means that the Position property's X and Y components are used as the coordinates for the text. 3D mode means the text object will point towards a 3D position (again, based on the Position property).
### ``PositionRelativeToScreen:boolean``
⠀⠀⠀⠀Only works when using '2D' for the Dimension property. Means that the X and Y components of the Position property are treated as multipliers to ScrW() and ScrH(). Makes it easy to center two-dimensional text to the screen, for example.

***

### ``Horizontal:TEXT_ALIGN``
⠀⠀⠀⠀The X-coordinate alignment.

### ``Horizontal:TEXT_ALIGN``
⠀⠀⠀⠀The X-coordinate alignment.
