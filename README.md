# PyRewind

A time-travel debugger for Python. Run a program once while PyRewind records every line, call and assignment, then step backwards, reverse-continue to a breakpoint, and ask questions like "when did this variable become None?". A web page shows the source with a timeline slider: drag it back and the current line and the variables rewind with it.

## Goals

- Recording with sys.monitoring (Python 3.12+), at most 10x slower than a normal run
- Reverse step, reverse continue and history queries
- A compact trace format: a 10-million-line trace loads in under 5 seconds
- The rewound state matches the forward run at every step, checked on a corpus of test programs
- A Debug Adapter Protocol server

## Stack

Python 3.12 (standard library), pytest and a small web front end.

## Status

Early design, no release yet.

## License

MIT
