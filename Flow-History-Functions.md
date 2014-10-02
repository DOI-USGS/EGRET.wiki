Flow history analysis in EGRET provides a very simple description of long-term variability and trend in discharge at a given streamgage. `EGRET` uses the daily discharge record for a given streamgage, organizes it according to some PA (such as water year or winter season), and then evaluates for every year in the PA a set of statistics: 

| Statistic Number (`istat`) | Description       |
| ------------- |:-------------|
| 1      | minimum 1-day mean daily discharge          |
| 2| minimum 7-day mean daily discharge |
| 3| minimum 30-day mean daily discharge |
| 4 | median of the mean daily discharges |
| 5 | mean of the mean daily discharges |
| 6 | maximum 30-day mean daily discharge |
| 7 | the maximum 7-day mean daily discharge |
| 8 | maximum 1-day mean daily discharge |

The following functions and their descriptions are currently available in the `EGRET` package:

|Function name | Description   |
| ------------- |:-------------|
|`plotFlowSingle` |  |
|`plotSDLogQ` | |
|`plotFour` | | 
|`plotFourStats`| |
|`plotQTimeDaily`| |
|`printSeries`| | 
|`tableFlowChange`| |


The following sample workflow shows a basic flow history analysis:

![alt tag](https://raw.githubusercontent.com/USGS-R/EGRET/gh-pages/images/plotFlowSingle.png)

![alt tag](https://raw.githubusercontent.com/USGS-R/EGRET/gh-pages/images/flowTrends.png)

![alt tag](https://raw.githubusercontent.com/USGS-R/EGRET/gh-pages/images/plotFour.png)

![alt tag](https://raw.githubusercontent.com/USGS-R/EGRET/gh-pages/images/plotFourStats.png)

![alt tag](https://raw.githubusercontent.com/USGS-R/EGRET/gh-pages/images/printSeries.png)

![alt tag](https://raw.githubusercontent.com/USGS-R/EGRET/gh-pages/images/tableFlowChange.png)



