# Keyboard API

[![Doc Status](https://godoc.org/github.com/mum4k/termdash/keyboard?status.png)](https://godoc.org/github.com/mum4k/termdash/keyboard)

The [keyboard](https://godoc.org/github.com/mum4k/termdash/keyboard) package exposes types that represent keys on the keyboard.

This is a data-only package which provides types that are accepted by the infrastructure and widgets in multiple locations.

The public API surface of this package consists of the following:

## [keyboard.Key](https://godoc.org/github.com/mum4k/termdash/keyboard#Key)

The **keyboard.Key** type represents keys on the keyboard. The package provides predefined values for some of the keys which can be used directly, e.g:

```go
var key keyboard.Key
key = keyboard.KeyEnter
```

For all other keys like regular letters, the character that represents the letter can be directly assigned to the Key type.

```go
var key keyboard.Key
key = 'a'
```