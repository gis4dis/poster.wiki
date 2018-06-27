## GetProperties
### Endpoint
`/api/v1/properties`

### Request parameters
None
### Response
Format: JSON
List of common.Property instances including attributes
- name_id (unique identifier)
- name
- unit

### Implementation notes
- use http://www.django-rest-framework.org/
- return only properties from [server configuration](https://github.com/gis4dis/poster/wiki/Server-configuration)

## GetTimeSeries
### Endpoint
`/api/v1/timeseries`

### Request parameters
- **name_id** of selected property
- **phenomenon_date_from**, **phenomenon_date_to** of timeseries to load, e.g. '2017-01-27', '2017-01-28'
   - phenomenon_date_from <= phenomenon_date_to
   - represents [tstzrange](https://www.postgresql.org/docs/9.3/static/rangetypes.html) filter **[** phenomenon_date_from 00:00:00+01:00, (phenomenon_date_to+1) 00:00:00+01:00 **)**
- **bbox** (optional) to filter loaded features by intersection
   - in EPSG:3857
   - if not set, spatial filtering is ommitted
   - example parameter - bbox=1826997.8501,6306589.8927,1846565.7293,6521189.36
### Response
Format: JSON
Object with attributes:
- phenomenon_time_from, phenomenon_time_to
   - phenomenon_time_from: beginning of the first observation within feature_collection
   - phenomenon_time_to: beginning of the last observation within feature_collection plus value frequency
   - may differ from requested phenomenon_date_from/phenomenon_date_to if timeseries is not complete
   - includes also time
   - null if no features are found within bbox, or if property_values of every feature is empty array
- value_frequency (number of seconds), e.g. frequency of generated values, usually hour or day
   - null if no features are found within bbox, or if property_values of every feature is empty array
- feature_collection
   - GeoJSON FeatureCollection of common.AbstractFeature instances that intersects with bbox including attributes

Each common.AbstractFeature has following attributes:
- id_by_provider (unique identifier)
- name
- geometry (in EPSG:3857)
- property_values (array of numbers within time range with constant frequency)
   - some values might be null, meaning the value is unknown
   - nulls in the beginning and in the end of the array are not encoded, so the array can be shorter then expected; see value_index_shift
- property_anomaly_rates (array of numbers within time range with constant frequency)
   - some rates might be null, meaning the rate is unknown
   - has always the same length as property_values
- value_index_shift (integer)
   - value_index_shift is the shift between property_values array of this feature and imaginary array defined by duration of phenomenon time range divided by value frequency

### Assurance
- for feature of OUT.feature_collection
   - feature.property_values.length === feature.property_anomaly_rates.length
   - feature.property_values.length + feature.value_index_shift <= (phenomenon_time_to::seconds - phenomenon_time_from::seconds) / value_frequency
- OUT.phenomenon_time_from::seconds % OUT.value_frequency === 0
- (OUT.phenomenon_time_to::seconds - OUT.phenomenon_time_from::seconds) % OUT.value_frequency === 0

### Implementation notes
- use [server configuration](https://github.com/gis4dis/poster/wiki/Server-configuration) of requested property to process the request
- list of returned features consists of all unique feature_of_interest of every observation_provider (see server configuration)
- timeseries and related information will be obtained by calling [get_timeseries](https://github.com/gis4dis/poster/wiki/Interface-between-MC-server-&-AD#get_timeseries) method
- use https://github.com/djangonauts/django-rest-framework-gis
- use custom properties for property_values and property_anomaly_rates, https://github.com/djangonauts/django-rest-framework-gis#custom-geojson-properties-source
