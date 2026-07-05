# Python - Classes

First OOP project. One Square class, rebuilt seven times, each version adding
a little more:

- `0-square.py` — an empty Square class, just to have one
- `1-square.py` — stores the size as a private attribute
- `2-square.py` — validates the size (must be an int, must be >= 0)
- `3-square.py` — adds an `area()` method
- `4-square.py` — turns size into a property with a getter and setter
- `5-square.py` — adds `my_print()`, which draws the square with `#` characters
- `6-square.py` — adds a `position` tuple so the printed square can be offset
  with spaces and newlines

The point of the progression is going from "class as a bag of data" to
properties, validation, and instances that actually do something.
