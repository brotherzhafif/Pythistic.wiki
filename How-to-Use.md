
## Usage Example

Here’s an example on how to use Pythistic to create a frequency table and calculate basic statistics:

```python
# Importing the necessary modules
import FrequencyTable as ft
import pandas as pd
import tabulate

# Raw Data
dataset = (
    58, 67, 45, 89, 72, 60, 76, 93, 
    55, 48, 62, 85, 79, 56, 41, 90, 
    77, 54, 68, 82, 46, 73, 57, 92, 
    81, 53, 66, 74, 64, 52, 91, 78, 
    49, 87, 88, 50, 69, 84, 43, 65, 
    83, 70, 44, 61, 75, 80, 71, 63, 47, 51
)

# Creating a FrequencyTable object
data = ft.FrequencyTable(dataset)

# Populating the frequency table
data.PopulateGrouped()

# Using pandas to transform the processed data into a DataFrame
df = pd.DataFrame(
    {
        "Class Interval" : data.final.ranges,
        "Class Limit" : data.final.limit,
        "Frequency" : data.final.frequency,
        "Midpoint" : data.final.midpoint,
        
        "C <" : data.final.bottom_limit,
        "CF <" : data.final.bottom_cumulative_frequency,
        "C >" : data.final.top_limit,
        "CF >" : data.final.top_cumulative_frequency,
        "Relative Frequency" : data.final.percentage_relative_frequency
    }
)

# Converting the pandas DataFrame to a pretty-printed table using tabulate
table = tabulate.tabulate(df, headers='keys', tablefmt='pipe')

# Output the frequency table
print(table)

```

This script generates the **grouped** frequency table and calculates the median of the dataset. It also uses the `tabulate` library to display the data in a clean format.

---

## Function Documentation

### FrequencyTable Class

#### `__init__(dataset)`
- **Input**: `dataset` - A sorted list of numerical data.
- **Output**: Initializes attributes such as mean, median, variance, standard deviation, skewness, and kurtosis from the dataset.

#### `PopulateSimple()`
- **Function**: Populates the **simple** frequency table without grouping the data into classes. Useful for small datasets where grouping is unnecessary.

#### `PopulateGrouped()`
- **Function**: Populates the **grouped** frequency table by organizing the data into classes and ranges. This method calculates the class intervals, limits, frequencies, cumulative frequencies, and relative frequencies.

#### `find_frequency(bot, top)`
- **Input**: `bot` - The lower limit of the range, `top` - The upper limit of the range.
- **Output**: Returns the frequency count of values within the specified range in the dataset.

---

## Descriptive Statistics Variables

Pythistic automatically calculates the following descriptive statistics:

- **mean**: The average value of the dataset.
- **median**: The middle value in the dataset.
- **mode**: The most frequent value.
- **range**: The difference between the maximum and minimum values.
- **variance**: A measure of how spread out the data is.
- **deviation**: The square root of the variance (standard deviation).
- **skewness**: A measure of the asymmetry of the dataset.
- **kurtosis**: A measure of whether the data is heavy-tailed or light-tailed.

---

## Additional Variables

### Raw Data Needed for Frequency Table

- **dataset**: The sorted dataset from your `main.py` input.
- **amount**: The length or amount of data.
- **lowest**: The minimum dataset value.
- **highest**: The maximum dataset value.
- **classes**: The number of dataset classes.
- **interval**: The interval for each frequency.
- **base**: The bottom data start point of the frequency table.
- **top**: The top data stop point of the frequency table.

### Processed Grouped Frequency Table Data

- **data.bottom**: The lowest value of each dataset class.
- **data.top**: The highest value of each dataset class.
- **data.bottom_limit**: The bottom limit of each class.
- **data.top_limit**: The top limit of each class.
- **data.midpoint**: The midpoint of each class.
- **data.frequency**: The frequency for each dataset class.
- **data.range**: A combination of `data.top` and `data.bottom` showing the frequency range.
- **data.limit**: The bottom and top limit of the data range.