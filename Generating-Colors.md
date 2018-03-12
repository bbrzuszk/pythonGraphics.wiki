Colors are indicated by strings.  Most normal colors such as "red", "purple", and "green", etc. should be available.  Many colors com in various shades, such as "red1", "red2"..., whch are increasingly darker shades of red.  For a full list, look up [X11 color names on the web](https://www.w3schools.com/colors/colors_x11.asp).

The graphics module also provides a function for mixing your own colors numerically.  the function **color_rgb(red, green, blue)** will return a string representing a color that is a mixture of the intensities of red, green, and blue specified.  These should be integers in the range of 0 - 255.  Thus **color_rgb(255, 0, 0)** is a bright red.

Example: `aCircle.setFill(color_rgb(130, 0, 130))`