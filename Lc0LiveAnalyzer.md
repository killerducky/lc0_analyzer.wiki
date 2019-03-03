[lc0_live_analyzer.py](https://github.com/killerducky/lc0_analyzer/blob/extras/lc0_live_analyzer.py)

Usage: See `lc0_live_analyzer.py --help` for instructions.

This is a UCI shim that you can set to be your engine in a chess GUI (Arena, cutechess, etc). It only works with Leelafish for now, next release of lc0 will support it also. It passes UCI commands between the GUI and the lc0 engine, but it also parses the info lines and charts them live.

![Screenshot](https://github.com/killerducky/lc0_analyzer/blob/extras/lc0_live_analyzer.png)