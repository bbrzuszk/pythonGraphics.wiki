A **GraphWin** object represents a window on the screen where graphical images may be drawn.  A program may define any number of **GraphWin**s a **GraphWin** understands the following methods:
***
**Constructor**
* GraphWin(title, width, height): Constructs a new graphics window for drawing on the screen.  The parameters are optional, the default size is 200x200
***
**GraphWin Specific Methods**
    Example: `win = GraphWin("Title", 600, 400)`
* plot(x, y, color): Draws the pixel at _(x,y)_ in the window. Color is optional; black is the default.

    Example: `win.plot(35, 40, "red")`

* plotPixel(x, y, color): Draws the pixel at the "raw" position _(x,y)_, ignoring any coordinate transformations set up by **setCoords**

    Example: `win.plotPixel(35, 40, "green")`

* setBackground(color): Sets the window background to the given color.  the default background color depends on your system.

    Example: `win.setBackground("white")`

* close(): Closes the on-screen window

    Example: `win.close()`

* setCoords(xll, yll, xur, yur): Sets the coordinate system of the window. the lower-left corner is _(xll, yll)_ and the upper-right corner is _(xur, yur)_.  Currently drawn objects are redrawn and subsequent drawing is done with respect to the new coordinate system (except for plotPixel)

    Example: `win.setCoords(-200,200, 200, 200)`
## Keyboard and Mouse Controls
* getMouse(): Pauses for the user to left-click a mouse button in the window and return where the mouse was left-clicked as a **Point** object
 
    Example: `clickPoint = win.getMouse()`

* checkMouse(): Similar to **getMouse()**, but does not pause for a user left-click.  Returns the last point where the mouse was left-clicked or **None** if the window has not been left-clicked since the previous call to **checkMouse** or **getMouse**.  this is particularly useful for controlling animation loops.

    Example: `clickPoint = win.checkMouse()`
    _Note: clickPoint may be None_

* getMouseRight(): Pauses for the user to right-click a mouse button in the window and return where the mouse was right-clicked as a **Point** object

    Example: `clickPoint = win.getMouseRight()`

* checkMouseRight(): Similar to **getMouseRight()**, but does not pause for a user right-click.  Returns the last point where the mouse was right-clicked or **None** if the window has not been right-clicked since the previous call to **checkMouseRight** or **getMouseRight**.  this is particularly useful for controlling animation loops.

    Example: `clickPoint = win.checkMouseRight()`
    _Note: clickPoint may be None_

* getKey(): Pauses for the user to type a key on the keyboard and returns a string representing the key that was pressed. 
    
    Example: `keyString = win.getKey()`

* checkKey(): Similar to **getKey**, but does not pause for the user to press a key.  Returns the last key that was pressed of "" if no key was pressed since the previous call to **checkKey** or **getKey**.  This is particularly useful for controlling simple animation loops
    
    Example: `keyString = win.checkKey()` _Note: keyString may be the empty string_

* checkKeys(): Similar to check key but allows for up to 6 simultaneous key presses to be registered.  Returns a set of Strings that represents the keys that are currently being pressed, If no keys are being pressed since the last call to checkKeys then an empty set is returned - _Addition by DJ Carroll 2/2018_ @dcarroll242

    Example: `keyStrings = win.checkKeys()` _Note: keyStrings may be an empty set_

* getCurrentMouseLocation(): The GraphWin method getCurrentMouseLocation will return a point that represents the current location of the mouse pointer in the Graphics Window.  If the mouse rolls off the screen it will continue to return the last location it was in the window.  If the mouse has not been in the window since the program began it will return a Point at location (0, 0)  - _Addition by DJ Carroll 4/2018_ @dcarroll242


    Example: `mousePointerLocation = win.getCurrentMouseLocation()` _Note: mousePointerLocation is a Point object. You can use all methods and attributes of a point upon it_

## Mouse Attributes
* mousePressed and mouseRtPressed: The mousePressed attribute is True when the left mouse button is pressed and False when it is not pressed. The mouseRtPressed attribute is True when the right mouse button is pressed and False when it is not pressed.

     Example: `Example: win.mousePressed`