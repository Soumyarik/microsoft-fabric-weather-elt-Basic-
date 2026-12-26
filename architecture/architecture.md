# Logical data architecture

```mermaid
flowchart LR
  API[Open-Meteo Forecast API] --> HTTP[Fabric Copy Data - HTTP GET]
  HTTP --> B[(LH_Bronze: timestamped JSON)]
  B --> DF1[Dataflow Gen2: combine, flatten, clean, deduplicate]
  DF1 --> S[(LH_Silver: silver_weather Delta)]
  S --> DF2[Dataflow Gen2: daily Group By]
  DF2 --> G[(LH_Gold: gold_weather_summary Delta)]
  G -. future .-> BI[Power BI]
```

**Current pattern:** scheduled batch; Bronze keeps snapshots; Silver and Gold are full-refresh Replace tables. Power BI is a planned extension, not a completed component.
