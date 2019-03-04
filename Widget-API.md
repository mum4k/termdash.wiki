[![Doc Status](https://godoc.org/github.com/mum4k/termdash/widgetapi?status.png)](https://godoc.org/github.com/mum4k/termdash/widgetapi)

The [widgetapi](https://godoc.org/github.com/mum4k/termdash/widgetapi) package exposes an interface that is implemented by all Termdash widgets. This package allows developers to create their own widgets outside of the Termdash repository.

This documentation introduces the Widget's API and the surrounding types. See also the [developing a new widget](https://github.com/mum4k/termdash/blob/master/doc/widget_development.md) document for more details on widget development.

## [widgetapi.Widget](https://godoc.org/github.com/mum4k/termdash/widgetapi#Widget)

The **widgetapi.Widget** is the interface implemented by all widgets. The infrastructure calls the **widgetapi.Draw** method on every screen redraw. See the [[Termdash API|termdash-api]] for details about screen redraw. Each call to the **widgetapi.Draw** method os preceded by a call to the **widgetapi.Options** method. This is how the infrastructure asks the widget for its preferences regarding canvas size and events. The **widgetapi.Keyboard** and **widgetapi.Mouse** methods are how the infrastructure delivers keyboard and mouse events to the widget. 
