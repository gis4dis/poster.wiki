## What's new
- **removed parameters**: observations
- **added parameters**: observation_getter, num_time_slots, severity_breaks
- **added results**: property_value_percentiles, property_anomaly_percentiles

## get_timeseries
### Parameters
- **phenomenon_time_range**, instance of psycopg2.extras.DateTimeTZRange, temporal extent of observations to be read, it's **[** beginning of the first observation, end of the last observation **)**
- **num_time_slots**, integer, number of time slots within `phenomenon_time_range` (= number of observations to get)
- **observation_getter**, function, by default it reads/creates N observations of single timeseries. N = `num_time_slots`
   - INPUT:
      - *lag_window_size*, integer, default=`0`, number of extra observations to read before the first observation of `phenomenon_time_range`
      - *future_window_size*, integer, default=`0`, number of extra observations to read after the last observation of `phenomenon_time_range`
   - OUTPUT:
      - ordered list of AbstractObservation instances
      - all AbstractObservation instances have same class, observed_property, feature_of_interest, and process
      - number of read observations = `num_time_slots + lag_window_size + future_window_size`
      - both first and last instance of AbstractObservation may have None result
- **severity_breaks**, list, default=`[80, 95]`, percentile categories which should be calculated for the calculated anomaly scores results in `property_anomaly_severities` output

### Result
Dictionary containing
- **phenomenon_time_range**, instance of [psycopg2.extras.DateTimeTZRange](http://initd.org/psycopg/docs/extras.html#psycopg2.extras.DateTimeTZRange), defined by time of first and last observation found within requested phenomenon_time_range
   - empty if no observations were found
   - otherwise it's **[** beginning of the first observation, end of the last observation **)**
- **property_values**, list of numbers within time range 
   - None result is represented by None in the list
   - empty list if no observations in input list
   - both first and last items may be None
- **property_value_percentiles**, dictionary of percentile thresholds of observation values 
   - dictionary keys describe percentile category
   - dictionary values describe observation value threshold for the respective percentile
   - empty dictionary if no observations in input list
   - `{50: value}` if only one valid observation value is given
   - default percentile breaks: `[3, 10, 90, 97]`
   - for example:
    ```
    {
        3: -5.5,
        10: -2.8415,
        90: 10.117,
        97: 14.3797
    }
    ```
- **property_anomaly_rates**, list of numbers within time range 
   - None result is represented by None in the list
   - empty list if no observations in input list
   - both first and last items may be None
- **property_anomaly_percentiles**, dictionary of percentile thresholds of anomaly values 
   - dictionary keys describe percentile category
   - dictionary values describe anomaly value threshold for the respective percentile
   - empty dictionary if no observations in input list
   - `{0: 0}` if anomalies cannot be calculated
   - default percentile breaks: `[80, 95]`
   - for example:
    ```
    {
        80: 1.47364,
        95: 3.93829
    }
    ```

### Input assurance
```python
assert(IN.phenomenon_time_range.bounds == '[)')
assert(len(IN.observation_getter() == IN.num_time_slots)
assert(len(IN.observation_getter(lag_window_size=A, future_window_size=B) == IN.num_time_slots + A + B)
```

### Output assurance
```python
assert(OUT.phenomenon_time_range in IN.phenomenon_time_range)
assert(len(OUT.property_values) == len(OUT.property_anomaly_rates) == IN.num_time_slots)
```
