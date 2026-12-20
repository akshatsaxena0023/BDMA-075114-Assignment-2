# Assignment 2: Two Business Problems, Analysed With MongoDB Queries

Student: [your name] | Roll number: [your roll number] | Course: BDMA

## 1. The two problems
| ID | Problem | Stakeholder | Decision |
|---|---|---|---|
| P1 | When and how do casual riders use bikes compared with members? | Marketing / Membership Manager | Which days and time bands to show membership promotions |
| P2 | Which stations have the largest imbalance between trips starting and ending? | Operations / Rebalancing Manager | Which stations to prioritise for rebalancing bikes |

Both use the same cleaned collection but ask different questions (when and who, versus where).

## 2. Data source
- Source: Divvy (Chicago bike share), historical trip data, https://divvybikes.com/system-data
- Licence: provided according to the Divvy Data License Agreement linked on that page. Key conditions: [write 2-3 lines from the agreement]
- File used: `202611-divvy-tripdata.csv` (November 2026, 448,494 trips, 87 MB). Real observations, not synthetic.
- Scope analysed: trips starting 1 to 7 November 2026, 128,843 trips (the full file was too slow to import to the cloud cluster).
- One record = one anonymised bike trip.
- The data file is **not** included in this repository. See `data/README.md` for how to download it and recreate the subset.

## 3. Folder contents
| Path | Content |
|---|---|
| `data/README.md`, `data/make_subset.py` | Download instructions and the script that makes the 1-7 Nov subset |
| `docs/dataset_source.md` | Source, licence, period, record meaning |
| `docs/data_dictionary.md` | Every field: meaning, type, units, allowed values, missing rule |
| `docs/cleaning_log.md` | Problems found, counts, actions, reasons, before/after |
| `queries/01_quality_checks.js` | Quality checks on the raw collection with expected results |
| `queries/02_cleaning_pipeline.js` | Creates `trips_clean` from `trips` |
| `queries/03_problem1.js` | P1 pipelines with expected results |
| `queries/04_problem2.js` | P2 pipelines with expected results |
| `evidence/` | Screenshots of the query outputs (see `evidence/README.md`) |
| `report/` | Final report (PDF) |

## 4. Setup and import
1. Create database `divvy_db` and collection `trips` in MongoDB (Atlas or local) using MongoDB Compass.
2. In Compass open `trips`, choose Import data, select the subset CSV made by `data/make_subset.py`.
3. In the import preview set these types: `ride_id`, `started_at`, `ended_at` as String; `start_lat`, `start_lng`, `end_lat`, `end_lng` set to Double (in our run they were stored as String, which the cleaning pipeline converts); all other fields String. Tick "Ignore empty strings" so empty cells become absent fields.
4. Check: `db.trips.countDocuments({})` must return **128843**.

The connection string is never stored in this repository. Keep it in a local `.env` file (ignored by git).

## 5. Query execution order
Run in the MongoDB shell in Compass (select `divvy_db`), or with `mongosh "$MONGODB_URI" --file queries/<file>.js`.
1. `queries/01_quality_checks.js` (raw collection checks)
2. `queries/02_cleaning_pipeline.js` (creates `trips_clean`)
3. `queries/03_problem1.js`
4. `queries/04_problem2.js`

## 6. Expected results (from our actual runs)
- Raw `trips`: 128,843 documents. Missing start station 24,005; missing end station 25,375; missing end_lat 79; duplicate ride_id 0.
- Duration buckets: negative 249; under 60 s 2,514; normal 126,006; over 24 h 74 (total 128,843).
- `trips_clean`: 128,843 documents; extra-space station names 688 start and 693 end in raw, 0 after cleaning.
- P1: casual share is 41.24 percent on Sunday and 37.98 percent on Saturday against 23.31 to 28.08 percent on weekdays; casual trips average 13.33 min against 10.89 min for members.
- P2: 522 stations have at least 100 starts plus ends; largest net is +66 (DuSable Lake Shore Dr & Monroe St) and -36 (Canal St & Adams St). Start-side total 104,838 and end-side total 103,468.

Full numbers and interpretation are in `report/`.

## 7. Limitations (short)
- One week only, so each weekday appears once; one-off events cannot be separated from patterns.
- Trips without a station (about 19 percent start, 20 percent end, all start-missing are electric bikes) are excluded from P2.
- The publisher does not state the timezone. 249 trips with end before start (all on 1 Nov 2026, clock hour 01) were flagged, not corrected. The daylight-saving explanation is a hypothesis.
- Thresholds (100 trips per station, time-band edges, 24 h duration cap) are analyst choices; sensitivity was not tested.
