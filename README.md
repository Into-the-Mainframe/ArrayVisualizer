# Array Visualizer

## Description

Array Visualizer is a lightweight JavaScript bar chart tool for displaying and updating numeric arrays in real time. It is designed for algorithm visualization, sorting demos, and any program that needs to update an array repeatedly and display the result instantly.

The visualizer can be controlled entirely through JavaScript methods. You can update the array, select an element, generate random arrays, hide all user controls, switch to compact chart-only mode, and customize titles, labels, bar sizes, spacing, and display options.

## Features

- Display a numeric array as a bar chart
- Update the array through JavaScript
- Select an element by clicking a bar
- Select an element by method call
- Generate random arrays
- Hide all user controls
- Use compact chart-only mode
- Customize title and subtitle
- Customize bar width, bar gap, and chart height
- Show or hide values, indexes, grid lines, and status text

## Basic Usage

All main methods are available through:

```js
ArrayVisualizer
```

Example:

```js
ArrayVisualizer.setArray([5, 12, 30, 8]);
ArrayVisualizer.selectElement(2);
```

There are also shortcut methods:

```js
setArray([5, 12, 30, 8]);
selectElement(2);
hideControls();
showControls();
```

## Array Methods

### Set the array

```js
ArrayVisualizer.setArray([10, 20, 30]);
```

### Get the current array

```js
const arr = ArrayVisualizer.getArray();
```

This returns a copy of the current array.

### Update one value

```js
ArrayVisualizer.updateValue(1, 99);
```

This changes the value at index `1` to `99`.

### Add a value

```js
ArrayVisualizer.pushValue(42);
```

This adds `42` to the end of the array.

### Remove a value by index

```js
ArrayVisualizer.removeAt(2);
```

This removes the element at index `2`.

### Clear the array

```js
ArrayVisualizer.clear();
```

This clears the whole array.

## Selection Methods

You can select a bar by clicking it.

You can also select an element by code:

```js
ArrayVisualizer.selectElement(3);
```

### Deselect

```js
ArrayVisualizer.deselect();
```

### Get selected index

```js
const index = ArrayVisualizer.getSelectedIndex();
```

This returns `-1` if nothing is selected.

### Get selected value

```js
const value = ArrayVisualizer.getSelectedValue();
```

This returns `null` if nothing is selected.

## Random Array

### Generate a random array using default settings

```js
ArrayVisualizer.randomize();
```

### Generate a random array with custom settings

```js
ArrayVisualizer.randomize(10, 1, 100);
```

Format:

```js
ArrayVisualizer.randomize(length, min, max);
```

This creates an array with `length` numbers, where each number is between `min` and `max`.

## Title and Subtitle

### Set title

```js
ArrayVisualizer.setTitle("Sorting Visualizer");
```

### Hide title

```js
ArrayVisualizer.hideTitle();
```

### Show title

```js
ArrayVisualizer.showTitle();
```

### Set subtitle

```js
ArrayVisualizer.setSubtitle("Bubble Sort - Current Pass");
```

### Hide subtitle

```js
ArrayVisualizer.hideSubtitle();
```

### Show subtitle

```js
ArrayVisualizer.showSubtitle();
```

## User Controls

### Hide controls

```js
ArrayVisualizer.hideControls();
```

This hides the input box and buttons.

### Show controls

```js
ArrayVisualizer.showControls();
```

This shows the input box and buttons again.

## Compact Mode

Compact mode hides everything except the chart.

```js
ArrayVisualizer.compactMode();
```

It hides:

- Title
- Subtitle
- Input box
- Buttons
- Array text
- Selected element text

### Return to normal mode

```js
ArrayVisualizer.normalMode();
```

## Configuration

You can configure the visualizer with one object:

```js
ArrayVisualizer.configure({
  title: "Merge Sort",
  subtitle: "Splitting Array",
  showTitle: true,
  showSubtitle: true,
  showControls: false,
  showArrayText: false,
  showSelectedText: false,
  showValues: true,
  showIndexes: true,
  showGrid: true,
  showAxisLine: true,
  compactMode: false,
  centerBars: true,
  chartHeight: 500,
  barWidth: 32,
  barGap: 8,
  allowNegative: false,
  randomLength: 20,
  minRandomValue: 1,
  maxRandomValue: 100
});
```

## Configuration Options

| Option | Type | Default | Description |
|---|---|---|---|
| `title` | string | `"Array Visualizer"` | Main title text |
| `subtitle` | string | `""` | Subtitle text |
| `showTitle` | boolean | `true` | Show or hide the main title |
| `showSubtitle` | boolean | `false` | Show or hide the subtitle |
| `showControls` | boolean | `true` | Show or hide input and buttons |
| `showArrayText` | boolean | `true` | Show or hide the array text |
| `showSelectedText` | boolean | `true` | Show or hide selected element text |
| `showValues` | boolean | `true` | Show or hide value labels above bars |
| `showIndexes` | boolean | `true` | Show or hide index labels below bars |
| `showGrid` | boolean | `true` | Show or hide chart grid lines |
| `showAxisLine` | boolean | `true` | Show or hide bottom axis line |
| `compactMode` | boolean | `false` | Use chart-only display mode |
| `centerBars` | boolean | `true` | Center the bars inside the chart |
| `chartHeight` | number | `420` | Chart height in pixels |
| `barWidth` | number | `38` | Width of each bar in pixels |
| `barGap` | number | `14` | Gap between bars in pixels |
| `maxBarHeightOffset` | number | `90` | Space reserved for labels and padding |
| `allowNegative` | boolean | `false` | Whether negative values are allowed |
| `minRandomValue` | number | `1` | Default minimum random value |
| `maxRandomValue` | number | `50` | Default maximum random value |
| `randomLength` | number | `8` | Default random array length |

## Common Presets

### Program-only mode

```js
ArrayVisualizer.configure({
  showControls: false,
  showArrayText: false,
  showSelectedText: false
});
```

### Chart-only compact mode

```js
ArrayVisualizer.compactMode();
```

### Smaller bars

```js
ArrayVisualizer.configure({
  barWidth: 20,
  barGap: 6
});
```

### Larger chart

```js
ArrayVisualizer.configure({
  chartHeight: 600
});
```

### Show a custom subtitle

```js
ArrayVisualizer.configure({
  subtitle: "Pivot selected",
  showSubtitle: true
});
```

## Sorting Visualization Example

```js
ArrayVisualizer.configure({
  title: "Bubble Sort",
  subtitle: "Running...",
  showSubtitle: true,
  showControls: false,
  showArrayText: false,
  showSelectedText: false
});

ArrayVisualizer.setArray([30, 10, 50, 20, 40]);
ArrayVisualizer.selectElement(2);
```

## External Code Example

```js
let arr = [8, 3, 12, 5, 20];

ArrayVisualizer.compactMode();
ArrayVisualizer.setArray(arr);

let index = 0;

setInterval(() => {
  ArrayVisualizer.selectElement(index);
  index = (index + 1) % arr.length;
}, 500);
```

## Available Methods

```js
ArrayVisualizer.configure(options)
ArrayVisualizer.resetOptions()

ArrayVisualizer.setArray(array)
ArrayVisualizer.getArray()
ArrayVisualizer.updateValue(index, value)
ArrayVisualizer.pushValue(value)
ArrayVisualizer.removeAt(index)
ArrayVisualizer.clear()

ArrayVisualizer.selectElement(index)
ArrayVisualizer.getSelectedIndex()
ArrayVisualizer.getSelectedValue()
ArrayVisualizer.deselect()

ArrayVisualizer.randomize(length, min, max)

ArrayVisualizer.setTitle(text)
ArrayVisualizer.setSubtitle(text)
ArrayVisualizer.hideTitle()
ArrayVisualizer.showTitle()
ArrayVisualizer.hideSubtitle()
ArrayVisualizer.showSubtitle()

ArrayVisualizer.hideControls()
ArrayVisualizer.showControls()

ArrayVisualizer.compactMode()
ArrayVisualizer.normalMode()

ArrayVisualizer.renderChart()
```

