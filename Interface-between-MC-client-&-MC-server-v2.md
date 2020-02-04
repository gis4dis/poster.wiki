## What's new
- new `topics` endpoint
- new `topic` parameter in `properties` and `timeseries` endpoints
- `name_id` parameter in `timeseries` endpoint replaced by `properties` parameter
- features of `timeseries` response may contain values of more properties
- common.TimeSeriesFeature has new unique identifier `id`
- new `vgi_observations` endpoint
- new `time_slots` endpoint
- new `time_slots` parameter in `timeseries`
- New `time_slots` optional parameters added (`phenomenon_date_from_limit` and `phenomenon_date_to_limit`). All observations returned by server must be within range given by phenomenon_date_from_limit, phenomenon_date_to_limit.


**:warning: Under construction :warning:**

## Topics
### Endpoint
`/api/v2/topics`

### Request parameters
None
### Response
Format: JSON
List of common.Topic instances including attributes
- `name_id` (unique identifier)
- `name`

### Implementation notes
- return all topics from database

## Properties
### Endpoint
`/api/v2/properties`

### Request parameters
- **topic**, name_id of topic whose properties we are interested in
### Response
Format: JSON
List of common.Property instances including attributes
- `name_id` (unique identifier)
- `name`
- `unit`

### Implementation notes
- return only properties listed in APPLICATION_MC settings for given topic
- if the topic is not in APPLICATION_MC settings, empty list will be returned





## TimeSlots
### Endpoint
`/api/v2/time_slots`

### Request parameters
- **topic**, name_id of topic whose time slots we are interested in
### Response
Format: JSON
List of common.TimeSlots instances including attributes
- `name_id` (unique identifier)
- `name`


## TimeSeries		
### Endpoint		
`/api/v2/timeseries`		

 ### Request parameters		
- **topic**, name_id of topic whose properties we are interested in		
- **properties**, (optional), comma-separated string of `name_id`s of selected properties		
   - if not set, all properties of the topic will be considered		
- **phenomenon_date_from**, **phenomenon_date_to** of timeseries to load, e.g. '2017-01-27', '2017-01-28'		
   - phenomenon_date_from <= phenomenon_date_to		
   - represents [tstzrange](https://www.postgresql.org/docs/9.3/static/rangetypes.html) filter **[** phenomenon_date_from 00:00:00+01:00, (phenomenon_date_to+1) 00:00:00+01:00 **)**	
- **phenomenon_date_from_limit** (optional)  - timeseries strict lower limit
- **phenomenon_date_to_limit** (optional) - timeseries upper strict limit - (default value: midnight between phenomenon_date_to and the next day) 
- **bbox** (optional) to filter loaded features by intersection		
   - in EPSG:3857		
   - if not set, spatial filtering is ommitted		
   - example: `bbox=1826997.8501,6306589.8927,1846565.7293,6521189.36`		
- **time_slots**, (optional) - timeslots name_id from TimeSlots request - filter aggregated observations 
### Response		
Format: JSON		
Object with attributes:		
- `properties`		
   - list of `name_id`s of returned properties		
   - might be subset of requested properties		
- `phenomenon_time_from`, `phenomenon_time_to`		
   - phenomenon_time_from: beginning of the first observation within feature_collection		
   - phenomenon_time_to: beginning of the last observation within feature_collection plus value frequency		
   - may differ from requested phenomenon_date_from/phenomenon_date_to if timeseries is not complete		
   - includes also time		
   - null if no features are found within bbox, or if values of every property of every feature is empty array		
- `value_frequency` (number of seconds), e.g. frequency of generated values, usually hour or day		
   - null if no features are found within bbox, or if values of every property of every feature is empty array		
- `feature_collection`		
   - GeoJSON FeatureCollection of common.TimeSeriesFeature instances that intersects with bbox		
   - see below for more details		

 Each common.TimeSeriesFeature has following attributes:		
- `id` (unique identifier)		
- `id_by_provider`		
- `name`		
- `geometry` (in EPSG:3857)		
- `<property name_id>`		
  - JSON object with information related to the property, has following attributes		
    - `values` (array of numbers covering whole or part of phenomenon time range with constant value frequency)		
      - some values might be null, meaning the value is unknown		
      - nulls in the beginning and in the end of the array are not encoded, so the array can be shorter then expected and it may differ among features; see value_index_shift		
    - `anomaly_rates` (array of numbers covering whole or part of phenomenon time range with constant value  frequency)		
      - some rates might be null, meaning the rate is unknown		
      - has always the same length as property_values		
    - `property_value_percentiles` (object)
      - dictionary of percentile thresholds of observation values 
    - `property_anomaly_percentiles` (object)
      - dictionary of percentile thresholds of anomaly values 
    - `value_index_shift` (integer)		
      - shift between property_values array of this feature and imaginary array defined by duration of phenomenon time range divided by value frequency		
  - only properties that have at least one value for given feature and phenomenon time range are presented in this object		

### Output assurance
```python
if phenomenon_time_from is None:
    return

assert(OUT.phenomenon_time_to::seconds % OUT.value_frequency == 0)

range_in_seconds = OUT.phenomenon_time_to::seconds - OUT.phenomenon_time_from::seconds
assert(range_in_seconds % OUT.value_frequency == 0)

max_count_of_values = range_in_seconds / OUT.value_frequency
for feature in OUT.feature_collection.features:
    for prop_name_id in OUT.properties:
        prop = feature.properties[prop_name_id]
        if prop is None:
           continue
        assert(len(prop.values) == len(prop.anomaly_rates))
        assert((len(prop.values) + prop.value_index_shift) <= max_count_of_values)
```

### Implementation notes
- use [server configuration](https://github.com/gis4dis/poster/wiki/Server-configuration-v2) of requested property to process the request
- list of returned features consists of all unique feature_of_interest of every observation_provider of every property (see server configuration)
- timeseries and related information will be obtained by calling [get_timeseries](https://github.com/gis4dis/poster/wiki/Interface-between-MC-server-&-AD-v2#get_timeseries) method


## VGI Observations
### Endpoint
`/api/v2/vgi_observations`

### Request parameters
- **topic**, name_id of topic whose observations we are interested in
- **phenomenon_date_from**, **phenomenon_date_to** of observations to load, e.g. '2017-01-27', '2017-01-28'
   - phenomenon_date_from <= phenomenon_date_to
   - represents [tstzrange](https://www.postgresql.org/docs/9.3/static/rangetypes.html) filter **[** phenomenon_date_from 00:00:00+01:00, (phenomenon_date_to+1) 00:00:00+01:00 **)**

### Response
Format: GeojJSON
GeoJSON FeatureCollection obtained from [`/observations` endpoint of VGI backend](https://github.com/gis4dis-mobile/gis4dis-backend#observations)

### Implementation notes
- [documentation of VGI backend](https://github.com/gis4dis-mobile/gis4dis-backend#observations)
- on every request to `/vgi_endpoint` resend request to VGI `/observations`  endpoint
- add one day to `phenomenon_date_to` when requesting VGI `/observations`  endpoint
- add also topic filter when implemented on VGI side
- implement some kind of short-time cache (5 minutes)
- if VGI `/observations`  endpoint returns HTTP Error, return empty feature collection
