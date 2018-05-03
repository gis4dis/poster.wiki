## generalize
### Parameters
- **property** that is selected by user, represented as JSON object, see [example](https://github.com/gis4dis/mc-client/blob/e7e4654dbd4f4b3fb468d4b4a21cadcb1fbbc0cf/static/data/properties.json)
  - name_id is unique identifier that can be used e.g. for color configuration
- **features**, represented as Array of GeoJSON Features, each of them includes attributes
  - id_by_provider (unique identifier)
  - name
  - geometry (Point only in this version)
  - property_values (array of numbers within time range with constant frequency)
     - some values might be null, meaning the value is unknown
  - property_anomaly_rates (array of numbers within time range with constant frequency)
     - some rates might be null, meaning the rate is unknown
- **value_idx**, integer, an index of value within property_values (and property_anomaly_rates) timeseries that should be used for generalization
  - i.e. you can receive the value and anomaly rate by `property_values[value_idx]` and `property_anomaly_rates[value_idx]`
- **resolution**, number, represents [projection units per pixel](http://openlayers.org/en/master/apidoc/ol.View.html) (the projection is EPSG:3857)
### Result
JSON object containing
- **features**, Array of generalized [ol.Features](http://openlayers.org/en/master/apidoc/ol.Feature.html)
- **style**, will be used as style of [ol.layer.Vector](http://openlayers.org/en/master/apidoc/ol.layer.Vector.html), one of
   - [ol.style.Style](http://openlayers.org/en/master/apidoc/ol.style.Style.html)
   - Array of [ol.style.Style](http://openlayers.org/en/master/apidoc/ol.style.Style.html)
   - [ol.StyleFunction](http://openlayers.org/en/master/apidoc/ol.html#.StyleFunction)
   - null (only if feaures array is empty)

### Assurance
- property_values.length === property_anomaly_rates.length
- 0 <= value_idx < property_values.length

### Implementation notes
- should be implemented as ES6 module for both browser and Node.js
- ES6 syntax can be used
- for running in the browser, [Next.JS stack](https://nextjs.org/learn/) can be used for transpilation and packaging, as we are already using it for [mc-client](https://github.com/gis4dis/mc-client)
