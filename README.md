# Cyclistic Bike Share Analysis

**Google Data Analytics Professional Certificate | Capstone Project**

**Tools:** Excel (pivot tables, calculated columns, charts)

## Project Overview

Cyclistic is a Chicago bike share company with two rider types: casual riders who pay per ride, and annual members who pay a subscription. Annual members are far more profitable.

The business question: **how do casual riders and annual members use Cyclistic bikes differently?** The answer drives a marketing strategy to convert casual riders into members.

Analyzed **137,787 real bike share rides** to find behavioral differences between the two groups.

## Business Questions Answered

1. How do casual riders and members differ in ride duration?
2. Which days of the week does each group ride?
3. Where should marketing spend go to convert casual riders into members?

## Key Findings

**Casual riders take longer trips than members.**

* Casual riders average **18 minutes** per ride
* Annual members average **12.7 minutes** per ride
* Casual riders take rides roughly **42% longer** than members

**Ride volume is not evenly distributed across the week.**

Total rides by day across 137,787 rides:

* Day 1: 11,901
* Day 2: 18,557
* Day 3: 26,295
* Day 4: 23,278
* Day 5: 23,038
* Day 6: 19,931
* Day 7: 14,787

Midweek carries peak volume. Day 3 alone accounts for 19% of all rides, more than double the lowest day.

**What this may mean:** the trip lengths suggest members ride more for commuting and casual riders more for recreation. The day of week counts cover all riders together, so splitting them by rider type is the next step to test this.

## Business Recommendations

1. **Find the days casual riders actually ride, then market on those days.** The current totals combine both groups, so split ride counts by rider type before choosing where to spend.

2. **Sell the membership on cost, not convenience.** Casual riders take longer rides, which means they pay more per trip under pay-as-you-go pricing. The pitch writes itself: show a casual rider what their last 10 rides would have cost on a membership. That is a number, not a slogan.

3. **Build a mid tier product.** The gap between a per-ride casual user and a full annual member is large. A weekend or seasonal pass captures recreational riders who will never commute daily but ride enough to be worth converting.

## Method

* Cleaned and standardized 137,787 ride records in Excel
* Built calculated columns for `ride_length` (ended_at minus started_at) and `day_of_week`
* Removed invalid records with negative or zero ride duration
* Built pivot tables aggregating ride count and average duration by rider type and day of week
* Visualized results with charts to compare casual vs member behavior

## Charts

![Rides by Day of Week](rides_by_day.png)

![Analysis Dashboard](dashboard.png)

## Dataset

Public Divvy trip data (Chicago), 137,787 rides after cleaning.

## Next Steps

* Segment ride duration by day of week to find when the casual vs member gap is widest
* Analyze start and end station data to identify recreational vs commuter routes
* Model conversion rate lift from a weekend pass product

## Author

**Yousif Khazmi** | Finance Student, St. Clair College
Google Data Analytics Professional Certificate (Credential ID: OX1IO1AQAGRY)
