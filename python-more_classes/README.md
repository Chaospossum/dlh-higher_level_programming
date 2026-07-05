# Python - More Classes

Round two of OOP, this time with a Rectangle. Same build-it-up-step-by-step
format as python-classes, but it goes further into dunder methods and
class-level attributes.

- `0-rectangle.py` — empty Rectangle class
- `1-rectangle.py` — width and height as validated properties
- `2-rectangle.py` — adds `area()` and `perimeter()`
- `3-rectangle.py` — `__str__` so printing a rectangle draws it with `#`
- `4-rectangle.py` — `__repr__` so `eval(repr(r))` can recreate the rectangle
- `5-rectangle.py` — `__del__` prints a goodbye message when an instance is deleted
- `6-rectangle.py` — `number_of_instances` class attribute that tracks live instances
- `7-rectangle.py` — `print_symbol` class attribute so you can draw with any character
- `8-rectangle.py` — `bigger_or_equal()` static method comparing two rectangles by area
- `9-rectangle.py` — `square()` classmethod, a factory that returns a square rectangle
