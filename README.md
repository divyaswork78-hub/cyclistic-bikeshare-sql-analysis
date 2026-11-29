# Cyclistic Bike-Share Case Study

**Author**: Divya Shree Kurakula | 

**Tools**: BigQuery (SQL), Python (Google Colab, data loading only), Looker Studio |

**Dashboard**: https://datastudio.google.com/reporting/e8b9dc11-9390-4bce-a696-34259a463a7c |


## 1. Business Task
Cyclistic's marketing director believes future growth depends on converting casual riders into annual members. This analysis answers the first guiding question: how do annual members and casual riders use Cyclistic bikes differently?

**Stakeholders**: Lily Moreno (Director of Marketing), the marketing analytics team, and the executive team.


## 2. Data Sources
- Public Chicago bike-share trip data (Divvy, standing in for the fictional Cyclistic), supplied as monthly CSV files with one row per trip.
- Fields used: ride ID, bike type, start and end time, start station name, and rider type (member or casual).
- Period analyzed: Nov 1, 2025 to Oct 31, 2026 (12 months).
- Privacy: The data contains no personally identifiable information, so it cannot show
whether casual riders live locally or how many rides each person takes.

**Note**: The monthly file names were one month ahead of the ride dates inside them (for example, the file labeled "Nov 2025" contains October 2025 rides). All filtering uses the
actual ride start timestamps, not the file names.


## 3. Tools and Process Overview
- Python (Google Colab): loaded the 13 monthly CSVs from Google Drive into one BigQuery table (trips_raw), because BigQuery's upload screen rejects files over 100 MB.
- BigQuery SQL: explored, cleaned, validated, and analyzed the data. The raw table was never modified. A separate table (trips_clean) was created for analysis.
- Looker Studio: built a four-page dashboard from trips_clean.


## 4. Data Cleaning and Manipulation
   
Issues found in the raw data (6,940,490 rows):

- 35 duplicate ride IDs
- 1,446,785 rides (20.8%) with no start station name
- 29 rides with negative duration; 176,688 rides under one minute (including the negatives); 5,754 rides over 24 hours
- Ride dates from Sep 2025 to Oct 2026, more than the 12 months needed

Cleaning rules applied:
- Kept only rides starting between Nov 1, 2025 and Oct 31, 2026 (646,167 rows removed)
- Removed rides under 1 minute (159,672 within the window), likely false starts or docking
errors
- Removed rides over 24 hours (5,135 within the window), likely lost or unreturned bikes
- Removed duplicate ride IDs
- Kept rides with missing station names (mostly dockless rides) and excluded them only
from the station analysis
- Created new columns: ride length (minutes), day of week, month, start hour, weekday/
weekend

**Result**: 6,129,488 rows remained (88.3% of the raw table). The 28 rows unaccounted for by the three rules above are consistent with duplicate ride IDs.

Validation checks (all passed):
- Exactly 12 months, with a plausible seasonal pattern (lowest in December and January, highest in July and August)
- Ride length between 1.0 and 1,439.95 minutes; zero duplicate ride IDs
- Only two rider types (member, casual) and two bike types (classic, electric); no blank
values
- No ride ends before it starts, and none start in the future
- Ride IDs are 16 characters in 87.8% of rows; the rest (14 to 19 characters) all fall in
October 2026 and are all unique. October was consistent with neighboring months on
ride length, casual share, and electric share.
- Ride length has a median of 9.4 minutes and a 99th percentile of 78.8 minutes, so
medians are reported alongside averages.

Core cleaning query:
```sql
  ```CREATE OR REPLACE TABLE `project-ffd17ee9-44fc-418f-
  a7c.cyclistic.trips_clean` AS
  SELECT
    ride_id, rideable_type, started_at, ended_at, start_station_name,
  member_casual,
 
    TIMESTAMP_DIFF(ended_at, started_at, SECOND) / 60.0 AS
ride_length_min,
    FORMAT_TIMESTAMP('%A', started_at)
    EXTRACT(DAYOFWEEK FROM started_at)
    FORMAT_TIMESTAMP('%B', started_at)
    FORMAT_TIMESTAMP('%Y-%m', started_at) AS year_month,
    EXTRACT(HOUR FROM started_at)         AS start_hour,
    IF(EXTRACT(DAYOFWEEK FROM started_at) IN (1, 7), 'Weekend',
  'Weekday') AS day_type
  FROM `project-ffd17ee9-44fc-418f-a7c.cyclistic.trips_raw`
  WHERE ride_id IS NOT NULL
    AND started_at IS NOT NULL
    AND ended_at IS NOT NULL
    AND member_casual IN ('member', 'casual')
    AND started_at >= TIMESTAMP('2025-11-01')
    AND started_at <  TIMESTAMP('2026-11-01')
    AND TIMESTAMP_DIFF(ended_at, started_at, SECOND) BETWEEN 60 AND
86400
  QUALIFY ROW_NUMBER() OVER (PARTITION BY ride_id ORDER BY
  started_at) = 1;
```

  
## 5. Analysis Summary and Key Findings

*Overall*. Members account for 64.7% of rides (3,967,597) and casual riders for 35.3% (2,161,891). Casual riders take longer trips: 18.0 minutes on average vs. 12.1 for members, and 11.1 vs. 8.7 at the median.

*Day of week*. Members ride most on Tuesday to Thursday (peaking at 647,022 rides on Tuesday), consistent with commuting. Casual riders ride most on Saturday (463,930 rides). Casual riders have a longer median ride than members on every day of the week.

*Weekday vs. weekend*. Weekends make up 37.6% of casual rides vs. 23.7% of member rides. Most casual rides (62.4%) still happen on weekdays, so casual riders are weekend-heavier than members, not weekend-only.

*Seasonality*. Casual ridership rises from 23,878 rides in January 2026 to 345,551 in July 2026 (about 14.5x). Member ridership varies from 109,371 in December to 511,009 in August (about 4.7x). Casual riders are about 18% of rides in January vs. about 41% in July.
AS day_of_week,
AS day_num,
AS month_name,

*Time of day*. Members show two commuting peaks, at 8 AM (287,266 rides) and 5 PM (426,342 rides). Casual riders build gradually to a single peak at 5 PM (204,138 rides), with only a small morning bump (77,412 rides at 8 AM). Casual riders take more rides than members between midnight and 3 AM.

*Bike type*. Electric bikes make up 75.4% of casual rides and 69.2% of member rides. Both groups prefer electric bikes, so bike type separates the groups far less than timing does.

*Ride length*. 57.3% of member rides last under 10 minutes vs. 44.9% of casual rides. Rides over 30 minutes are 13.1% of casual rides vs. 5.3% of member rides, and rides over 60 minutes are 3.8% vs. 0.6%. Most casual rides (about 87%) are still under 30 minutes, so the gap in average length comes mainly from a tail of long rides.

*Stations* (docked rides only). Casual riders' top start stations are leisure and tourist destinations along the lakefront:
1. Navy Pier (49,971)
2. DuSable Lake Shore Dr & Monroe St (28,234)
3. Michigan Ave & Oak St (20,702)
4. Millennium Park (17,011)
5. DuSable Lake Shore Dr & North Blvd (16,750)

*Interpretation*. Members appear to use the service for routine, weekday, commute-type trips all year. Casual use looks more leisure-oriented: concentrated on weekends, in warm months, in the afternoon and late evening, and at tourist destinations. The shared 5 PM peak suggests some casual riders may also be commuters, but the data has no user IDs, so this cannot be confirmed.


## 6. Visualizations

Dashboard: (https://datastudio.google.com/reporting/e8b9dc11-9390-4bce-a696-34259a463a7c)

 
## 7. Top Three Recommendations
1. Offer a seasonal or weekend-focused membership.
   
- **Finding**: Casual ridership is about 14.5x more seasonal (vs. 4.7x for members), and 37.6% of casual rides fall on weekends.
- **Action**: Launch a lower-cost seasonal pass (for example, April to October) or a weekend plan as a stepping stone to the annual membership.
- **Why**: A full-year membership may look poor value to riders who mostly ride in warm months and on weekends.

3. Target promotions at the top casual stations.
   
- **Finding**: Casual riders concentrate at leisure destinations, led by Navy Pier (49,971 rides).
- **Action**: Place membership offers (signage, QR codes) at these stations and run digital ads from spring through early autumn.
- **Why**: This reaches casual riders while they are already using the service. Station data covers docked rides only (about 79% of rides).

5. Pitch membership to commuter-like casual riders.
   
- **Finding**: 62.4% of casual rides happen on weekdays, and casual riders share the members' 5 PM peak.
- **Action**: Send email and in-app messages to frequent weekday casual riders showing how an annual pass compares with repeated single rides and day passes.
- **Why**: Some casual riders likely already ride like members. This is an inference, since the public data has no user IDs, so the targeting would rely on Cyclistic's own account data.


## 8. Limitations
- 20.8% of raw rides have no start station, so station findings describe docked rides only.
- Timestamps were used as recorded, with no time-zone adjustment.
- Only classic and electric bikes appear in the data, so the assistive bikes described in the
case study cannot be analyzed.
- There are no user IDs, pricing, or demographic data, so repeat riders and reasons for
choosing a pass cannot be measured.
- The 1-minute and 24-hour cutoffs are judgment calls.
- Results show associations and cannot prove why riders behave as they do.


## 9. Next Steps and Additional Data
- Pricing data, to test whether a seasonal pass would pay for itself
- A short survey of casual riders about why they don't join
- A/B tests of the proposed offers
- Repeat-rider data (privacy permitting) to identify frequent casual riders


## 10. Reproducibility Notes
- Data: Divvy Chicago trip data (public, licensed by the data provider: Coursera)
- Tables were created in the BigQuery sandbox, which expires tables after 60 days.
- All SQL is saved in the SQL folder in cyclistic_analysis.sql file.
