## What's new
- **removed parameters** - observed_property, observation_provider_model, feature_of_interest, phenomenon_time_range, process, frequency
- **added parameters** - observations
- result **value_frequency** removed

## get_timeseries
### Parameters
- **phenomenon_time_range**, instance of psycopg2.extras.DateTimeTZRange, for temporal extent of timeseries - 
- **observations**, ordered list of AbstractObservation instances
   - first and last instance of AbstractObservation must have value result (not None)

### Result
Dictionary containing
- **phenomenon_time_range**, instance of [psycopg2.extras.DateTimeTZRange](http://initd.org/psycopg/docs/extras.html#psycopg2.extras.DateTimeTZRange), defined by time of first and last observation found within requested phenomenon_time_range
   - empty if no observations were found
   - otherwise it's **[** beginning of the first observation, end of the last observation **)**
- **property_values**, list of numbers within time range 
   - None result is represented by None in the list
   - empty list if no observations in input list
- **property_anomaly_rates**, list of numbers within time range 
   - None result is represented by None in the list
   - empty list if no observations in input list


### Input assurance
```python
assert(IN.phenomenon_time_range.bounds == '[)')
range_duration = IN.phenomenon_time_range.upper.timestamp() - IN.phenomenon_time_range.lower.timestamp()
```

### Output assurance
```python
assert(OUT.phenomenon_time_range in IN.phenomenon_time_range contains)
assert(OUT.property_values.length == OUT.property_anomaly_rates.length)
```
