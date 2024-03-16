# The Growth Formula
(BASED OFF [THIS](https://www.investopedia.com/terms/c/cagr.asp#:~:text=To%20calculate%20the%20CAGR%20of,one%20from%20the%20subsequent%20result.)) 
## $$CWGR = (\frac{FW}{SW})^{\frac{1}{n}}$$

* CWGR = Compound Weekly Growth Rate
* FW = Final Week Revenue
* SW = Starting Week Revenue
* n = ((Final Week Number - Starting Week Number) + 1) - (Plus one as we want to count each week as a full week, e.g. week 5 - week 2 is a difference of 4 in the array, but 5-2 = 3, so plus one)

We use a Compound Weekly Growth Formula based on the past 4 weeks, if there is 4 weeks of data. If there isn’t 4 weeks of data, it uses the latest completed week and the oldest week.

(By completed week it means can’t be the current week we are on, so if we are on week 10, we exclude that datapoint, as more sales can still occur as the week is not over)

# How the future data is calculated
Using the growth rate, we just calculated we use the last completed week's revenue and compound the growth onto that value using a for loop, building an array.
```
revData_future = []
latestRevValue = FW
for i in range(1, 53):
    latestRevValue = latestRevValue * CWGR
    revData_future.append(latestRevValue)
```
This is looped 52 times to build a full year forecast.

# Examples
## Example 1 - There is more than 4 weeks of data
| Week Num| Revenue |
| ------- | ------- |
| 1       | 5 |
| 2 | 10 |
| 3 | 7 |
| 4 | 13 |
| 5 | 4 |
| 6 | 9 |

### In array form
Week = [6, 5, 4, 3, 2, 1]

Revenue = [9, 4, 13, 7, 10, 5]

The data is ordered by the week, low to high.

## $$CWGR = (\frac{Revenue[0]}{Revenue[3]})^{\frac{1}{((Week[0] - Week[3]) + 1)}}$$

Subbing in:

## $$CWGR = (\frac{9}{7})^{\frac{1}{((6 - 3) + 1)}} = 1.06484...$$

Calculating estimated revenue:
```
revData_future = []
latestRevValue = 9
for i in range(1, 53):
    latestRevValue = latestRevValue * CWGR
    revData_future.append(latestRevValue)
```

## Example 2 - There is more than 4 weeks of data, but some weeks have no data (no sales that week)
| Week Num| Revenue |
| ------- | ------- |
| 1       | 5 |
| 2 | 10 |
| 5 | 4 |
| 6 | 9 |
| 7 | 15 |
### In array form
Week = [7, 6, 5, 2, 1]

Revenue = [15, 9, 4, 10, 5]

The data is ordered by the week, low to high.

## $$CWGR = (\frac{Revenue[0]}{Revenue[3]})^{\frac{1}{((Week[0] - Week[3]) + 1)}}$$

Subbing in:

## $$CWGR = (\frac{15}{10})^{\frac{1}{((7 - 2) + 1)}} = 1.06991...$$

Here we can see the formula still works given there is data points missing. This is as the formula takes the missing weeks into account by calculating the difference in the business weeks.

Calculating estimated revenue:
```
revData_future = []
latestRevValue = 15
for i in range(1, 53):
    latestRevValue = latestRevValue * CWGR
    revData_future.append(latestRevValue)
```

## Example 3 - There is less than 4 weeks of data
| Week Num| Revenue |
| ------- | ------- |
| 1       | 5 |
| 2 | 10 |
| 3 | 8 |
### In array form
Week = [3, 2, 1]

Revenue = [8, 10, 5]

The data is ordered by the week, low to high.

## $$CWGR = (\frac{Revenue[0]}{Revenue[-1]})^{\frac{1}{((Week[0] - Week[-1]) + 1)}}$$

Subbing in:

## $$CWGR = (\frac{8}{5})^{\frac{1}{((3 - 1) + 1)}} = 1.16960...$$

We check if the amount of data in the table is < 4, if so, we use the most recent weeks and the earliest, using index [0] and index [-1].

Calculating estimated revenue:
```
revData_future = []
latestRevValue = 8
for i in range(1, 53):
    latestRevValue = latestRevValue * CWGR
    revData_future.append(latestRevValue)
```

# Note
The customer growth calculation works basically the same as the revenue growth calculation.