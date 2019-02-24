# Terminal API

[![Doc Status](https://godoc.org/github.com/mum4k/termdash/terminal/terminalapi?status.png)](https://godoc.org/github.com/mum4k/termdash/terminal/terminalapi)

The [terminalapi](https://github.com/mum4k/termdash/tree/master/terminal/terminalapi) package exposes types that are common to all terminal implementations.

The public API surface of this package consists of the following:

## [terminalapi.ColorMode](https://github.com/mum4k/termdash/blob/ffbf88caeddb1735dcf2a5f735eec80dc9cf9fe7/terminal/terminalapi/color_mode.go#L19-L20)

The **ColorMode** property specifies the amount of colors that can be displayed on a terminal and how are they addressed.

Refer to the following pages which provide a list of colors and their numbers:

- https://jonasjacek.github.io/colors/
- https://superuser.com/questions/783656/whats-the-deal-with-terminal-colors

### [terminalapi.ColorModeNormal](https://github.com/mum4k/termdash/blob/ffbf88caeddb1735dcf2a5f735eec80dc9cf9fe7/terminal/terminalapi/color_mode.go#L40-L42)

Terminals in this mode support the 8 **system** colors. Colors are defined in the [[Cell API|cell-api]].

### [terminalapi.ColorMode256](https://github.com/mum4k/termdash/blob/ffbf88caeddb1735dcf2a5f735eec80dc9cf9fe7/terminal/terminalapi/color_mode.go#L44-L49)

Terminals in this mode support the use of any of the 256 colors:
- [0-7]: the 8 "system" colors accessible in ColorModeNormal.
- [8-15]: the 8 "bright system" colors.
- [16-231]: the 216 different terminal colors.
- [232-255]: the 24 different shades of grey.

### [terminalapi.ColorMode216](https://github.com/mum4k/termdash/blob/ffbf88caeddb1735dcf2a5f735eec80dc9cf9fe7/terminal/terminalapi/color_mode.go#L51-L54)

Terminals in this mode only support the third range of **ColorMode256**, i.e. the 216 different terminal colors. This mode allows the user to specify these colors starting at zero rather than 16.

### [terminalapi.ColorModeGrayscale](https://github.com/mum4k/termdash/blob/ffbf88caeddb1735dcf2a5f735eec80dc9cf9fe7/terminal/terminalapi/color_mode.go#L56-L59)

Terminals in this mode only support the fourth range of **ColorMode256**, i.e. the 24 different shades of grey. This mode allows the user to specify these colors starting at zero rather than 232.

## [terminalapi.Event](https://github.com/mum4k/termdash/blob/ffbf88caeddb1735dcf2a5f735eec80dc9cf9fe7/terminal/terminalapi/event.go#L28-L31)

This interface represents an input terminal event, which can be one of the following events:

- A keyboard event.
- A mouse event.
- A terminal resize event.
- An error that occurs at the terminal layer or during event processing.
