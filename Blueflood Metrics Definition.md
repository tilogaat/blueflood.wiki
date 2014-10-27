Metric Types

Raw metric - Also known as a gauge, is the simplest type of a metric. It can be simply stored as is. It's value may  increase or decrease. It's a value collected at a given point of time. It can be an integer or a double(float). Common examples of gauges are temperature at a given point of time, memory consumed etc. 

Pre-Aggregated Metrics - 
It's a collection of values. Blueflood has to store a collection of several numbers in full resolution. Therefore, Blueflood does not use the same serialization for pre-ag metrics as raw metrics. (The word pre-ag metrics is too long, should we move to aggregated metrics or more simply compound metrics?)

Graphite - 
Graphite has no concept of pre-aggregated metrics. In the graphite backend for statsd, each and every value is taken separate from the collection and posted as a gauge to the backend.  
Question: Should BF maintain this semantic difference with Graphite? Is it possible to do more interesting things with pre-ag metrics since BF has more context for the metric

Statsd Metrics -
Counters:
```
sample_counter:1|c

sample_counter:5|c
```
In this example, on flush, the  value of sample_counter that will be sent to the backend will be 1+5=6. The value of sample_counter will be reset to 0 after the flush. 
