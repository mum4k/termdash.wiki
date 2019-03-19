[![Doc Status](https://godoc.org/github.com/mum4k/termdash/widgets/barchart?status.png)](https://godoc.org/github.com/mum4k/termdash/widgets/barchart)

The [barchart](https://godoc.org/github.com/mum4k/termdash/widgets/barchart) package implements a widget that draws multiple bars displaying values and their relative ratios.

Run the [barchartdemo](https://github.com/mum4k/termdash/blob/master/widgets/barchart/barchartdemo/barchartdemo.go) to see the widget in action by executing the following command:

```go
go run github.com/mum4k/termdash/widgets/barchart/barchartdemo/barchartdemo.go
```

A barchart looks like this:

[<img src="https://github.com/mum4k/termdash/blob/master/doc/images/barchartdemo.gif" alt="barchartdemo" type="image/gif" width="500px">](https://github.com/mum4k/termdash/blob/master/widgets/barchart/barchartdemo/barchartdemo.go)

## [barchart.New](https://godoc.org/github.com/mum4k/termdash/widgets/barchart#New)

The **barchart.New** function creates a new barchart instance that can be placed into a [[container|container-api]] according to the desired layout.

## [BarChart.Values](https://godoc.org/github.com/mum4k/termdash/widgets/barchart#BarChart.Values)

The **BarChart.Values** method is used to provide the values that will be displayed as bars. Each value ends up in its own bar. Consecutive calls to **BarChart.Values** overwrite values provided previously.

The argument **max** specifies a value that is considered as the maximum (or a 100%) when deciding how tall the bars will be.

The following code displays five bars with values 1 through 5 and the relative maximum of 10:

```go
func main() {
    t, err := termbox.New()
    if err != nil {
        panic(err)
    }
    defer t.Close()

    ctx, cancel := context.WithCancel(context.Background())
    bc, err := barchart.New()
    if err != nil {
        panic(err)
    }

    c, err := container.New(
        t,
        container.Border(linestyle.Light),
        container.BorderTitle("PRESS Q TO QUIT"),
        container.PlaceWidget(bc),
    )
    if err != nil {
        panic(err)
    }

    values := []int{1, 2, 3, 4, 5}
    max := 10
    if err := bc.Values(values, max); err != nil {
        panic(err)
    }

    quitter := func(k *terminalapi.Keyboard) {
        if k.Key == 'q' || k.Key == 'Q' {
            cancel()
        }
    }

    if err := termdash.Run(ctx, t, c, termdash.KeyboardSubscriber(quitter)); err != nil {
        panic(err)
    }
}
```

Which results in the following barchart:

[[/images/barchart-api/five_values.png|five_values]]

## [BarChart.ValueCapacity](https://godoc.org/github.com/mum4k/termdash/widgets/barchart#BarChart.ValueCapacity)

The **BarChart.ValueCapacity** method returns the number of values that can fit the canvas currently available to the widget. This can be useful when the developer desires to completely fill the barchart with values.

Refer to the the [barchartdemo](https://github.com/mum4k/termdash/blob/master/widgets/barchart/barchartdemo/barchartdemo.go) which demonstrates the usage of this method. Observe how new bars appear or disappear as you resize the terminal window that contains the barchart.

## [barchart.Option](https://godoc.org/github.com/mum4k/termdash/widgets/barchart#Option)

Both the **barchart.New** function and the **BarChart.Values** method accept options that change how the barchart behaves and looks. This section documents the individual options and their behavior.

### [barchart.BarColors](https://godoc.org/github.com/mum4k/termdash/widgets/barchart#BarColors)

The **barchart.BarColors** option is used to set colors of the individual bars.

The following option would configure the first bar to be green and the second to be yellow. This is a partial code snippet, refer to the **barchart.New** section above for the complete code.

```go
    // snip.
    bc.Values(values, max,
      barchart.BarColors([]cell.Color{
          cell.ColorGreen,
	  cell.ColorYellow,
      }),
    )
    // snip.
```

Refer to the the [barchartdemo](https://github.com/mum4k/termdash/blob/master/widgets/barchart/barchartdemo/barchartdemo.go) which demonstrates the usage of this option.

### [barchart.BarGap](https://godoc.org/github.com/mum4k/termdash/widgets/barchart#BarGap)

The **barchart.BarGap** option sets the widths of spacing between the bars to the provided number of terminal cells.

The following option would configure the bar gap to two cells. This is a partial code snippet, refer to the **barchart.New** section above for the complete code.

```go
    // snip.
    bc.Values(values, max, barchart.BarGap(2))
    // snip.
```

Which results in the following barchart:

[[/images/barchart-api/bar_gap.png|bar_gap]]

## Keyboard input

The barchart widget doesn't support keyboard input.

## Mouse input

The barchart widget doesn't support mouse input.
