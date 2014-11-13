For those of you who have been using `EGRET` and `dataRetrieval` already the major changes to be aware of are these:  

1) the names of all of the functions used to retrieve data have changed.  Here is a crosswalk table of the old function names and the new ones:

|Old function name | Current function name |
|-----------------|:-------------------|
|getDVData | `readNWISDaily` |
|getSampleData | `readNWISSample` |
|getMetaData | `readNWISInfo` and `readUserInfo` |
|getSTORETSampleData | `readWQPSample` |
|getSampleDataFromFile | `readUserSample` |
|getDailyDataFromFile | `readUserDaily` |


Current retrieval functions:

|Information Source | Meta Data | Data | 
| -------------| -------------| ------------- |:-------------|
|NWIS | `getNWISInfo` | `getNWISSample` | 
|  |  | `getNWISDaily` |
| Water Quality Portal  | `getWQPInfo`| `getWQPSample` |
| User-supplied files | `getUserInfo` | `getUserDaily`|
| | | `getUserSample` |

2.  If you have already created a workspace with the old software and would like to go back into EGRET and use it, you will need to create a list which contains the primary objects used by EGRET.  Assuming that you already have three data frames: INFO, Daily, and Sample, what you need to do after you have loaded the workspace is give the command:
```R
eList <- as.egret(INFO,Daily,Sample,NA)
```
and if you also have the object called surfaces then you should give the command
```R
eList <- as.egret(INFO,Daily,Sample,surfaces)
```
You will note that virtually every function that you use to produce tables or graphics now has eList as its first argument.  So, for example, rather than plotConcHist() you would now say plotConcHist(eList).  If you are in doubt about how to work with the functions you can always refer to their help page (for example ?plotConcHist). 