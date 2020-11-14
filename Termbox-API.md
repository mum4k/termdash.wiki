[![Doc Status](https://godoc.org/github.com/mum4k/termdash/terminal/termbox?status.png)](https://godoc.org/github.com/mum4k/termdash/terminal/termbox)

The [termbox](https://godoc.org/github.com/mum4k/termdash/terminal/termbox) package implements the [[Terminal API|terminal-api]] using the [termbox-go](https://github.com/nsf/termbox-go). Termbox provides cell based access to the terminal.

Prefer to use [[Tcell API|tcell-api]] instead, nsf/termbox-go is no longer maintained.

The public API surface of this package consists of the following:

## [termbox.New](https://godoc.org/github.com/mum4k/termdash/terminal/termbox#New)

Users of Termdash need to provide [[Termdash API|termdash-api]] with a terminal instance. Termbox is one of the valid options. Use the **New** function to create a Terminal instance.

```go
tb, err := termbox.New()
if err != nil {
  return fmt.Errorf("termbox.New => %v", err)
}
```

## [termbox.Option](https://godoc.org/github.com/mum4k/termdash/terminal/termbox#Option)

This interface is used to provide optional arguments to **New**.

### [termbox.ColorMode](https://godoc.org/github.com/mum4k/termdash/terminal/termbox#ColorMode)

Used to set the color mode in which the terminal will be initialised. The available color modes are documented in the [[Terminal API|terminal-api]]. The following example sets the color mode to grayscale. Note that when no options are provided, Termbox is initialised in a color mode that supports all 256 terminal colors. Refer to the [[Cell API|cell-api]] for an explanation of terminal colors. 

```go
tb, err := termbox.New(termbox.ColorMode(terminalapi.ColorModeGrayscale))
if err != nil {
  return fmt.Errorf("termbox.New => %v", err)
}
```

## [termbox.Close](https://godoc.org/github.com/mum4k/termdash/terminal/termbox#Terminal.Close)

This function should be used to close the terminal and return it to a sane state once the Termbox instance isn't needed anymore. A good practice is to defer the call right after Termbox instance is created:

```go
tb, err := termbox.New()
if err != nil {
  return fmt.Errorf("termbox.New => %v", err)
}
defer tb.Close()
```
