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
   - in EPSG:3857 or EPSG:4326 (will be decided later)
   - if not set, spatial filtering is ommitted
### Response
Format: JSON
Object with attributes:
- phenomenon_time_from, phenomenon_time_to
   - union of phenomenon time ranges of all features from feature_collection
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
- geometry
- phenomenon_time_from, phenomenon_time_to
   - may differ from requested phenomenon_date_from/phenomenon_date_to if timeseries is not complete
   - includes also time
   - null if property_values of the feature is empty array
- property_values (array of numbers within time range with constant frequency)
   - some values might be null, meaning the value is unknown
- property_anomaly_rates (array of numbers within time range with constant frequency)
   - some rates might be null, meaning the rate is unknown

### Assurance
- property_values.length === property_anomaly_rates.length
- phenomenon_time_to::seconds % value_frequency === 0
- (phenomenon_time_to::seconds - phenomenon_time_from::seconds) === value_frequency
- property_values.length === (phenomenon_time_to::seconds - phenomenon_time_from::seconds) / value_frequency

### Implementation notes
- use [server configuration](https://github.com/gis4dis/poster/wiki/Server-configuration) of requested property to process the request
- list of returned features consists of all unique feature_of_interest of every observation_provider (see server configuration)
- timeseries and related information will be obtained by calling [get_timeseries](https://github.com/gis4dis/poster/wiki/Interface-between-MC-server-&-AD#get_timeseries) method
- use https://github.com/djangonauts/django-rest-framework-gis
- use custom properties for property_values and property_anomaly_rates, https://github.com/djangonauts/django-rest-framework-gis#custom-geojson-properties-source
