Json that works for ingestion:

```
curl -i -X POST 'http://localhost:19000/v2.0/tgstd/ingest/aggregated' -d \
'{
    "tenantId": "tgstd",
    "timestamp": 111111111,
    "gauges": [
        {
            "name": "gauge_name",
            "value": 42
        },
        {
            "name": "another_gauge",
            "value": 4343
        }
    ]
}'
```
