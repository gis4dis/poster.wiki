## get_timeseries
### Parameters
- **property**, instance of common.Property whose time series will be returned
- **observation_provider_model**, class, one of [observation provider models](https://github.com/gis4dis/poster/wiki/Server-configuration-file), whose instances are observations of given property
- **feature_of_interest**, instance of one of common.AbstractFeature, whose time series will be returned
- **phenomenon_time_range**, instance of psycopg2.extras.DateTimeTZRange, for temporal extent of timeseries
### Result
Dictionary containing
- **phenomenon_time_range**, instance of psycopg2.extras.DateTimeTZRange, defined by time of first and last observation found within requested phenomenon_time_range
   - empty if no observations were found
- **value_frequency**, number, taken from [configuration](https://github.com/gis4dis/poster/wiki/Server-configuration)
- **property_values**, list of numbers within time range with constant frequency
   - missing result is represented by None in the list
- **property_anomaly_rates**, list of numbers within time range with constant frequency
   - missing result is represented by None in the list

### Assurance
- result.property_values.length == result.property_anomaly_rates.length
- (result.phenomenon_time_range.upper.timestamp() - result.phenomenon_time_range.lower.timestamp()) % result.value_frequency == 0
- result.property_values.length == (result.phenomenon_time_range.upper.timestamp() - result.phenomenon_time_range.lower.timestamp()) / result.value_frequency + 1
