# Python - Exceptions

try/except practice. The "safe_" functions all follow the same idea: do the
thing, and if it blows up, handle it instead of crashing.

- `0-safe_print_list.py` — prints up to x elements of a list, returns how many it actually printed
- `1-safe_print_integer.py` — prints a value as an integer, returns False if it wasn't one
- `2-safe_print_list_integers.py` — prints only the integers among the first x elements
- `3-safe_print_division.py` — divides two numbers, prints the result in a `finally` block
- `4-list_division.py` — divides two lists element by element, catching each error type
  (division by zero, wrong types, index out of range) with its own message
- `5-raise_exception.py` — raises a TypeError on purpose
- `6-raise_exception_msg.py` — raises a NameError with a custom message
