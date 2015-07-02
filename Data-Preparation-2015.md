### Data Preparation of 2013 (and 2014) MI-Access/WIDA Data

In the source code below, the data supplied by the Michigan Department of Education is a pipe delimited file named ```ELPAtoWIDA2.txt``` and is located in the relative folder 
Data/Base_Files. The data supplied actually contains results for years 2009, 2010, 2011, 2012, 2013 and 2014. Michigan transition from MI-ACCESS to WIDA in 2014. SGP analyses
were conducted for 2013 and prior (the old test) and for 2014 (the transition year to WIDA). The data preparation that following creates two files: ```WIDA_MI_Data_LONG``` containing
all data up to 2013 for the initial analyses and ```WIDA_MI_Data_LONG_2014``` for the 2014 WIDA analyses.
 

```R
############################################################################
###
### R script for creating LONG data from data provided by MDE
###
############################################################################

### Load packages

require(data.table)


### Load data

WIDA_MI_Data_LONG <- as.data.table(read.delim("Data/Base_Files/ELPAtoWIDA2.txt", sep="|", colClasses=rep("character", 8)))


### Tidy up data

WIDA_MI_Data_LONG <- WIDA_MI_Data_LONG[GRADE!=""]
WIDA_MI_Data_LONG[,Assessment:=NULL]
WIDA_MI_Data_LONG[,CONTENT_AREA:="READING"]
WIDA_MI_Data_LONG[YEAR=="2008-2009",YEAR:="2009"]
WIDA_MI_Data_LONG[YEAR=="2009-2010",YEAR:="2010"]
WIDA_MI_Data_LONG[YEAR=="2010-2011",YEAR:="2011"]
WIDA_MI_Data_LONG[YEAR=="2011-2012",YEAR:="2012"]
WIDA_MI_Data_LONG[YEAR=="2012-2013",YEAR:="2013"]
WIDA_MI_Data_LONG[YEAR=="2013-2014",YEAR:="2014"]
WIDA_MI_Data_LONG[,SCALE_SCORE:=as.numeric(SCALE_SCORE)]
WIDA_MI_Data_LONG[,GRADE:=as.character(as.numeric(GRADE))]
WIDA_MI_Data_LONG[YEAR!=2014, ACHIEVEMENT_LEVEL:=paste("MI-ELPA Level", ACHIEVEMENT_LEVEL)]
WIDA_MI_Data_LONG[YEAR==2014, ACHIEVEMENT_LEVEL:=paste("WIDA Level", ACHIEVEMENT_LEVEL)]
WIDA_MI_Data_LONG[ACHIEVEMENT_LEVEL=="MI-ELPA Level " | ACHIEVEMENT_LEVEL=="WIDA Level ", ACHIEVEMENT_LEVEL:="NO SCORE"]
WIDA_MI_Data_LONG[,ACHIEVEMENT_LEVEL:=as.character(ACHIEVEMENT_LEVEL)]

### Create two data sets

WIDA_MI_Data_LONG_2014 <- subset(WIDA_MI_Data_LONG, YEAR=="2014")
WIDA_MI_Data_LONG <- subset(WIDA_MI_Data_LONG, YEAR!="2014")

### Set key

setkey(WIDA_MI_Data_LONG, VALID_CASE, CONTENT_AREA, YEAR, ID)
setkey(WIDA_MI_Data_LONG_2014, VALID_CASE, CONTENT_AREA, YEAR, ID)


### Save results

save(WIDA_MI_Data_LONG, file="Data/WIDA_MI_Data_LONG.Rdata")
save(WIDA_MI_Data_LONG_2014, file="Data/WIDA_MI_Data_LONG_2014.Rdata")
```

The base data file provided by MDE for SGP analyses ```ELPAtoWIDA2.txt``` was a text (pipe '|') delimited file conforming to the following data schema.

|Field|Description|Type|
|-----|-----------|----|
|ID|Unique student identification number.|Character|
|Assessment|MI-Access, 2013 and prior, or WIDA, 2014 and later.|Character|
|CONTENT_AREA|Content area of assessment. READING for all students.|Character|
|YEAR|The year associated with the assessment. For example, 2014.|Character|
|GRADE|The grade level associated with the assessment. Currently 0 to 12.|Character|
|SCALE_SCORE|The scale score received by the student|Numeric|
|VALID_CASE|Internal VALID_CASE indicator. Set to VALID_CASE unless otherwise specified.|Character|
|ACHIEVEMENT_LEVEL|The achievement level associated the students scale score.|Character|
