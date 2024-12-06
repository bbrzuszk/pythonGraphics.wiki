The module provides the following classes of drawable objects: Points, Lines, Circles, Oval, Rectangles, RoundedRectangle, Polygon, and Text.  All objects are initially created unfilled with a black outline.  All graphics objects support the following generic set of methods (and actions will generate immediately given the autoflush attribute of the window is true): 

* setFill(color): Sets the interior of the object to the given color

    Example: `someObj.setFill("red")`

* getFill(): Returns the interior color of the given object

    Example: `color = someObj.getFill()`

* setActiveFill(color): Sets the interior of the object to the given color when the mouse is over the given object.  When mouse is not hovering it will revert back to color defined in setFill

    Example: `someObj.setActiveFill("blue")`

* getActiveFill(): Returns the active fill color of the given object

    Example: `color = someObj.getActiveFill()`

* setOutline(color): Sets the outline of the object to the given color.

    Example: `someObj.setOutline("yellow")`

* getOutline(): Returns the outline color of the given object

    Example: `color = someObj.getOutline()`

* setWidth(pixels): Sets the width of the outline of the object to the desired number of pixels. (does not work for Point)

    Example: `someObj.setWidth(4)`

* getWidth(): Returns the width of the outline of the given object

    Example: `width= someObj.getWidth()`

* draw(aGraphWin): Draws the object into the given GraphWin and returns the drawn object.  

    Example: `someObj.draw(window)`

* undraw(): Undraws the object form a graphics window.   If the object is not currently drawn, no action is taken
 
    Example: `someObj.undraw()`

* move(dx, dy): Moves the object dx units in the _x_ direction and dy units in the _y_ direction.  If the object is currently drawn, the image is adjusted to the new position

    Example: `someObj.move(2,3)`

* clone(): Returns a duplicate of the object.  Clones are always created in an undrawn state.  Other than that, they are identical to the cloned object

    Example: `objectCopy = someObj.clone()`