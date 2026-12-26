# Microsoft Fabric Weather ELT Pipeline

**Portfolio project | Microsoft Fabric | Data Factory | Dataflow Gen2 | OneLake | Delta Lake**

A scheduled, low-code weather ELT solution that collects Open-Meteo current weather data for Kolkata, retains raw JSON snapshots, transforms them into a clean Silver Delta table, and builds daily Gold summaries.

![Architecture illustration](architecture/overview.png)

> Visual in this file was generated with Microsoft Copilot. This is a conceptual illustration, not a screenshot of Fabric.

## Business problem
Build an automated weather history dataset from periodic API responses and provide daily temperature, humidity, and rainfall summaries. This project uses scheduled **batch** ingestion, not real-time streaming.

## Architecture

1. **Open-Meteo Forecast API** (`GET`, anonymous) provides current weather JSON for Kolkata.
2. **PL_Weather_API_Ingestion** uses Fabric Copy Data with an HTTP source, saving a timestamped JSON file to `LH_Bronze/Files/bronze_weather/`.
3. **DF_Weather_Bronze_To_Silver** uses Power Query / Dataflow Gen2 to combine all files in the folder, flatten `current`, type columns, add city, and deduplicate by `City` + `Observation_Time`.
4. **LH_Silver.dbo.silver_weather** stores cleaned Delta rows, currently rebuilt with **Replace** on refresh.
5. **DF_Weather_Silver_To_Gold** groups by city and observation date to calculate daily summaries.
6. **LH_Gold.dbo.gold_weather_summary** holds reporting-ready aggregates.
7. **PL_Weather_Master** invokes ingestion, then Silver, then Gold via success dependencies; scheduled approximately every 30 minutes.

See [technical architecture](architecture/architecture.md) and [orchestration](architecture/orchestration.md).

## Fabric items

| Item | Purpose |
|---|---|
| `WS_Weather_ELT_Project` | Workspace |
| `LH_Bronze` | Raw JSON files |
| `LH_Silver` | Cleaned weather observations |
| `LH_Gold` | Daily summary table |
| `PL_Weather_API_Ingestion` | HTTP API to Bronze |
| `PL_Weather_Master` | End-to-end orchestration |
| `DF_Weather_Bronze_To_Silver` | JSON flattening, cleaning, deduplication |
| `DF_Weather_Silver_To_Gold` | Daily aggregation |

## API

Official source: [Open-Meteo](https://open-meteo.com/en/docs). Example request:

`https://api.open-meteo.com/v1/forecast?latitude=22.5726&longitude=88.3639&current=temperature_2m,relative_humidity_2m,rain&timezone=auto`

The precise request in Fabric should be checked against the actual HTTP connection. The sample above explicitly includes rain, which appeared in the user's collected records.

## Silver schema

`City` (text), `Observation_Time` (datetime), `Interval_Seconds` (integer), `Temperature_C` (decimal), `Humidity_Percent` (integer), `Rain_mm` (decimal).

## Gold schema

`City`, `Observation_Date`, `Avg_Temperature`, `Max_Temperature`, `Min_Temperature`, `Avg_Humidity`, `Total_Rainfall`, `Observation_Count`.

## Observed sample output

| Date | Avg temp °C | Max °C | Min °C | Avg humidity % | Rain mm | Count |
|---|---:|---:|---:|---:|---:|---:|
| 2026-12-23 | 18.4 | 18.4 | 18.4 | 82 | 0 | 1 |
| 2026-12-24 | 18.0 | 18.0 | 18.0 | 82 | 0 | 1 |
| 2026-12-25 | 20.2478 | 24.9 | 15.9 | 72.1522 | 0 | 46 |
| 2026-12-26 | 20.4581 | 25.6 | 16.7 | 74.0968 | 0 | 31 |

Values provided from the project's Gold output; December 26 was a partial day when captured.

## How to reproduce

1. Create a Fabric-enabled workspace and three Lakehouses named above.
2. Configure an HTTP connection to the Open-Meteo endpoint with anonymous authentication.
3. Create a Copy Data activity writing JSON into `LH_Bronze/Files/bronze_weather` with a dynamic filename such as `@concat('weather_kolkata_',formatDateTime(utcNow(),'yyyyMMdd_HHmmss'),'.json')`.
4. Create the Bronze-to-Silver Dataflow Gen2 using the folder connector / Combine Files and the transformations described in [docs/transformation.md](docs/transformation.md).
5. Configure a **Replace** destination for `LH_Silver.dbo.silver_weather`; avoid having two queries write to the same table.
6. Create a second Dataflow Gen2 grouping Silver by `City` and `Observation_Date`; write to `LH_Gold.dbo.gold_weather_summary` using Replace.
7. Create the master pipeline with Invoke Pipeline and two Dataflow activities linked by success dependencies.
8. Test end-to-end, then enable a 30-minute schedule and monitor runs.

**Note:** This repository is documentation and sample data. Add your real Fabric item definitions under `fabric_exports/` after exporting or synchronizing them. It does not contain executable exports from your tenant.

## Known limitations / next improvements

- Silver and Gold currently use full refresh (Replace), **not incremental loading**.
- The Bronze folder accumulates timestamped snapshots; multiple files may contain the same observation time.
- Deduplication by city and observation timestamp may retain an arbitrary record if duplicates disagree.
- Open-Meteo's local timestamps (`timezone=auto`) require careful timezone handling; check whether the Lakehouse renders a `Z` suffix without a true UTC conversion.
- Daily rainfall sums require non-overlapping observation intervals.
- Future work: watermark / processed-file log, Delta MERGE, PySpark, retries, validation, monitoring, and Power BI.

## Screenshots and security

See [screenshots/README.md](screenshots/README.md). Remove connection details, secrets, tokens, tenant IDs, workspace IDs, and personal information before uploading screenshots or exported definitions to a public repository.

## Attribution

Weather data: [Open-Meteo](https://open-meteo.com/), subject to its attribution and usage terms. Architecture illustration generated with Microsoft Copilot.
