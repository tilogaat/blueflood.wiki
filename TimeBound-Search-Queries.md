**TL;DR** - We use time-based ES indexes to write metrics and we use an ES alias for reading metrics.

Long proposal: 

The idea is from logstash. Logstash writes logs to indexes that are timebased eg. logs_2014-10-24

We adopt the same technique for writing metrics too. We write metrics to an index that gets rotated monthly, for example : all metrics seen in Aug 2015 will be written to metrics_metadata-082015 and all metrics seen in Sept will be written to metrics_metadata-092015. 

We then add an alias: metrics_last_3_months that will point to metrics_metadata-082015 and metrics_metadata-092015, metrics_metadata-102015. For reading, we will just use metrics_last_3_months. I have used monthly granularities, but we can adjust the granularity to coarser or finer as and when required. 

This is the change in BF that can be used to create monthly indexes:
https://github.com/rackerlabs/blueflood/commit/98d8d949e99a287718170369918cf149704f2b9e

For the PoC, I used the above changes to add metrics to metric_metadata-72015 and metric_metadata-82015. In the following curl queries I am retrieving all the documents indexed in that index. The metrics 'tilo.example.metric.one,two,three' I added to both index -72015 and -82015

```
curl http://localhost:9200/metric_metadata-72015/_search 

{
    "took": 1,
    "timed_out": false,
    "_shards": {
        "total": 5,
        "successful": 5,
        "failed": 0
    },
    "hits": {
        "total": 3,
        "max_score": 1,
        "hits": [
            {
                "_index": "metric_metadata-72015",
                "_type": "metrics",
                "_id": "5405532:tilo.example.metric.one",
                "_score": 1,
                "_source": {
                    "tenantId": "5405532",
                    "metric_name": "tilo.example.metric.one"
                }
            },
            {
                "_index": "metric_metadata-72015",
                "_type": "metrics",
                "_id": "5405532:tilo.example.metric.two",
                "_score": 1,
                "_source": {
                    "tenantId": "5405532",
                    "metric_name": "tilo.example.metric.two"
                }
            },
            {
                "_index": "metric_metadata-72015",
                "_type": "metrics",
                "_id": "5405532:tilo.example.metric.three",
                "_score": 1,
                "_source": {
                    "tenantId": "5405532",
                    "metric_name": "tilo.example.metric.three"
                }
            }
        ]
    }
}
```

```
curl http://localhost:9200/metric_metadata-82015/_search

{
    "took": 1,
    "timed_out": false,
    "_shards": {
        "total": 1,
        "successful": 1,
        "failed": 0
    },
    "hits": {
        "total": 6,
        "max_score": 1,
        "hits": [
            {
                "_index": "metric_metadata-82015",
                "_type": "metrics",
                "_id": "5405532:amogh.example.metric.one",
                "_score": 1,
                "_source": {
                    "tenantId": "5405532",
                    "metric_name": "amogh.example.metric.one"
                }
            },
            {
                "_index": "metric_metadata-82015",
                "_type": "metrics",
                "_id": "5405532:amogh.example.metric.two",
                "_score": 1,
                "_source": {
                    "tenantId": "5405532",
                    "metric_name": "amogh.example.metric.two"
                }
            },
            {
                "_index": "metric_metadata-82015",
                "_type": "metrics",
                "_id": "5405532:amogh.example.metric.three",
                "_score": 1,
                "_source": {
                    "tenantId": "5405532",
                    "metric_name": "amogh.example.metric.three"
                }
            },
            {
                "_index": "metric_metadata-82015",
                "_type": "metrics",
                "_id": "5405532:tilo.example.metric.one",
                "_score": 1,
                "_source": {
                    "tenantId": "5405532",
                    "metric_name": "tilo.example.metric.one"
                }
            },
            {
                "_index": "metric_metadata-82015",
                "_type": "metrics",
                "_id": "5405532:tilo.example.metric.two",
                "_score": 1,
                "_source": {
                    "tenantId": "5405532",
                    "metric_name": "tilo.example.metric.two"
                }
            },
            {
                "_index": "metric_metadata-82015",
                "_type": "metrics",
                "_id": "5405532:tilo.example.metric.three",
                "_score": 1,
                "_source": {
                    "tenantId": "5405532",
                    "metric_name": "tilo.example.metric.three"
                }
            }
        ]
    }
}
```

However, when we do a metrics list call, the metrics duplicated across the indices are de-duplicated by ES. 

```
http://localhost:20000/v2.0/5405532/metrics/search?query=*

[
    {
        "metric": "tilo.example.metric.two"
    },
    {
        "metric": "tilo.example.metric.three"
    },
    {
        "metric": "tilo.example.metric.one"
    },
    {
        "metric": "amogh.example.metric.one"
    },
    {
        "metric": "amogh.example.metric.two"
    },
    {
        "metric": "amogh.example.metric.three"
    }
]
```

Also, we can use templates to configure the indexes that will be created on the fly by Blueflood and using the template we can automatically add the new indexes to the required aliases. The following example adds all metric_metadata-* indexes to the alias metrics_last_3_months. However, deleting the indexes periodically (every 3 months in this example), will not be done by the template. 

```
curl http://localhost:9200/_template/metrics-test -X PUT -d '{
  "template": "metric_metadata-*", 
  "order":    1, 
  "settings": {
    "number_of_shards": 1 
  },
  "mappings": {
    "_default_": { 
      "_all": {
        "enabled": false
      }
    }
  },
  "aliases": {
    "metrics_last_3_months": {} 
  }
}'
```

**Todo:**

1. Rather than BF manually sharding the indexes by time, it will be great if we can include a timestamp in the document and ES automatically figures out that it needs to be written to a particular index.
2. We can support range for metrics list with some more code in BF. 
```
/search?query=*&from=141329000&to=141400000
```
Internally in BF, we can do a Range to Resolution mapping and return lists weekly, monthly, 3 months, 6 months, a year etc 

**References:**

1. https://www.elastic.co/guide/en/elasticsearch/guide/current/time-based.html
2. https://www.elastic.co/guide/en/elasticsearch/guide/current/index-templates.html
