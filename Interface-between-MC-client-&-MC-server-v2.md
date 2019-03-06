## What's new
- new `topics` endpoint
- new `topic` parameter in `properties` and `timeseries` endpoints
- `name_id` parameter in `timeseries` endpoint replaced by `properties` parameter
- features of `timeseries` response may contain values of more properties
- common.TimeSeriesFeature has new unique identifier `id`
- new `vgi_observations` endpoint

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
