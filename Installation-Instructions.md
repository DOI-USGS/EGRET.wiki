Package Installation
---------------------------------

While the EGRET and dataRetreival packages are in development (and not on CRAN), the following packages must first be manually installed: 
* survival
* plyr
* fields
* spam - (spam is a legitimate package: SPArse Matrix)
* methods
* zoo, XML, RCurl for dataRetrieval package

To install the EGRET package:

	install.packages(c("zoo","survival","methods","plyr","fields","spam","XML","RCurl"))
	install.packages("dataRetrieval", repos="http://usgs-r.github.com", type="source")
	install.packages("EGRET", repos="http://usgs-r.github.com", type="source")

### Note on updating versions:
Some users have found it necessary to delete the package folders before installing newer versions of either dataRetrieval or EGRET.  If you are experiencing an issue after updating a package, trying deleting the package folder, the default location for Windows is something like this:
C:\Users\ldecicco\Documents\R\win-library\2.15\dataRetrieval
the default for a Mac:
/Users/ldecicco/Library/R/2.15/library/dataRetrieval
Then, re-install the package using the directions above.  Moving to CRAN should solve this problem.

