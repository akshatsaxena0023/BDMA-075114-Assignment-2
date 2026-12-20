# Assignment 2: Two Business Problems, Analysed With MongoDB Queries

**Course:** BDMA / DBMS | **Student:** [your name] | **Roll number:** [your roll number]
**Dataset:** Divvy bike-share trips, 1 to 7 November 2026 | **Tool:** MongoDB Compass (Atlas cluster, shell)

## 1. Objective and the two problems

This repository uses a real bike-share dataset, different from the retail dataset of Assignment 1, to investigate two distinct business problems with MongoDB queries and aggregation pipelines. For each problem it states the stakeholder, decision, population, period, metric and fields, shows runnable queries with their actual outputs, reconciles totals, and separates observations from assumptions and interpretations.

| Point | Problem 1: When should casual riders be targeted? | Problem 2: Which stations need rebalancing? |
|---|---|---|
| Background | Members give predictable revenue; casual riders pay per ride. | Stations where more trips start than end run short of bikes; the opposite fill up. |
| Stakeholder | Marketing / Membership Manager | Operations / Rebalancing Manager |
| Decision | On which days and time bands to show membership promotions | Which stations to prioritise for moving bikes |
| Population | All 128,843 trips for shares; 126,006 trips with `duration_flag` ok for durations | Trips with a recorded station: start side 104,838 trips, end side 103,468 trips (128,843 minus 24,005 and 25,375) |
| Period | 1 to 7 Nov 2026 | 1 to 7 Nov 2026 |
| Metrics | Casual share = casual trips / all trips in the day or time band (percent); average duration in minutes | Net flow = starts minus ends (trips); imbalance ratio = (starts minus ends) / (starts plus ends); only stations with at least 100 starts plus ends |
| Fields | `member_casual`, `started_dt`, `duration_sec`, `duration_flag` | `start_station_id`, `start_station_name`, `end_station_id`, `end_station_name` |
| Why MongoDB | Date operators and group-by in one pipeline | `$unionWith` joins start and end counts per station in one pipeline |

The two problems differ in question (when and who versus where), stakeholder, decision, metric and fields.

## 2. Dataset source and permission

| Item | Detail |
|---|---|
| Publisher and page | Divvy (Chicago bike share), historical trip data page: https://divvybikes.com/system-data (viewed 20 December 2026) |
| Licence | Data is provided according to the Divvy Data License Agreement, linked on the source page. Key conditions: [summarise the conditions from the agreement page; screenshot in `evidence/`] |
| File used | `202611-divvy-tripdata.csv`, 87.0 MB, downloaded 4 December 2026 (file creation date on the student's computer) |
| What one record represents | One anonymised bike trip: start and end time, start and end station, coordinates and rider type |
| Real or synthetic | Real observations published by the operator. No synthetic data was added |
| Time period of the file | Trips starting in November 2026 (448,494 trips; counted with a Python script outside Compass) |
| Scope analysed | Trips starting 1 to 7 November 2026 (Sunday to Saturday): 128,843 trips (28.7 percent of the file) |
| Reason for subset | Importing all 448,494 rows to a cloud cluster was too slow. The subset was made by filtering the real file on the start date only. Rows were not edited |
| Publisher processing (as stated on the page) | Trips are anonymised. Trips taken by staff while servicing the system are removed. Trips under 60 seconds are said to be removed (see cleaning log item 9 for what the data shows) |

The data file is **not** included in this repository. See `data/README.md` for how to download it and recreate the subset.

## 3. Repository contents

| Path | Content |
|---|---|
| `data/README.md`, `data/make_subset.py` | Download instructions and the script that makes the 1 to 7 Nov subset |
| `docs/dataset_source.md` | Source, licence, period, record meaning |
| `docs/data_dictionary.md` | Every field: meaning, type, units, allowed values, missing rule |
| `docs/cleaning_log.md` | Problems found, counts, actions, reasons, before and after |
| `queries/01_quality_checks.js` | Quality checks on the raw collection with expected results |
| `queries/02_cleaning_pipeline.js` | Creates `trips_clean` from `trips` |
| `queries/03_problem1.js` | Problem 1 pipelines with expected results |
| `queries/04_problem2.js` | Problem 2 pipelines with expected results |
| `evidence/` | Screenshots of the query outputs (list in `evidence/README.md`) |
| `report/` | Final report (PDF) |

## 4. Database and collection structure

- Database: `divvy_db`
- Collection `trips`: raw data as imported (128,843 documents, all fields stored as text). Kept unchanged as the raw version.
- Collection `trips_clean`: cleaned version created from `trips` by an aggregation with the stage `$out` (128,843 documents).

One document is one trip. The structure is flat, with no embedded sub-documents, because the source is naturally one table of trips. Each trip refers to its stations by station ID and name stored inside the trip (a denormalised reference). There is no separate stations collection, so a check for references with no matching entity does not apply. The relationship check that was run is name-to-ID consistency of stations (cleaning log item 11).

## 5. Setup and import

1. Create database `divvy_db` and collection `trips` in MongoDB (Atlas or local) with MongoDB Compass.
2. Download the data and make the subset as described in `data/README.md` (this gives `202611-divvy-tripdata_nov1-7.csv`).
3. In Compass open `trips`, choose Import data and select the subset CSV. Import all fields as **String** (in our run the coordinates were also stored as text, and the cleaning pipeline expects this) and tick "Ignore empty strings", so empty cells become absent fields.
4. Check: `db.trips.countDocuments({})` must return **128843**.

The connection string is never stored in this repository. Keep it in a local `.env` file, which is ignored by git.

## 6. Query execution order

Run in the MongoDB shell in Compass (database `divvy_db`), or with `mongosh "$MONGODB_URI" --file queries/<file>.js`.

1. `queries/01_quality_checks.js`: checks on the raw collection
2. `queries/02_cleaning_pipeline.js`: creates `trips_clean` and verifies it
3. `queries/03_problem1.js`: Problem 1
4. `queries/04_problem2.js`: Problem 2

## 7. Data dictionary (`trips_clean`)

| Field | Type | Meaning | Units / allowed values | Missing-value rule |
|---|---|---|---|---|
| `_id` | ObjectId | MongoDB internal identifier | n/a | never missing |
| `ride_id` | String | Trip identifier from the publisher | digits only | never missing (no duplicates found) |
| `rideable_type` | String | Type of bike | electric_bike, classic_bike | never missing |
| `started_dt` | Date | Trip start time, converted from text | as written in the file; timezone not stated by the publisher | never missing |
| `ended_dt` | Date | Trip end time | same as above | never missing |
| `start_station_name`, `start_station_id` | String | Start station | station name and ID | absent means no start station recorded (24,005 trips) |
| `end_station_name`, `end_station_id` | String | End station | station name and ID | absent means no end station recorded (25,375 trips) |
| `start_lat`, `start_lng` | Double | Start coordinates | degrees | never missing |
| `end_lat`, `end_lng` | Double | End coordinates | degrees | absent for 79 trips |
| `member_casual` | String | Rider type | member, casual | never missing |
| `duration_sec` | Double | `ended_dt` minus `started_dt` (derived by us) | seconds | never missing |
| `duration_flag` | String | Duration quality label (derived by us) | ok (60 s to 24 h), under_60s, over_24h, negative_ambiguous_dst | never missing |

The meaning of start and end coordinates is taken from the field names. It was not confirmed in a separate publisher document.

## 8. Data quality checks and cleaning log

Raw `trips`: 128,843 documents. Cleaned `trips_clean`: 128,843 documents. No document was deleted.

| # | Check | Problem found | Records affected | Action | Reason | Result after |
|---|---|---|---|---|---|---|
| 1 | Source and scope | Full file too large to import quickly | 319,651 of 448,494 rows left out | Kept trips starting 1 to 7 Nov 2026 | Import time | 128,843 rows |
| 2 | Missing values | `start_station_name` and `start_station_id` absent | 24,005 | Retained, field left absent | The trip is real even without a start station | 24,005 (unchanged) |
| 3 | Missing values | `end_station_name` and `end_station_id` absent | 25,375 | Retained | Same | 25,375 (unchanged) |
| 4 | Missing values | `end_lat` and `end_lng` absent | 79 | Retained | Excluded only from location work | 79 (unchanged) |
| 5 | Duplicates | Duplicate `ride_id` | 0 | None needed | Grouping by `ride_id` returned no group with more than one trip | 0 |
| 6 | Data types | Dates and coordinates were text after import | 128,843 dates; 128,843 start coordinates; 128,764 end coordinates | Converted to Date and Double | Needed for arithmetic and date functions | Types verified in Compass |
| 7 | Inconsistent text | Station names with leading or trailing spaces | 688 start names; 693 end names | Trimmed | Same station must not be counted as two | 0 and 0 |
| 8 | Plausibility of dates | End time earlier than start time | 249 (all on 1 Nov 2026, start and end both in clock hour 01) | Retained, flagged `negative_ambiguous_dst` | See note below | 249 flagged |
| 9 | Plausibility of durations | Duration under 60 seconds | 2,514 | Retained, flagged `under_60s` | The page says such trips were removed, but they are present. Kept and flagged for transparency | 2,514 flagged |
| 10 | Outliers | Duration over 24 hours | 74 | Retained, flagged `over_24h` | Large values are investigated, not deleted merely for being large | 74 flagged |
| 11 | Identifier consistency | One station name with two IDs: Clark St & Lake St (CHI00761 with 283 start trips, CHI02436 with 35) | 318 start trips | Retained; stations are keyed by ID | The cause is unknown, so merging would be a guess | 1 name with 2 IDs; no ID with 2 names |
| 12 | Coordinates | Zero or outside a rough Chicago-area box (latitude 41.6 to 42.1, longitude -88.0 to -87.4, our own approximation) | 0 | None needed | Checked with Python before import; Compass min and max of the raw text fields showed the same values | 0 |
| 13 | Categories | Spelling variants in `rideable_type` or `member_casual` | 0 | None needed | Group-by in Compass returned only the expected values | 0 |

Duration buckets reconcile with the collection total: 249 + 2,514 + 126,006 + 74 = 128,843.

**Note on item 8 (hypothesis, not proven).** All 249 negative durations start and end in clock hour 01 on 1 November 2026. Daylight saving time in Chicago ends on that date, so that hour occurs twice. Adding one hour (3,600 s) to these durations gives values between 93.325 s and 3,567.257 s, which is plausible for trips. The publisher does not state the timezone, so the trips were flagged and not corrected.

Baseline checks on the raw collection: total 128,843; missing start station 24,005; missing end station 25,375; missing `end_lat` 79. Missing start station occurs only for `electric_bike` (24,005 of 96,993), never for `classic_bike` (0 of 31,850). The cause is not known from the data.

## 9. Problem 1: analysis (`queries/03_problem1.js`)

### Query 1.1: casual share by day of week

```js
db.trips_clean.aggregate([
  { $group: { _id: { $dayOfWeek: "$started_dt" }, total: { $sum: 1 },
      casual: { $sum: { $cond: [ { $eq: [ "$member_casual", "casual" ] }, 1, 0 ] } } } },
  { $addFields: { casual_pct: { $round: [ { $multiply: [ { $divide: [ "$casual", "$total" ] }, 100 ] }, 2 ] } } },
  { $sort: { _id: 1 } }
])
```

Stage order: `$group` builds one group per day (1 = Sunday to 7 = Saturday) and counts all trips and casual trips; `$addFields` computes casual trips divided by all trips times 100; `$sort` orders by day. Numerator: casual trips. Denominator: all trips that day. Unit: percent.

| Day | `_id` | Total trips | Casual trips | Casual share (%) |
|---|---|---|---|---|
| Sunday (1 Nov) | 1 | 18,314 | 7,552 | 41.24 |
| Monday | 2 | 19,406 | 4,687 | 24.15 |
| Tuesday | 3 | 22,622 | 5,591 | 24.71 |
| Wednesday | 4 | 20,600 | 4,807 | 23.33 |
| Thursday | 5 | 15,693 | 3,658 | 23.31 |
| Friday | 6 | 15,716 | 4,413 | 28.08 |
| Saturday (7 Nov) | 7 | 16,492 | 6,263 | 37.98 |

Reconciliation: totals add to 128,843 and casual trips add to 36,971.

### Query 1.2: casual share by time band

```js
db.trips_clean.aggregate([
  { $group: { _id: { $switch: { branches: [
        { case: { $lt: [ { $hour: "$started_dt" }, 6 ] },  then: "1_00-05" },
        { case: { $lt: [ { $hour: "$started_dt" }, 10 ] }, then: "2_06-09" },
        { case: { $lt: [ { $hour: "$started_dt" }, 16 ] }, then: "3_10-15" },
        { case: { $lt: [ { $hour: "$started_dt" }, 20 ] }, then: "4_16-19" }
      ], default: "5_20-23" } },
      total: { $sum: 1 }, casual: { $sum: { $cond: [ { $eq: [ "$member_casual", "casual" ] }, 1, 0 ] } } } },
  { $addFields: { casual_pct: { $round: [ { $multiply: [ { $divide: [ "$casual", "$total" ] }, 100 ] }, 2 ] } } },
  { $sort: { _id: 1 } }
])
```

`$hour` returns the hour as written in the file (no timezone option was applied). The band edges (06, 10, 16, 20) are conventional day-part boundaries chosen by the analyst, not derived from the data.

| Time band | Total trips | Casual trips | Casual share (%) |
|---|---|---|---|
| 00:00 to 05:59 | 8,188 | 4,144 | 50.61 |
| 06:00 to 09:59 | 26,892 | 5,628 | 20.93 |
| 10:00 to 15:59 | 42,563 | 13,384 | 31.45 |
| 16:00 to 19:59 | 38,586 | 9,755 | 25.28 |
| 20:00 to 23:59 | 12,614 | 4,060 | 32.19 |

Reconciliation: totals add to 128,843 and casual trips add to 36,971, equal to Query 1.1.

### Query 1.3: average trip duration by rider type

```js
db.trips_clean.aggregate([
  { $match: { duration_flag: "ok" } },
  { $group: { _id: "$member_casual", trips: { $sum: 1 }, avg_sec: { $avg: "$duration_sec" } } },
  { $addFields: { avg_min: { $round: [ { $divide: [ "$avg_sec", 60 ] }, 2 ] } } }
])
```

The filter keeps only trips with a plausible duration (60 seconds to 24 hours). The lower limit follows the publisher's own stated rule; the upper limit is a round-number cap chosen by the analyst.

| Rider type | Trips | Average duration (min) |
|---|---|---|
| member | 90,172 | 10.89 |
| casual | 35,834 | 13.33 |

Reconciliation: 90,172 + 35,834 = 126,006, equal to the ok bucket.

### Findings (facts from the outputs)

- Casual share is highest on Sunday (41.24 percent) and Saturday (37.98 percent). Monday to Thursday are between 23.31 and 24.71 percent and Friday is 28.08 percent.
- By time band, the casual share is highest between 00:00 and 05:59 (50.61 percent) but that band has only 8,188 trips. The lowest share is 06:00 to 09:59 (20.93 percent).
- The largest number of casual trips falls in 10:00 to 15:59 (13,384). Derived from the outputs, this is 36.2 percent of all 36,971 casual trips.
- Derived from the outputs, Saturday and Sunday contain 13,815 casual trips (37.4 percent of casual trips) while holding 34,806 trips (27.0 percent of all trips).
- Casual trips last on average 13.33 minutes against 10.89 for members, about 2.4 minutes (22 percent) longer.

### Interpretation (not proven)

The weekend and midday concentration of casual trips is consistent with leisure use, and the low casual share from 06:00 to 09:59 on a weekday-heavy week is consistent with members using the service for commuting. The data contains no trip purpose, so this is a reading of the pattern, not a finding.

## 10. Problem 2: analysis (`queries/04_problem2.js`)

### Query 2.1: starts minus ends per station

```js
db.trips_clean.aggregate([
  { $match: { start_station_id: { $exists: true } } },
  { $group: { _id: "$start_station_id", name: { $first: "$start_station_name" }, starts: { $sum: 1 } } },
  { $unionWith: { coll: "trips_clean", pipeline: [
      { $match: { end_station_id: { $exists: true } } },
      { $group: { _id: "$end_station_id", name: { $first: "$end_station_name" }, ends: { $sum: 1 } } } ] } },
  { $group: { _id: "$_id", name: { $max: "$name" }, starts: { $sum: "$starts" }, ends: { $sum: "$ends" } } },
  { $addFields: { total: { $add: [ "$starts", "$ends" ] }, net: { $subtract: [ "$starts", "$ends" ] } } },
  { $match: { total: { $gte: 100 } } },
  { $addFields: { ratio: { $round: [ { $divide: [ "$net", "$total" ] }, 3 ] } } },
  { $facet: {
      qualifying_stations: [ { $count: "n" } ],
      most_starts_over_ends: [ { $sort: { net: -1 } }, { $limit: 5 } ],
      most_ends_over_starts: [ { $sort: { net: 1 } }, { $limit: 5 } ] } }
])
```

Stage order: the first `$match` and `$group` count trips starting at each station; `$unionWith` appends the count of trips ending at each station; the second `$group` merges both counts per station ID; `$addFields` computes total and net; the threshold `$match` keeps stations with at least 100 starts plus ends; the ratio is net divided by total; `$facet` returns the count of qualifying stations and the two top-five lists in one result. Numerator of the ratio: starts minus ends. Denominator: starts plus ends. Unit: trips for net, a fraction for the ratio.

Threshold justification: with very few trips, a difference of one or two trips produces a large ratio that is not meaningful. 100 is a round-number minimum chosen by the analyst. How the ranking would change at other thresholds was not tested (see limitations). The query returned **522** qualifying stations.

Stations with more starts than ends (bikes may run short):

| Station (ID) | Starts | Ends | Total | Net | Ratio |
|---|---|---|---|---|---|
| DuSable Lake Shore Dr & Monroe St (CHI00374) | 393 | 327 | 720 | +66 | 0.092 |
| LaSalle Dr & Huron St (CHI00640) | 288 | 239 | 527 | +49 | 0.093 |
| Kingsbury St & Kinzie St 1 (CHI00299) | 573 | 530 | 1,103 | +43 | 0.039 |
| Wells St & Hubbard St (CHI00332) | 649 | 612 | 1,261 | +37 | 0.029 |
| Desplaines St & Kinzie St (CHI00517) | 507 | 472 | 979 | +35 | 0.036 |

Stations with more ends than starts (docks may fill up):

| Station (ID) | Starts | Ends | Total | Net | Ratio |
|---|---|---|---|---|---|
| Canal St & Adams St (CHI01743) | 320 | 356 | 676 | -36 | -0.053 |
| Canal St & Madison St (CHI00498) | 668 | 699 | 1,367 | -31 | -0.023 |
| Clinton St & Washington Blvd 2 (CHI02196) | 556 | 586 | 1,142 | -30 | -0.026 |
| Logan Blvd & Elston Ave (CHI00410) | 79 | 101 | 180 | -22 | -0.122 |
| Riverside Plaza & Adams St (CHI02193) | 265 | 283 | 548 | -18 | -0.033 |

### Query 2.2: reconciliation of the station population

```js
db.trips_clean.aggregate([{ $group: { _id: null,
  starts: { $sum: { $cond: [ { $ifNull: [ "$start_station_id", false ] }, 1, 0 ] } },
  ends:   { $sum: { $cond: [ { $ifNull: [ "$end_station_id", false ] }, 1, 0 ] } } } }])
```

The query counts trips that have a recorded start station and trips that have a recorded end station across the whole collection. It returned 104,838 starts and 103,468 ends. These equal 128,843 minus 24,005 and 128,843 minus 25,375, so the population used in Problem 2 agrees with the missing-value counts in the cleaning log. The 522 ranked stations are those within these totals that have at least 100 starts plus ends.

### Findings (facts from the outputs)

- Imbalances are small in absolute terms: the largest net is +66 trips over seven days (DuSable Lake Shore Dr & Monroe St, 9.2 percent of its 720 trips) and the largest negative net is -36 (Canal St & Adams St, -5.3 percent).
- Ranking by net favours busy stations; ranking by ratio favours smaller ones. Among the listed stations the largest ratio in magnitude is Logan Blvd & Elston Ave (-0.122, net -22 on 180 trips).
- Three of the five stations with more ends than starts have Canal St, Clinton St or Riverside Plaza in the name. This is an observation about names, not a tested geographic pattern.

### Interpretation (not proven)

A positive net means more recorded trips began than ended at the station during the week. It does not prove that bikes ran out, because trips by staff moving bikes are removed by the publisher (as stated on the source page) and trips without a recorded station are excluded.

## 11. Recommendations (based on the outputs above)

1. Problem 1: run membership promotions on weekends and between 10:00 and 15:59, where the highest share and number of casual trips occur. Treat 00:00 to 05:59 as low priority despite its 50.61 percent casual share, because it holds only 8,188 trips.
2. Problem 1: casual trips are longer on average, so offers that suit longer leisure rides may fit casual riders better. This is an idea to test, not a result.
3. Problem 2: monitor the ten listed stations first, starting with DuSable Lake Shore Dr & Monroe St (start-heavy) and Canal St & Adams St (end-heavy). Because the imbalances are modest in one week, collect more weeks before committing to permanent rebalancing routes.

## 12. Limitations and assumptions

**Assumptions**
- Timestamps are treated as local time as written in the file; `$hour` and `$dayOfWeek` use them without timezone conversion.
- Casual share is computed on trips, not on distinct riders (the data has no rider ID).
- Start and end coordinate fields are assumed to mean what their names say.

**Limitations**
- Only seven days are analysed, so each weekday appears once. Weekday patterns cannot be separated from one-off events. For example, 1 November includes the daylight-saving change, and 3 November 2026 was a US general election day; whether either affected usage was not tested.
- Station analysis excludes the 24,005 start trips and 25,375 end trips without a station (about 19 and 20 percent of trips). All missing start stations are electric bikes, so electric bike usage is under-represented in Problem 2.
- Durations around the daylight-saving change may be off by one hour. The average duration compares means, which are sensitive to long trips; medians were not computed.
- The 100-trip threshold and the time-band boundaries are analyst choices; sensitivity to other values was not tested.
- The coordinate range check used our own rough Chicago-area box and was done with Python before import. It was not repeated on `trips_clean`.
- The cause of the 2,514 trips under 60 seconds, of the missing stations and of the two IDs for Clark St & Lake St is not known from the data.
- The full-file count (448,494) and the distinct station count come from a Python script, not from Compass.

## 13. Conclusion

Using a real, documented bike-share dataset, the cleaning log records every problem found with counts, actions and reasons, and no record was deleted. Problem 1 shows that casual riders are concentrated on weekends and at midday and ride longer on average. Problem 2 shows that station imbalances in this week are modest, and identifies ten stations to monitor. All totals were reconciled against the cleaned collection, and the conclusions are limited by the one-week scope and by trips without station information.

## 14. Evidence screenshots (in `evidence/`)

1. `01_source_page.png`, `02_licence_page.png`: Divvy system-data page and Data License Agreement
2. `03_import_count.png`: `trips` with 128,843 documents
3. `04_missing_and_duplicates.png`: counts 128843, 24005, 25375, 79 and the empty duplicate check
4. `05_duration_buckets.png`: 249, 2514, 126006, 74
5. `06_dst_check.png`: negative trips on 2026-11-01 and the hour check (93.325 and 3567.257)
6. `07_clean_types_whitespace.png`: type checks and whitespace 688 to 0, 693 to 0
7. `08_clark_st_lake_st.png`: one name with two IDs (283 and 35)
8. `09_problem1_outputs.png`: Queries 1.1, 1.2, 1.3
9. `10_problem2_outputs.png`: Query 2.1 and Query 2.2

## 15. Requirement checklist

| Requirement from the assignment | Where covered |
|---|---|
| Source, permission or licence, period, record meaning | Section 2 |
| Field definitions and relationships | Sections 4 and 7 |
| Quality checklist and cleaning evidence | Section 8 |
| Two problems with stakeholder, decision, population, period, metric, fields | Section 1 |
| Filters, counts, grouping and multi-stage pipelines with stage order, numerator, denominator, units and thresholds | Sections 9 and 10 |
| Runnable queries with outputs and reconciliation | Sections 8, 9 and 10 |
| Finding, business meaning, recommendation, limitations; observations separate from assumptions | Sections 9 to 12 |
