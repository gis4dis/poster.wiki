## get_timeseries
### Parameters
- **observed_property**, instance of common.Property whose time series will be returned
- **observation_provider_model**, class, one of [observation provider models](https://github.com/gis4dis/poster/wiki/Server-configuration), whose instances are observations of given property
- **feature_of_interest**, instance of one of common.AbstractFeature, whose time series will be returned
- **phenomenon_time_range**, instance of psycopg2.extras.DateTimeTZRange, for temporal extent of timeseries
### Result
Dictionary containing
- **phenomenon_time_range**, instance of [psycopg2.extras.DateTimeTZRange](http://initd.org/psycopg/docs/extras.html#psycopg2.extras.DateTimeTZRange), defined by time of first and last observation found within requested phenomenon_time_range
   - empty if no observations were found
- **value_frequency**, number, taken from [configuration](https://github.com/gis4dis/poster/wiki/Server-configuration)
   - None if no observations were found
- **property_values**, list of numbers within time range with constant frequency
   - missing result is represented by None in the list
   - empty list if no observations were found
- **property_anomaly_rates**, list of numbers within time range with constant frequency
   - missing result is represented by None in the list
   - empty list if no observations were found

### Assurance
- property_values.length == property_anomaly_rates.length
- phenomenon_time_range.lower.timestamp() % value_frequency == 0
- (phenomenon_time_range.upper.timestamp() - phenomenon_time_range.lower.timestamp()) % value_frequency == 0
- property_values.length == (phenomenon_time_range.upper.timestamp() - phenomenon_time_range.lower.timestamp()) / value_frequency + 1

### Implementation notes
- Use [luminol](https://github.com/linkedin/luminol), see [sample usage](https://github.com/gis4dis/poster/tree/anomaly_detection).
- `value_frequency` will be read from [configuration](https://github.com/gis4dis/poster/wiki/Server-configuration), as well as `process`
- both `value_frequency` and `process` together with input parameters will be used for filtering to get appropriate observations
   - filtering by value_frequency can look like `phenomenon_time_range.lower.timestamp() % value_frequency == 0`
- do not forget to add None value for every missing value/anomaly rate into result arrays