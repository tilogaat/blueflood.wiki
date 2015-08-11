**Current Problem** - Currently the metrics list call to Blueflood returns all the metrics sent by the tenant since the beginning of time. It is really confusing to the user because metrics turn obsolete as soon as the servers and entities associated with them are deleted. Also, some of our users have dashboard that need to display the status of only the most recent metrics. They have to manually filter out the metrics on their own. 

Long proposal: 
Our ultimate aim is to support metrics list by time, eg. /search?query=*&from=141329000&to=141400000

As a first step, we need to associate metric name indices with time-ranges in ElasticSearch. 

We use time-based ES indexes to write metrics and we use an ES alias for reading metrics.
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



------------------------------------

Hey there Tilo,

Thanks for throwing this out there, it’s a very good discussion.

1. I think this doc would do well to describe the problem we’re trying to solve.  If you put something after the tl;dr like: “currently, when you execute a metrics list call you get back a list of metrics since the dawn of time.  Particularly when a customer creates and deletes servers or other entities often, this will be a long list of obsolete information.”
1. In addition, I think what you’re describing is an initial step in the process towards the eventual goal of user-specified date ranges.  It would be good to call that out at some point early.  I only figured this out from your to-do’s at the end.
1. A three-month alias is probably ok as a first step, but it can be a little misleading, no?  On October 1st, that query will return two months + one day of metric names.  For most customers, it’s probably more or less the same list as on September 30th, but for others it might be confusing.  Instead of a 90-day moving window, we’re giving them a sudden drop-off and slow build-up of metrics names.  If I was really paying attention, I’d be a little confused.
1. Why shard by month?  Why not by day?  Is there a space concern or an optimization within ES that is better at a month?  To play devil’s advocate, once we add the ability to query for a date range in BF, people will select ranges that are on the borders of months often, potentially doubling or, in the worst case, tripling the number of potential matches.  It’s not a crippling concern, but I wonder whether we should just follow logstash’s lead here and index daily
1. In terms of deleting the index, I understand that we’d still use curator or set up some process ourselves, but I was wondering about the alias: do we have to remove old indexes from the alias as well?  Like, on October 1st, do we have to update the metrics_last_3_months alias so that it DOESN’T have the July index anymore?

Anyway, some thoughts to kick off the discussion.

-Alex