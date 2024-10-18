## Usage Example

This example demonstrates how to use the **Pythistic** library to create frequency tables and calculate basic statistics.

### Example Program

```python
import FrequencyTable as ft
import pandas as pd
import tabulate as tabulate

# Raw Data
dataset = (1, 1, 1, 4, 6, 7, 3, 6, 7, 1, 2, 2, 5, 3, 1, 8, 3, 2)

# Initiate Object From The Raw Data
data = ft.FrequencyTable(dataset)

# Processing Raw Data to Frequency Grouped Frequency Table
data.populate_grouped()  # Grouped Data
data.populate_simple()    # Simple Data

# Transform The Data To A Frequency Table
# Initiating The Data Using Pandas

# Grouped Populated Data
dfg = pd.DataFrame({
    "Class Interval": data.grouped.ranges,
    "Class Limit": data.grouped.limit,
    "Frequency": data.grouped.frequency,
    "Midpoint": data.grouped.midpoint,
    "C <": data.grouped.bottom_limit,
    "CF <": data.grouped.bottom_cumulative_frequency,
    "C >": data.grouped.top_limit,
    "CF >": data.grouped.top_cumulative_frequency,
    "Relative Frequency": data.grouped.percentage_relative_frequency
})

# Simple Populated Data
dfs = pd.DataFrame({
    "Class": data.simple.classval,
    "Frequency": data.simple.frequency,
    "C <": data.simple.bottom_limit,
    "CF <": data.simple.bottom_cumulative_frequency,
    "C >": data.simple.top_limit,
    "CF >": data.simple.top_cumulative_frequency,
    "Relative Frequency": data.simple.percentage_relative_frequency
})

# Converting Pandas Data Into Tabulate
tablesimple = tabulate.tabulate(dfs, headers='keys', tablefmt='pipe')
tablegrouped = tabulate.tabulate(dfg, headers='keys', tablefmt='pipe')

# Print Output Data
print(tablesimple)
print()
print(tablegrouped)
```

This script generates both grouped and simple frequency tables and displays the data in a clean format using the **tabulate** library.

## Function Documentation

### FrequencyTable Class

#### `__init__(dataset)`

- **Input**: 
  - `dataset`: A sorted list or array of numerical data.
- **Output**: Initializes attributes such as mean, median, variance, standard deviation, skewness, and kurtosis from the dataset. Raises a `ValueError` if the dataset contains mixed data types.

#### `calculate_statistics()`

- **Function**: Calculates descriptive statistics (mean, median, variance, standard deviation, skewness, kurtosis) for the dataset.

#### `calculate_classes()`

- **Function**: Determines the number of classes, class intervals, and limits for the frequency table.

#### `roundy(x, base=5)`

- **Input**: 
  - `x`: The value to be rounded.
  - `base`: The base for rounding (default is 5).
- **Output**: Returns the rounded value.

#### `reset()`

- **Function**: Clears all internal attributes related to frequency tables.

#### `find_frequency(bot, top)`

- **Input**:
  - `bot`: The lower limit of the range.
  - `top`: The upper limit of the range.
- **Output**: Returns the frequency count of values within the specified range in the dataset.

#### `populate_grouped()`

- **Function**: Populates the grouped frequency table by organizing the data into classes and ranges. Calculates frequencies, cumulative frequencies, and relative frequencies for each class.

#### `populate_simple()`

- **Function**: Populates the simple frequency table without grouping the data into classes. Calculates frequencies and cumulative frequencies for unique values in the dataset.

### ProcessedData Class

#### `__init__(data, bot, top, bot_L, top_L, F, R, L, M, bot_CF, top_CF, RF, mode)`

- **Input**:
  - `data`: Class values for the frequency table.
  - `bot`: Bottom limits of the classes.
  - `top`: Top limits of the classes.
  - `bot_L`: Bottom limits for the simple frequency table.
  - `top_L`: Top limits for the simple frequency table.
  - `F`: Frequency counts.
  - `R`: Ranges for grouped data.
  - `L`: Limits for grouped data.
  - `M`: Midpoints for grouped data.
  - `bot_CF`: Bottom cumulative frequencies.
  - `top_CF`: Top cumulative frequencies.
  - `RF`: Relative frequencies.
  - `mode`: Mode of the dataset.

### StatisticalCalculations Class

#### `mean(dataset)`

- **Input**: 
  - `dataset`: A list or array of numerical data.
- **Output**: Returns the mean of the dataset.

#### `variance(dataset, mean)`

- **Input**: 
  - `dataset`: A list or array of numerical data.
  - `mean`: The mean of the dataset.
- **Output**: Returns the variance of the dataset.

#### `standard_deviation(variance)`

- **Input**: 
  - `variance`: The variance of the dataset.
- **Output**: Returns the standard deviation.

#### `skewness(dataset, mean, deviation)`

- **Input**: 
  - `dataset`: A list or array of numerical data.
  - `mean`: The mean of the dataset.
  - `deviation`: The standard deviation of the dataset.
- **Output**: Returns the skewness of the dataset.

#### `kurtosis(dataset, mean, deviation)`

- **Input**: 
  - `dataset`: A list or array of numerical data.
  - `mean`: The mean of the dataset.
  - `deviation`: The standard deviation of the dataset.
- **Output**: Returns the kurtosis of the dataset.

#### `median(dataset)`

- **Input**: 
  - `dataset`: A list or array of numerical data.
- **Output**: Returns the median of the dataset.

## Descriptive Statistics Variables

**Pythistic** automatically calculates the following descriptive statistics:

- **Mean**: The average value of the dataset.
- **Median**: The middle value in the dataset.
- **Mode**: The most frequently occurring value.
- **Range**: The difference between the maximum and minimum values.
- **Variance**: A measure of how spread out the data is.
- **Standard Deviation**: The square root of the variance.
- **Skewness**: A measure of the asymmetry of the dataset.
- **Kurtosis**: A measure of whether the data is heavy-tailed or light-tailed.

## Additional Variables

### Raw Data Needed for Frequency Table

- **dataset**: The sorted dataset from your input.
- **length**: The length or count of data entries.
- **lowest**: The minimum value in the dataset.
- **highest**: The maximum value in the dataset.
- **classes**: The number of classes determined for the dataset.
- **interval**: The interval width for each frequency class.
- **base**: The starting point of the frequency table.

### Processed Frequency Table Data

You can access processed frequency table data through either `FrequencyTable.simple` or `FrequencyTable.grouped`.

**Notes**: 
- `FrequencyTable.simple` can process string data, while `FrequencyTable.grouped` cannot.

### Common Variables for Both Simple and Grouped Frequency Tables

- **classval**: The class values for single and simple frequency tables.
- **frequency**: The frequency count for each dataset class.
- **bottom_limit**: The lower limit of each class.
- **top_limit**: The upper limit of each class.
- **bottom_cumulative_frequency**: The cumulative frequency from the bottom.
- **top_cumulative_frequency**: The cumulative frequency from the top.
- **relative_frequency**: The relative frequency for each class.

### Variables Exclusive to the Grouped Frequency Table

- **bottom**: The lowest value of each dataset class.
- **top**: The highest value of each dataset class.
- **midpoint**: The midpoint of each class.
- **ranges**: A combination of top and bottom showing the frequency range (for grouped data).
- **limit**: The bottom and top limit of the data range (for grouped data).