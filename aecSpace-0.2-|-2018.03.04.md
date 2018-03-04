This revision adds functions to derive major and minor axes of the aecSpace bounding box mostly to provide ease of using the new aecSpace.mirror() function. Also added were functions in aecSpacer to deploy spaces in horizontal "columns" along the Y-axis and "rows" along the X-axis.

An important breaking change is renaming aecSpace.__perimeter to aecSpace.__boundary, with corresponding changes to the accessor functions. This is annoying to anyone who's trying to use this toolkit, but there was a naming redundancy with an internal sympy function and I could foresee future confusion on what was going on in the source code.

A possible breaking change is that the aecSpace.getCentroid3D() function now returns the 2D centroid at a Y coordinate halfway between the aecSpace.__level and the aecSpace.__height. Similarly, the 3D axis functions return their endpoints at the same Y coordinate.

Two more possible breaking changes:
* aecSpacer.stacker() renamed to aecSpacer.stack()
* aecSpacer.wrapper() renamed to aecSpacer.wrap()
...mostly to remain consistent with a function naming convention used in aecSpace where functions like aecSpace.move() and aecSpace.mirror() are named as imperatives.

This revision fixes numerous function summary typos and a bug in aecSpace.setColor() that cause the function to fail to properly set the default random color.

Add aecSpaceMirrorExample.py as a very simple example of using the aecSpace.mirror() function. I'll elaborate this to show to use a couple of options.

I'm using docX to generate the html docs. Please let me know if this is annoying and what the better option might be.
