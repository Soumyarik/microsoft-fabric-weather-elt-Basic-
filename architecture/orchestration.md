# Pipeline orchestration

```mermaid
flowchart TD
  Schedule[30-minute schedule] --> Master[PL_Weather_Master]
  Master --> Invoke[Invoke PL_Weather_API_Ingestion]
  Invoke -->|Success| Silver[Run DF_Weather_Bronze_To_Silver]
  Silver -->|Success| Gold[Run DF_Weather_Silver_To_Gold]
  Invoke -->|Failure| Stop1[Stop / inspect monitoring]
  Silver -->|Failure| Stop2[Stop / inspect monitoring]
```

Only the master pipeline should be scheduled to avoid duplicate runs. Verify that the Invoke activity waits for completion. Retry and alerting configuration are future improvements.
