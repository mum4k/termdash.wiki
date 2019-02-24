[![Doc Status](https://godoc.org/github.com/mum4k/termdash?status.png)](https://godoc.org/github.com/mum4k/termdash)
[![Build Status](https://travis-ci.org/mum4k/termdash.svg?branch=master)](https://travis-ci.org/mum4k/termdash)
[![Sourcegraph](https://sourcegraph.com/github.com/mum4k/termdash/-/badge.svg)](https://sourcegraph.com/github.com/mum4k/termdash?badge)
[![Coverage Status](https://coveralls.io/repos/github/mum4k/termdash/badge.svg?branch=master)](https://coveralls.io/github/mum4k/termdash?branch=master)
[![Go Report Card](https://goreportcard.com/badge/github.com/mum4k/termdash)](https://goreportcard.com/report/github.com/mum4k/termdash)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://github.com/mum4k/termdash/blob/master/LICENSE)
[![Mentioned in Awesome Go](https://awesome.re/mentioned-badge.svg)](https://github.com/avelino/awesome-go)

Welcome to **Termdash** - an open-source, cross-platform customizable terminal dashboard.

This wiki is the main source of documentation for **users** and **developers** working with or contributing to the Termdash project.

## Resources

- Introduction
- API Reference
- Release Notes
- Examples
- Tutorials
- Design documentation
- Widgets

## Getting started

Running the Termdash demo is the quickest way to start playing with Termdash. See the following paragraph for instruction on how to install Termdash and run the demo.

To explore more advanced use cases, refer to the Examples, the Tutorials and the API reference.

### Installing

To install Termdash, run the following command:

```
go get -u github.com/mum4k/termdash
```

Next try running the [termdashdemo.go](https://github.com/mum4k/termdash/blob/master/termdashdemo/termdashdemo.go) binary.

```
go run github.com/mum4k/termdash/termdashdemo/termdashdemo.go
```

## Supported Environments

Termdash is a higher level library that relies on libraries that expose a cell view of the terminal. Termdash currently uses [termbox-go](https://github.com/nsf/termbox-go). This means that Termdash supports all the environment that are supported by termbox-go.

### POSIX (Linux, FreeBSD, macOS, Solaris, etc.)

Most mainstream systems with well defined tty interface will work without any issues.

### Windows

Windows applications are supported, e.g. native command prompt or power shell. Unfortunately **mintty** and other **cygwin** style application aren't supported since termbox-go doesn't support them. See this [issue](https://github.com/nsf/termbox-go/issues/66) for details.

## Questions or need help?

See the [[Talk to us|Talk-to-us]] for different ways of getting in touch.