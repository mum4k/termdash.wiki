# Mouse API

[![Doc Status](https://godoc.org/github.com/mum4k/termdash/mouse?status.png)](https://godoc.org/github.com/mum4k/termdash/mouse)

The [mouse](https://godoc.org/github.com/mum4k/termdash/mouse) package exposes types that represent mouse buttons.

This is a data-only package which provides types that are accepted by the infrastructure and widgets in multiple locations.

The public API surface of this package consists of the following:

## [mouse.Button](https://godoc.org/github.com/mum4k/termdash/mouse#Button)

The **mouse.Button** type represents mouse buttons. The package provides predefined values for the recognised mouse buttons.

```go
var button mouse.Button
button = mouse.ButtonLeft
```