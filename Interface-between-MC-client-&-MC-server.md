# GetProperties
## Request parameters
None
## Response
Format: GeoJSON
List of common.Property instances including attributes
- name_id (unique identifier)
- name
- unit

# GetTimeSeries
## Request parameters
- **name_id** of selected property
- **date_from**, **date_to** of timeseries to load, e.g. '2017-01-27'
- **bbox** to limit loaded features
## Response
Format: Extended GeoJSON
List of common.AbstractFeature instances that intersects with bbox including attributes
- id_by_provider (unique identifier)
- name
- geometry
- property_values (array of numbers within time_range with temporal_detail frequency)
- property_anomaly_rates (array of numbers within time_range with temporal_detail frequency)

Plus extra attributes per response:
- datetime_from, datetime_to
   - may differ from requested date_from/date_to if timeseries is not complete, includes also time
   - null if no features are found within bbox
- temporal_detail (number of seconds), e.g. frequency of generated values, usually hour or day
   - null if no features are found within bbox

## Assurance
- property_values.length === property_anomaly_rates.length
- (datetime_to::seconds - datetime_from::seconds) % temporal_detail === 0
- property_values.length === (date_to::seconds - date_form::seconds) / temporal_detail + 1
