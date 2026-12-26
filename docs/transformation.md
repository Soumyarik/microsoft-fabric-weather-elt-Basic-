# Data transformations

## Bronze → Silver

- Read all `.json` files from `LH_Bronze/Files/bronze_weather` using Dataflow Gen2 Combine Files.
- Expand the JSON `current` object.
- Map `current.time` → `Observation_Time`, `current.interval` → `Interval_Seconds`, `current.temperature_2m` → `Temperature_C`, `current.relative_humidity_2m` → `Humidity_Percent`, `current.rain` → `Rain_mm`.
- Add `City = "KOLKATA"`.
- Convert data types and remove duplicates using `(City, Observation_Time)`.
- Replace `LH_Silver.dbo.silver_weather` after checking mappings.

## Silver → Gold

- Derive `Observation_Date` from `Observation_Time`.
- Group by `City` and `Observation_Date`.
- Compute Average/Max/Min Temperature, Average Humidity, Sum Rainfall, and Count Rows.
- Replace `LH_Gold.dbo.gold_weather_summary`.

## Validation

- Confirm new JSON files after pipeline runs.
- Confirm no duplicate `(City, Observation_Time)` keys in Silver.
- Check `City` and `Rain_mm` mappings for nulls.
- Check timestamp timezone semantics before comparing days.
- Confirm Gold counts reconcile with Silver per date.
