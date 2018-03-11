# 1 Overview
The package graphics.py is a simple object oriented graphics library designed to make it easy for novice programmers to experiment with graphics.  It was written by John Zelle for use with the book "Python Programming: An Introduction to Computer Science" (Franklin, Beedle & Associates).  Here you will find our most recent version of the library.  This wiki is to serve as a reference to the functionality provided in the library.  See the comments in the file for installation instructions.

There are two kinds of objects in the library.  The **GraphWin** class implements a window where drawings can be done, and various graphics objects are provided that can be drawn into a **GraphWin**.  As a simple example, here is a complete program to draw a circle of radius 10 centered in a 100x100 window:

    from graphics import *

    def main():
      win = GraphWin("MyCircle", 100, 100)
      c = Circle(Point(50, 50), 10)
      c.draw(win)
      win.getMouse() #pauses for mouse click
      win.close()

    main()


**GraphWin** objects support coordinate transformations through the **setCoords** method and input via mouse or keyboard.  The library provides the following graphical objects: Point, Line, Circle, Oval, Rectangle, Rounded Rectangle (added 3/2018), Arc (added 3/2018), Polygon, Text, Entry, Images.  Various attributes of graphical object can be set as well as various functionality, including movement.

