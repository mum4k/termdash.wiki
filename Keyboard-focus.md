[![Doc Status](https://godoc.org/github.com/mum4k/termdash/container?status.png)](https://godoc.org/github.com/mum4k/termdash/container)

Containers track keyboard focus. By default, any keyboard events are only delivered to the widget in the focused container. The user changes the focused container by clicking on any area within the container. If the focused container has a border, its color will change according to the value of the [container.FocusedColor](https://godoc.org/github.com/mum4k/termdash/container#FocusedColor) option.

Note that widgets can also register for global keyboard events, see the [[Widget API|widget-api]] for more details.

The following diagram shows two containers, the right container has the keyboard focus so its border is highlighted. Refer to [[Container style|container-style]] for details about border styles and options that customize the colors.

[[/images/container-api/border_styles.png|border_styles]]