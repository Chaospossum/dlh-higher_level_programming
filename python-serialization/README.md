# Python - Serialization

One task per format: the same "save it, load it back" idea done four ways.

- `task_00_basic_serialization.py` — dict → JSON file and back
- `task_01_pickle.py` — a `CustomObject` class that pickles and unpickles itself
  (returns None instead of crashing if the file is missing or corrupted)
- `task_02_csv.py` — reads a CSV with `csv.DictReader` and writes it out as `data.json`
- `task_03_xml.py` — dict → XML with `xml.etree.ElementTree`, and back to a dict

Unlike the older projects these use `#!/usr/bin/env python3` and named task
files instead of numbered ones — that's just how this project was specced.
