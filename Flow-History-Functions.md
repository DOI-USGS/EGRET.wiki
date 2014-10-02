Flow history analysis in EGRET provides a very simple description of long-term variability and trend in discharge at a given streamgage. Many factors influence the year-to-year variations in discharge, including:

•	changes in consumption of water or diversions of water into or out of the watershed

•	changes in groundwater storage in the watershed that influence base flow or storm flow

•	construction and operations or removal of dams and levees

•	changes in land-use patterns and practices (irrigation, urbanization, subsurface drainage, wetland drainage, or changes from deep-rooted natural vegetation to shallow-rooted agricultural crops)

•	climate variability (phenomena such as El Niño, Pacific Decadal Oscillation, or Atlantic Multidecadal Oscillation)

•	long-term nonstationarity of climate possibly due to changes in greenhouse gas and particulate concentrations in the atmosphere. 

The methods presented here are intended to help the hydrologist determine the nature of the changes or variations that may be taking place in a given watershed, which can be used to pose or test hypotheses about the possible causes of these changes. The analyses can also be used to help engineers and planners understand changing flow conditions that may be crucial to designing or planning flood-protection measures, wastewater permits, or water availability for off-stream or in-stream uses. These analyses need to consider many different aspects of the discharge record. They may be focused on average discharges, low flows, or high flows. They may also be focused on a full annual perspective, or may be focused on one particular season. Seasonal analyses could be important for certain types of questions. One example could be a concern about the warming in winter months and determining what influence that might have on winter discharge in watersheds that have historically had large snowpacks and winter temperatures well below freezing. Another example would be a concern about decreasing summertime minimum streamflow in a watershed where groundwater storage has significantly declined, potentially diminishing base flow to streams. 

Flow history analysis in `EGRET` uses the daily discharge record for a given streamgage, organizes it according to some PA (such as water year or winter season), and then evaluates for every year in the PA a set of statistics: 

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




