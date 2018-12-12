## What's new
- `value_frequency` and `process` are passed as input parameters, so `ad` module is independent on server configuration

## get_timeseries
### Parameters
- **observed_property**, instance of common.Property whose time series will be returned
- **observation_provider_model**, class, one of [observation provider models](https://github.com/gis4dis/poster/wiki/Server-configuration), whose instances are observations of given property
- **feature_of_interest**, instance of one of common.AbstractFeature, whose time series will be returned
- **phenomenon_time_range**, instance of psycopg2.extras.DateTimeTZRange, for temporal extent of timeseries
- **value_frequency**, number of seconds
- **process**, instance of common.Process used for generating property values
### Result
Dictionary containing
- **phenomenon_time_range**, instance of [psycopg2.extras.DateTimeTZRange](http://initd.org/psycopg/docs/extras.html#psycopg2.extras.DateTimeTZRange), defined by time of first and last observation found within requested phenomenon_time_range
   - empty if no observations were found
   - otherwise it's **[** beginning of the first observation, beginning of the last observation + value frequency **)**
- **value_frequency**, number of seconds
   - None if no observations were found
- **property_values**, list of numbers within time range with constant frequency
   - None result is represented by None in the list
   - empty list if no observations were found
- **property_anomaly_rates**, list of numbers within time range with constant frequency
   - None result is represented by None in the list
   - empty list if no observations were found

### Input assurance
```python
assert(IN.phenomenon_time_range.bounds == '[)')
range_duration = IN.phenomenon_time_range.upper.timestamp() - IN.phenomenon_time_range.lower.timestamp()
```
### Deprecated
```python
assert(range_duration % IN.value_frequency == 0)
assert(IN.phenomenon_time_range.lower.timestamp() % IN.value_frequency == 0)
```



### Output assurance
```python
assert(OUT.phenomenon_time_range in IN.phenomenon_time_range contains)
assert(OUT.property_values.length == OUT.property_anomaly_rates.length)
```
### Deprecated
```python
range_duration = OUT.phenomenon_time_range.upper.timestamp() - OUT.phenomenon_time_range.lower.timestamp()
assert(OUT.property_values.length == range_duration / value_frequency)
```

### ~~Implementation notes~~
~~- each item of OUT.property_values represents one instance of IN.observation(`observation`) that satisfies following conditions:~~
```python
wanted_obs_duration = IN.value_frequency
for observation in observations:
    obs_range = observation.phenomenon_time_range
    assert(obs_range in OUT.phenomenon_time_range)
    assert(obs_range.lower.timestamp() % value_frequency == 0)

    obs_duration = obs_range.upper.timestamp() - obs_range.lower.timestamp()
    assert(obs_duration == wanted_obs_duration)
