EGRET functions need to know if the measured values are 'censored' or not. 

[http://en.wikipedia.org/wiki/Censoring_%28statistics%29](http://en.wikipedia.org/wiki/Censoring_%28statistics%29)

That is, was the reported value below the detection limit (left-censored), comprised of multiple censored values (interval censored), or above the maximum measured limit (right-censored)?

Data retrieved from the Water Quality Portal uses different techniques, depending on the reporting agency, to indicate if the data is censored or not. The intention is that `EGRET` will get all of the censored information correct, but realistically that is not the case.

If you think that there are censored data not being correctly reported in `EGRET`, please report that to our Issues page, and include a working example of the `readWQPSample` function.

[Issues Page](https://github.com/USGS-R/EGRET/issues)

We will attempt to fix any reported censoring algorithm bugs as soon as possible.