## Raw metric - 
Also known as a gauge, is the simplest type of a metric. It can be simply stored as is. It's value may  increase or decrease. It's a value collected at a given point of time. It can be an integer or a double(float). Common examples of gauges are temperature at a given point of time, memory consumed etc. 

## Pre-Aggregated Metrics - 
They are a collection of values. Blueflood has to store a collection of several numbers in full resolution. Also, each of them are possibly rolled up differently. Blueflood does not use the same serialization for pre-ag metrics as raw metrics. Statsd and Collectd Metrics are ingested and treated as Pre-Ag metrics. (Should they be?)

(The word pre-ag metrics is too long, should we move to aggregated metrics or more simply compound metrics?)

# Graphite - 
Graphite has no concept of pre-aggregated metrics. In the graphite backend for statsd, each and every value is taken separate from the collection and posted as a gauge to the backend.  
Question: Should BF maintain this semantic difference with Graphite? Is it possible to do more interesting things with pre-ag metrics since BF has more context for the metric. If we do not have parity with Graphite, the Grafana finder needs to do some extra work to provide that parity. 

# Statsd Metrics -

## Counters:
```
sample_counter:1|c

sample_counter:1|c
```
In this example, on flush, the  value of sample_counter that will be sent to the backend will be 1+1=2. The value of sample_counter will be reset to 0 after the flush. 


## Timers:
```
sample_timer:320|ms
```
In this example, it took 320 ms to complete some action for the sample_timer.
For a timer, StatsD figures out percentiles, average (mean), standard deviation, sum, lower and upper bounds for the flush interval. The percentile threshold can be tweaked with config.percentThreshold.

The percentile threshold can be a single value, or a list of values, and will generate the following list of stats for each threshold. In the following example, 90 is the percentile value:

stats.timers.sample_timer.mean_90
stats.timers.sample_timer.upper_90
stats.timers.sample_timer.sum_90 


## Sets:
```
sample_set:2135|s
```

In this example, we are recording unique event ids in the sample_set. 


## CollectD Metrics
### Derivatives: 
These data sources assume that the change of the value is interesting, i.e. the derivative. Such data sources are very common with events that can be counted, for example the number of emails that have been received by an MTA since it was started. The total number of emails is not interesting, but the change since the value has been read the last time. The value is therefore converted to a rate using the following formula https://collectd.org/wiki/images/math/9/2/f/92ff5dc6a742176363fb05dbe86ebb4c.png
Question: How should we treat this value? As a gauge?

### Counters: 
These data sources behave exactly like DERIVE data sources in the “normal” case. Their behavior differs when valuenew < valueold, i.e. when the new value is smaller than the previous value. In this case, COUNTER data sources will assume the counter “wrapped around” and take this into account. The formula for wrap-around cases is: https://collectd.org/wiki/images/math/6/b/6/6b6dd444ff63e89efb8ade8c115bb01a.png
Question: In the current implementation of the collectd plugin, we treat the collectd counter similar to the statsd counter. Is this correct?
