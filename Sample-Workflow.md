Sample Workflow
---------------

Load data from web services:

	library(dataRetrieval)
	Daily <- getDVData("06934500","00060","1979-10-01","2010-09-30")
	Sample <-getSampleData("06934500","00631","1970-10-01","2011-09-30")
	INFO <-getMetaData("06934500","00631", interactive=FALSE)
	Sample <-mergeReport(Daily, Sample)

This is a sample workflow for using WRTDS on the Choptank River at Greensboro MD, for Nitrate:

	library(dataRetrieval)
	library(EGRET)
	sta<-"01491000"
	param<-"00631"
	StartDate<-"1979-09-01"
	EndDate<-"2011-09-30"
	Sample<-getSampleData(sta,param,StartDate,EndDate)
	summary(Sample)
	length(Sample$Date)
	Sample<-removeDuplicates()
	length(Sample$Date)
	Daily<-getDVData(sta,"00060",StartDate,EndDate)
	summary(Daily)
	Sample<-mergeReport()
	INFO<-getMetaData(sta,param)
	INFO
	multiPlotDataOverview()
	modelEstimation()
	AnnualResults<-setupYears()
	plotConcHist(1975,2012)
	plotFluxHist(1975,2012,fluxUnit=5)
	tableResults(qUnit=1,fluxUnit=5)
	tableChange(fluxUnit=5,yearPoints=c(1980,1995,2011))
	fluxBiasMulti(qUnit=1,fluxUnit=1,moreTitle="WRTDS")
	plotFluxTimeDaily(1998,2005)
	plotFluxTimeDaily(2010,2011.75)
	plotContours(1980,2012,5,1000,qUnit=1,contourLevels=seq(0,2,0.25))
	plotDiffContours(1980,2011,5,1000,1,qUnit=1)
	plotConcQSmooth("1984-04-01","1995-04-01","2008-04-01",30,2000,qUnit=1)
	plotContours(1980,2012,5,1000,qUnit=1,whatSurface=2)
	plotResidPred()
	plotResidQ()
	savePath<-"/Users/rhirsch/Desktop/"** modify this for your own computer file structure
	saveResults(savePath)

This is a sample workflow for a flowHistory application for the Mississippi River at Keokuk, Iowa for the entire record.

	library(dataRetrieval)
	library(EGRET)
	sta<-"05474500"
	param<-"00060"
	Daily<-getDVData(sta,param,"","")
	summary(Daily)
	INFO<-getMetaData(sta,param)
	INFO<-setPA()
	annualSeries<-makeAnnualSeries()
	plotFlowSingle(istat=5,qUnit=4)
	printSeries(istat=5,qUnit=4)
	tableFlowChange(istat=5,yearPoints=c(1880,1930,1970,2010))
	plotFourStats(qUnit=4)
	INFO<-setPA(paStart=12,paLong=3)
	annualSeries<-makeAnnualSeries()
	plotFlowSingle(istat=1,qUnit=4)
	plotFlowSingle(istat=7,qUnit=4)
	tableFlowChange(istat=5,yearPoints=c(1880,1930,1970,2010))
	plotFourStats(qUnit=4)
	savePath<-"/Users/rhirsch/Desktop/"** modify this for your own computer file structure
	saveResults(savePath)