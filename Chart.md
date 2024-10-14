## Usage Example

Here’s an example of how to use `Chart.py` to create different types of charts for visualizing data:

```python
# EXAMPLE PROGRAM
import Chart as ct
import FrequencyTable as ft
import pandas as pd
import tabulate as tabulate

# Raw Data
dataset = [
    12.5, 12.5, 12.1, 12.6, 12.7, 12.5, 43.2, 43.2, 43.2, 43.5,
    34.2, 34.1, 34.3, 34.2, 34.0, 34.5, 56.7, 56.8, 56.5, 56.6,
    56.9, 57.0, 67.9, 67.8, 67.5, 67.6, 67.7, 78.4, 78.1, 78.3,
    78.2, 78.9, 78.8, 89.0, 89.1, 89.2, 90.5, 91.2, 90.3, 90.0,
    98.3, 98.1, 98.0, 99.5, 99.4, 99.6, 99.1, 99.2, 99.3, 99.0
]

# Initialize the chart object with common properties
chart = ct.Chart(title="Dataset Box Diagram", xlabel="Data", ylabel="Value")

# Prepare a box diagram
chart.box(dataset)

# Display the prepared chart
chart.show()

# Example for pie chart
data = ft.FrequencyTable(dataset)
data.PopulateGrouped()  # Grouped Data
chart = ct.Chart(title="Grouped Frequency Pie Chart")
chart.pie(data.grouped.frequency, labels=data.grouped.ranges)
chart.show()
```

This script shows how to create different types of charts (box and pie charts) for visualizing datasets, utilizing the data processed in the frequency table.

---

## Function Documentation

### Chart Class

#### `__init__(title="", xlabel="", ylabel="", style="default")`
- **Input**: 
  - `title` - The title of the chart (default: an empty string).
  - `xlabel` - The label for the x-axis (default: an empty string).
  - `ylabel` - The label for the y-axis (default: an empty string).
  - `style` - The style of the chart using matplotlib styles (default: "default").
- **Output**: Initializes a chart object with the specified properties.

#### `box(data)`
- **Input**: 
  - `data` - A list or array of numerical values for plotting a box diagram.
- **Function**: Creates a box plot to display the distribution and spread of the dataset.

#### `pie(data, labels=None)`
- **Input**:
  - `data` - The data to be visualized in the pie chart.
  - `labels` - An optional list of labels for the pie chart sections (default: None).
- **Function**: Creates a pie chart to represent the proportions of the given data.

#### `bar(x, y)`
- **Input**:
  - `x` - The data for the x-axis (categories).
  - `y` - The data for the y-axis (values).
- **Function**: Creates a bar chart for comparing different categories.

#### `line(x, y)`
- **Input**:
  - `x` - The data for the x-axis (categories or time points).
  - `y` - The data for the y-axis (values).
- **Function**: Plots a line chart, suitable for showing trends over time.

#### `scatter(x, y)`
- **Input**:
  - `x` - The data for the x-axis.
  - `y` - The data for the y-axis.
- **Function**: Generates a scatter plot, useful for visualizing the relationship between two datasets.

#### `hist(data, bins=10)`
- **Input**:
  - `data` - The dataset for the histogram.
  - `bins` - The number of bins (default: 10).
- **Function**: Creates a histogram to show the frequency distribution of a dataset.

#### `show()`
- **Function**: Displays the current chart. Must be called after configuring the chart.

---

## Additional Variables

### Chart Properties

The `Chart` class allows you to set the following properties:
- **title**: The chart's title.
- **xlabel**: The label for the x-axis.
- **ylabel**: The label for the y-axis.
- **style**: The chart's style, allowing for customization using matplotlib's built-in styles.

---

## Notes

- The `Chart` class is versatile and can generate various types of charts to meet different data visualization needs.
- Ensure that the data format matches the chart type requirements (e.g., for pie charts, `data` should be proportions or counts).