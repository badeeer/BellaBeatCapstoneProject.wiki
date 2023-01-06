
# Case Study: How Can a Wellness Technology Company Play It Smart?

## introduction 
This is a case study about the **Bellabeat**, in this case, I will be answered the question by following the steps of **the data analysis process: ask, prepare, process, analyze, share, and act**.

### About the Company
**Urška Sršen** and **Sando Mur** founded **Bellabeat**, a high-tech company that manufactures health-focused smart products.
**Sršen** used her background as an artist to develop beautifully designed technology that informs and inspires women around
the world. Collecting data on activity, sleep, stress, and reproductive health has allowed **Bellabeat** to empower women with
knowledge about their own health and habits. Since it was founded in 2013, **Bellabeat** has grown rapidly and quickly
positioned itself as a tech-driven wellness company for women.

### Stakeholders:

- > **Urška Sršen**: Bellabeat’s co-founder and Chief Creative Officer.


- > **Sando Mur**: Mathematician and Bellabeat’s cofounder; key member of the Bellabeat executive team.

- >**Bellabeat marketing analytics team** : A team of data analysts responsible for collecting, analyzing, and reporting data that helps guide Bellabeat’s marketing strategy. You joined this team six months ago and have been busy learning about Bellabeat’s mission and business goals — as well as how you, as a junior data analyst, can help Bellabeat achieve them.

### Products
- > **Bellabeat app**: The Bellabeat app provides users with health data related to their activity, sleep, stress,
menstrual cycle, and mindfulness habits. This data can help users better understand their current habits and
make healthy decisions. The Bellabeat app connects to their line of smart wellness products.
- > **Leaf**: Bellabeat’s classic wellness tracker can be worn as a bracelet, necklace, or clip. The Leaf tracker connects
to the Bellabeat app to track activity, sleep, and stress.
- > **Time**: This wellness watch combines the timeless look of a classic timepiece with smart technology to track user
activity, sleep, and stress. The Time watch connects to the Bellabeat app to provide you with insights into your
daily wellness.
- > **Spring**: This is a water bottle that tracks daily water intake using smart technology to ensure that you are
appropriately hydrated throughout the day. The Spring bottle connects to the Bellabeat app to track your
hydration levels.

### Deliverables:
- > A clear summary of the business task
- > A description of all data sources used
- > Documentation of any cleaning or manipulation of data
- > A summary of your analysis
- > Supporting visualizations and key findings
- > Your top high-level content recommendations based on your analysis.

### Business task:
Analyze one product of smart device data to gain insight into how consumers are using their smart devices. The insights that will be discovered will then help guide the marketing strategy for the company. 

### Definition of terms:

#### Calories: Calories are units of energy that a food or drink provides.
#### METs(metabolism):

A MET is a ratio of your working metabolic rate relative to your resting metabolic rate. 
Metabolic rate is the rate of energy expended per unit of time. 
It’s one way to describe the intensity of an exercise or activity.
One MET is the energy you spend sitting at rest — your resting or basal metabolic rate. 
So, an activity with a MET value of 4 means you’re exerting four times the energy than you would if you were sitting still.
https://www.healthline.com/health/what-are-mets#definition.

#### Intensities:
Exercise intensity refers to how hard your body is working during physical activity. 
Your health and fitness goals, as well as your current level of fitness, will determine your ideal exercise intensity.
https://www.betterhealth.vic.gov.au/health/healthyliving/exercise-intensity

#### Sedentary
A sedentary lifestyle is one that involves very little or no physical exercise, 
wherein most of the day is spent sitting, lying down, and expending very little energy. 

#### BMI:
Body Mass Index (BMI) is a person’s weight in kilograms (or pounds) divided by the square of height in meters (or feet). 
A high BMI can indicate high body fatness. BMI screens 
for weight categories that may lead to health problems, but it does not diagnose the body fatness or health of an individual.

#### Heart rate:
In medicine, the number of times the heart beats within a certain time period, usually a minute. 
The heart rate can be felt at the wrist, side of the neck, back of the knees, top of the foot, groin,
and other places in the body where an artery is close to the skin. 

#### SleepQuality: https://www.healthline.com/health/healthy-sleep#how-much-sleep-do-you-need?
we have not about the age of the participants so we assume that the age is from 18 to 64



## STEP ONE: **ASK**
**Sršen** asks you to analyze smart device usage data in order to gain insight into 
how consumers use non-Bellabeat smart devices. through a guided question, and these questions are 

**1. What are some trends in smart device usage?**

**2. How could these trends apply to Bellabeat customers?**

**3. How could these trends help influence Bellabeat marketing strategy?**

## STEP TWO: PREPARE

### 1. the dataset
the dataset was generated through a survey, via Amazon Mechanical Turk between 03.12.2016-05.12.2016.
Only 30 users eligibly submitted personal tracker data.
data include daily and hourly physical activity, also sleeps tracking, 
metabolic ratio, and lastly heart rating value.
unfortunately, the data isn't ROCCC (Reliable, Organize, Comprehensive, Current, Cited),
because data is outdated and not current.

### 2. How data are organized
The data  are organized into 18 files in CSV format, more details in following below:

- > dailyActivity_merged: contain all daily physical activity from id, total steps to calories burned 
    (941 rows and 15 columns)

- > dailyCalories_merged: contain the Id,  ActivityDay, and Calories.
    (941 rows and 3 columns)

- > dailyIntensities_merged: contain the Id, Activity, SedentaryMinutes, LightActiveMinutes, FairlyActiveMinutes,         
    VeryactiveMinutes, SedentaryActiveDistance, LightActiveDistance, ModeratelyActiveDistance, VeryActiveDistance.
    (941 rows and 10 columns)
    
- > dailySteps_merged: contain the Id,  ActivityDay, and StepTotal.
   (941 rows and  3 columns)

- > heartrate_second_merged: contain Id, Time,  Value
    (2,483,658 rows and 3 columns)

- > hourlyCalories_merged: contain Id, ActivityHour, Calories
    (22,099 rows and 3 columns)

- > hourlyintensities_merged: contain Id, ActivityHour, TotalIntensity, AverageIntensity
    (22,099 rows and 4 columns)

- > hourlySteps_merged: contain Id, ActivityHour, StepTotal
    (22,099 rows and 3 columns)

. > minutesCaloriesNarrow_merged: Id, ActivityMinutes, Calories
   (1,325,580 rows and 3 columns)

- > minutesCaloriesWide_merged: Id, ActivityMinutes, Calories00, Calories01 ..., Calories59
   (21,645 rows and 62 columns)

- > minutesIntensitiesNarrow_merged: Id, ActivityMinute, Intensity
    (1,325,580 rows and  3 columns)

- > minuteIntensitiesWide_merged: Id, ActivityHour, Intensity00, Intensity01, ..., Intensity59.
    (21,645 rows and  62 columns)

- > minuteMETsNarrow_merged: Id, ActivityHour, METs.
    (1,325,580, 3)
    
- > minuteSleep_merged: Id, date, value, logId.
    (188521 rows and  4 columns)

- > minuteStepsNarrow_merged: Id, ActivityMinute, Steps.
    (1325580 rows and 3 columns)

- > minuteStepsWide_merged: Id, ActivityMinute, Steps00, Steps01, ..., Steps59.
    (21645 rows and 62 columns)

- > sleepDay_merged: Id, SleepDay,  TotalSleepRecords, TotalMinutesAsleep, TotalTimeInBed.
    (413 rows and  5 columns)

- > weightLogInfo_merged: Id, Date, weightKg, weightPounds, Fat, BMI, IsManualReport, LogId.
   (67 rows and  8 columns)
   
### 3.  A word about the dataset 
-The dailyCalories_merged, dailyIntensities_merged, and dailySteps_merged, 
they are just redundant from dailyActivity_merge.

-minutesCaloriesNarrow_merged, minutesCaloriesWide_merged,
minutesIntensitiesNarrow_merged, minutesIntensitiesWide_merged, minuteSleep_merged,
minuteStepsNarrow_merged, minuteStepsWide_merged,are not mature 
(need large time, such as hour, or day )

## STEP THREE: PROCESSING 
### 1. install and load the required library 

1. tidyverse: a core system of packages for data manipulation, visualization, and other things. To see
more visit the following link https://www.tidyverse.org/

2. dplyr: is a library about data manipulation, providing a consistent set of verbs that help you solve the
most common data manipulation challenges. For more info, you can https://dplyr.tidyverse.org/

3. Janitor: is a simple library for cleaning dirty data, you can read more about it in this source, janitor
documentation.

4. skimr: is a comprehensive statistic summary for a data frame, for more skimr

5. ggplot2: is a data visualization library, that visually provides a more flexible show. For more of it check
this link https://ggplot2.tidyverse.org/

6. lubridate: is a date-time library dealing with formats and separators to handle the changing time zone.
See this link https://lubridate.tidyverse.org/

7. corrplot: provides visual correlation between variables, https://cran.r-project.org/web/packages/corrplot/vignettes/corrplot-intro.html

8. ggpubr: is an excellent and flexible package for elegant data visualization in R.
https://rpkgs.datanovia.com/ggpubr/

9. This generic function fits a nonlinear mixed-effects model in the formulation described in Lindstrom and Bates (1990) but allows for nested random effects. The within-group errors are allowed to be correlated and/or have unequal variances.
https://www.rdocumentation.org/packages/nlme/versions/3.1-160/topics/nlme.

```
#install packages
install.packages('tidyverse')
install.packages('dplyr')
install.packages('janitor')
install.packages('skimr')
install.packages('lubridate')
install.packages('ggplot2')

```

```
#library
library(tidyverse)
library(dplyr)
library(janitor)
library(skimr)
library(ggplot2)
library(lubridate)
library(corrplot)
library(ggpubr)
library(nlme)
library(SimDesign)
library(caret)
library(caTools)
library(rmarkdown)

```

### 2. read dataset

read 8 dataset

```
dailyActivity <- read_csv("dataset/dailyActivity_merged.csv")
heartrateSecond <- read_csv("dataset/heartrate_seconds_merged.csv")
hourlyCalories <- read_csv("dataset/hourlyCalories_merged.csv")
hourlyIntensities <- read_csv("dataset/hourlyIntensities_merged.csv")
hourlySteps <- read_csv("dataset/hourlySteps_merged.csv")
mets <- read_csv("dataset/minuteMETsNarrow_merged.csv")
sleepDay <-read_csv("dataset/sleepDay_merged.csv")
weightLogInfo <- read_csv("dataset/weightLogInfo_merged.csv")

```
### 3. summary

-Let's see a summary of each dataset.

```
skim_without_charts(dailyActivity)
skim_without_charts(sleepDay)
skim_without_charts(heartrateSecond)
skim_without_charts(hourlyCalories)
skim_without_charts(hourlyIntensities)
skim_without_charts(hourlyIntensities)
skim_without_charts(mets)
skim_without_charts(weightLogInfo)

```

 In all datasets, as you can see, Columns are more spread than others that's because the columns that have a low standard deviation are clustered around the mean.
In daily activity (dataset01) the TotalDistance and TrackerDistance look the same, also the majority of columns are non-normally distributed, and are skewed to the right, and some of them are flattened.

### 4. Number of Id in each dataset 

- I used the n_distinct() to calculate the number of distinct Id in each dataset. 

```
n_distinct(dailyActivity$Id) 
n_distinct(heartrateSecond$Id)
n_distinct(hourlyCalories$Id)
n_distinct(hourlyIntensities$Id)
n_distinct(hourlySteps$Id)
n_distinct(mets$Id)
n_distinct(sleepDay$Id)
n_distinct(weightLogInfo$Id)

```
- dailyActiviyt (Id): 33

- heartrateSecond (Id): 14

-hourly calorie (Id): 33

-hourlyIntensities (Id): 33

- hourlySteps (Id): 33

- Mets (Id): 33

- sleepDay (Id): 14

- weightLogInfo (Id): 8

### 5.Looking for duplication value 

If there is any duplicated value that will affect the whole analysis.

```
sum(duplicated(dailyActivity))
sum(duplicated(heartrateSecond))
sum(duplicated(hourlyCalories))
sum(duplicated(hourlyIntensities))
sum(duplicated(hourlySteps))
sum(duplicated(mets))
sum(duplicated(sleepDay))
sum(duplicated(weightLogInfo))

```

taken the duplicated() function of all datasets and summing up all  So there are 
3 rows in sleepDay dataset are duplicated, let's remove it

```
sleepDay <- sleepDay %>% 
  distinct()

```
I assigned the sleepDay dataset in the sleepDay variable and distinct all rows, 
let's test again the sleepDay dataset if it is unique or not.

```
sum(duplicated(sleepDay))

```
### 6. Missing value 
after we finish looking for duplicated values than will go to see the missing value.

```
#dailyActivity
sum(is.na(dailyActivity))

#heartrateSecond
sum(is.na(heartrateSecond))

#hourlyCalories
sum(is.na(hourlyCalories))

#hourlyItensities
sum(is.na(hourlyIntensities))

#hourlySteps
sum(is.na(hourlySteps))
#mets
sum(is.na(mets))

#sleepDays
sum(is.na(sleepDay))

#weightsLogInfo
sum(is.na(weightLogInfo))

```
like what we did in duplicated() function when we took the duplicated() function of all datasets and summed up all, we do the same in is.na() function but searching for na value.
so there is 65 na in weightLogInfo, let's go deeper and see which column contains na's.


```
sum(is.na(weightLogInfo$Id))
sum(is.na(weightLogInfo$Date))
sum(is.na(weightLogInfo$WeightKg))
sum(is.na(weightLogInfo$WeightPounds))
sum(is.na(weightLogInfo$Fat)) #65
sum(is.na(weightLogInfo$BMI))
sum(is.na(weightLogInfo$IsManualReport))
sum(is.na(weightLogInfo$LogId))

```
taken the is.na() function for every column in the weightLogInfo then summing up with the sum() function.
So the Fat columns contain 65 missing values, let's fill in this na's
fill(): is a function that helps us to fill the missing value by selecting columns 
[using the next or previous entry,](https://tidyr.tidyverse.org/reference/fill.html)

```
#fill all na by the previous value 
weightLogInfo <- weightLogInfo %>% 
  fill(Fat)
```

assigning the weightLogInfo dataset to weightLogInfo to update this 
the dataset by filling the Fat columns let's check again the na of Fat 

```
sum(is.na(weightLogInfo$Fat)) 

```


### 7. Checking the datatypes

-the datatypes are an essential thing because the analysis wouldn't work properly 
or will lead to bias if there is an error in datatypes.

1. dailyActivity: convert the ActivityDate to be in date and time, by the format of
month, day, and year, and separate to month, day, year, and day of week.

1.1 convert to date and time 

```{r}
#convert AcivityDate to dailyActivity 
dailyActivity <- dailyActivity %>%
  mutate(ActivityDate = (as.Date(ActivityDate, format="%m/%d/%Y")))
```

1.2 separate to month, day, year, and day of week 

```{r}
#create more columns of Month, Day, Year, DayOfWeek
dailyActivity$Day <- format(as.POSIXct(dailyActivity$ActivityDate), format = "%d")
dailyActivity$Month <- format(as.POSIXct(dailyActivity$ActivityDate), format = "%m")
dailyActivity$Year <- format(as.POSIXct(dailyActivity$ActivityDate), format = "%Y")
dailyActivity$DayOfWeek <- format(as.POSIXct(dailyActivity$ActivityDate), format = "%a")
```

-1.3 The structure of daily activity.

```
#convert time in dailyActivity to date and time 

colnames(dailyActivity)
str(dailyActivity)
```

2-heartrateSecond: convert the Time column to be in datetime then separate to day, 
month, year, day of week, hour, minutes seconds

2.1- first convert the Time to DateTime by using the as.POSIXct takes a string and converts it to a date time object by formatting it and using a specific time zone, in this case, the right format is Month/day/year hour:minute: second, and the sys.timezone returns the current time zone, lastly modified and updating it by using mutate

```{r}
heartrateSecond <- heartrateSecond %>% 
  mutate(Time = as.POSIXct(Time, format ="%m/%d/%Y %I:%M:%S %p" , tz=Sys.timezone()))

```

2.2- create more columns from Time, and these columns are, day, month, year, day of the week,
hour, minute, and second

```
#create the day, month, year, hour, minute, second
heartrateSecond$Day <- format(as.POSIXct(heartrateSecond$Time), format = "%d")
heartrateSecond$Month <- format(as.POSIXct(heartrateSecond$Time), format = "%m")
heartrateSecond$Year <- format(as.POSIXct(heartrateSecond$Time), format = "%Y")
heartrateSecond$DayOfWeek <- format(as.POSIXct(heartrateSecond$Time), format = "%a")
heartrateSecond$Hour <- format(as.POSIXct(heartrateSecond$Time), format = "%H")
heartrateSecond$Minute <- format(as.POSIXct(heartrateSecond$Time), format = "%M")
heartrateSecond$Second <- format(as.POSIXct(heartrateSecond$Time), format = "%S")
```

2.3. see the structure of the columns name of heartrateSecond 

```
colnames(heartrateSecond)
str(heartrateSecond)

```

**Note that each dataset that remaining (hourlyCalories,  hourlyIntensities, hourlySteps, mets, sleepDay, and 
weightLogInfo), we will do the same as we did in dailyActivity and heartrateSecond except for some changes we will mention in the right place**

3- hourlyCaloires: convert the ActivityHour to DateTime and separate it into the month, day, year, day of the week, and hour.
    
3.1- convert the ActivityHour to DateTime.

```
#convert the hourlyCalories to DateTime
hourlyCalories <- hourlyCalories %>% 
  mutate(ActivityHour = as.POSIXct(ActivityHour, format ="%m/%d/%Y %I:%M:%S %p" , tz=Sys.timezone()))

```

3.2- separate the month, day, year, day of week, and hour.

```
#separate the Month, Day, Year, Hour, Month, Second, and Day of the week
hourlyCalories$Month <- format(as.POSIXct(hourlyCalories$ActivityHour), format = "%m")
hourlyCalories$Day <- format(as.POSIXct(hourlyCalories$ActivityHour), format = "%d")
hourlyCalories$Year <- format(as.POSIXct(hourlyCalories$ActivityHour), format = "%Y")
hourlyCalories$DayOfWeek <- format(as.POSIXct(hourlyCalories$ActivityHour), format = "%a")
hourlyCalories$Hour <- format(as.POSIXct(hourlyCalories$ActivityHour), format = "%I")

```

3.3 the structure and the column names 

```
colnames(hourlyCalories)
str(hourlyCalories)

```

4. hourlyIntensities: convert the ActivityHour to DateTime and separates it into the month, day, year, day of the week, and hour.
    
4.1- convert the ActivityHour to DateTime.

```{r}
hourlyIntensities <- hourlyIntensities %>% 
  mutate(ActivityHour = as.POSIXct(ActivityHour, format ="%m/%d/%Y %I:%M:%S %p" , tz=Sys.timezone()))

```

4.2- separate the ActivityHour into the month, day, year, and hour
```
#separate the Month, Day, Year, Hour, Month, Second, and Day of the week
hourlyIntensities$Month <- format(as.POSIXct(hourlyIntensities$ActivityHour), format = "%m")
hourlyIntensities$Day <- format(as.POSIXct(hourlyIntensities$ActivityHour), format = "%d")
hourlyIntensities$Year <- format(as.POSIXct(hourlyIntensities$ActivityHour), format = "%Y")
hourlyIntensities$DayOfWeek <- format(as.POSIXct(hourlyIntensities$ActivityHour), format = "%a")
hourlyIntensities$Hour <- format(as.POSIXct(hourlyIntensities$ActivityHour), format = "%I")

```

4.3- Structure and column names of hourlyIntensities.

```
str(hourlyIntensities)
colnames(hourlyIntensities)
```

5- hourlySteps: **same as  the hourlyCalories and hourlyIntensities**

5.1
```
#convert to ActivityHour in hourly steps to be DateTime
hourlySteps <- hourlySteps %>% 
  mutate(ActivityHour = as.POSIXct(ActivityHour, format ="%m/%d/%Y %I:%M:%S %p" , tz=Sys.timezone()))

```


5.2
```{r}
#separate the Month, Day, Year, Hour, Month, Second, and Day of the week
hourlySteps$Month <- format(as.POSIXct(hourlySteps$ActivityHour), format = "%m")
hourlySteps$Day <- format(as.POSIXct(hourlySteps$ActivityHour), format = "%d")
hourlySteps$Year <- format(as.POSIXct(hourlySteps$ActivityHour), format = "%Y")
hourlySteps$DayOfWeek <- format(as.POSIXct(hourlySteps$ActivityHour), format = "%a")
hourlySteps$Hour <- format(as.POSIXct(hourlySteps$ActivityHour), format = "%I")
```

5.3:  structure and colnames of hourlySteps.

```
#convert ActivityHour in houlrySteps
colnames(hourlySteps)
str(hourlySteps)

```