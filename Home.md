Welcome to **Termdash** - an open-source, cross-platform customizable terminal dashboard.

[[https://github.com/mum4k/termdash/blob/master/doc/images/termdashdemo_0_9_0.gif|termdashdemo]]

This wiki is the main source of documentation for **users** and **developers** working with or contributing to the Termdash project.

## Resources

- [[Introduction|introduction]]
- [Release Notes](https://github.com/mum4k/termdash/blob/master/CHANGELOG.md)
- [[API Documentation|api-documentation]]
- [High-level design](https://github.com/mum4k/termdash/tree/master/doc/hld.md)
- [Developing a new widget](https://github.com/mum4k/termdash/blob/master/doc/widget_development.md)

## Getting started

Running the Termdash demo is the quickest way to start playing with Termdash. See the following paragraph for instruction on how to install Termdash and run the demo.

To explore more advanced use cases, refer to the Examples, the Tutorials and the API reference.

### Installing

To install Termdash, run the following command:

```go
go get -u github.com/mum4k/termdash
cd github.com/mum4k/termdash
```

Next try running the [termdashdemo.go](https://github.com/mum4k/termdash/blob/master/termdashdemo/termdashdemo.go) binary.

```go
go run termdashdemo/termdashdemo.go
```

## Supported Environments

Termdash is a higher level library that relies on libraries that expose a cell view of the terminal. Termdash currently uses [tcell](https://github.com/gdamore/tcell). This means that Termdash supports all the environment that are supported by `tcell`.

### POSIX (Linux, FreeBSD, macOS, Solaris, etc.)

Most mainstream systems with well defined tty interface will work without any issues.

### Windows

Windows applications are supported, e.g. native command prompt or power shell. Unfortunately **mintty** and other **cygwin** style application aren't supported since `tcell` doesn't support them.

## Similar projects in Go

- [clui](https://github.com/VladimirMarkelov/clui)
- [gocui](https://github.com/jroimartin/gocui)
- [gowid](https://github.com/gcla/gowid)
- [termui](https://github.com/gizak/termui)
- [tui-go](https://github.com/marcusolsson/tui-go)
- [tview](https://github.com/rivo/tview)

## Projects using Termdash

- [datadash](https://github.com/keithknott26/datadash): Visualize streaming or tabular data inside the terminal.
- [grafterm](https://github.com/slok/grafterm): Metrics dashboards visualization on the terminal.
- [perfstat](https://github.com/flaviostutz/perfstat): Analyze and show tips about possible bottlenecks in Linux systems.
- [gex](https://github.com/Tosch110/gex): Cosmos SDK explorer in-terminal.
- [ali](https://github.com/nakabonne/ali): ALI HTTP load testing tool with realtime analysis.

## Questions or need help?

See the [[Talk to us|Talk-to-us]] for different ways of getting in touch.
