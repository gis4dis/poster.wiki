**:warning: Under construction :warning:**

## What's new
- added input parameters:
  - `topic`
  - `properties`
  - `primary_property`
  - `vgi_features`
- removed input parameter `property` (replaced more or less by `primary_property`)
- every returned feature may contain values of more properties
- common.TimeSeriesFeature has new unique identifier `id`

## generalize
### Parameters
One object containing attributes:
- **topic** that is selected by user, e.g. drought or flood, represented as JSON object, see [specification of Topics reponse](https://github.com/gis4dis/poster/wiki/Interface-between-MC-client-&-MC-server-v2#topics)
  - name_id is unique identifier that can be used e.g. for color configuration
- **properties** properties related to the topic whose timeseries are contained within features, represented as JSON object, see [specification of Properties reponse](https://github.com/gis4dis/poster/wiki/Interface-between-MC-client-&-MC-server-v2#properties)
  - name_id is unique identifier that can be used e.g. for color configuration
- **primary_property**
  - name_id of one of properties that is selected by the user
- **features**, represented as GeoJSON FeatureCollection, see [specification of TimeSeries reponse, member `feature_collection`](https://github.com/gis4dis/poster/wiki/Interface-between-MC-client-&-MC-server-v2#timeseries)
  - id is unique identifier
- **value_idx**, integer => 0, an index of value within property values (and property anomaly_rates) timeseries that should be used for generalization
  - represents point in time (time instant)
  - i.e. you can receive the value and its anomaly rate by

    ```js
    const prop = feature.get('<property name_id>');
    const local_value_idx = value_idx - prop.value_index_shift
    const value = prop.values[local_value_idx]
    const anomaly_rate = prop.anomaly_rates[local_value_idx]
    // if local_value_idx < 0 or local_value_idx >= prop.values.length, consider the requested value/anomaly rate to be null
    ```

- **resolution**, number, represents [projection units per pixel](http://openlayers.org/en/v4.6.5/apidoc/ol.View.html) (the projection is EPSG:3857)
- **vgi_features**, represented as GeoJSON FeatureCollection, [obtained from `vgi_features` endpoint](https://github.com/gis4dis/poster/wiki/Interface-between-MC-client-&-MC-server-v2#vgi-observations)


### Result
JSON object containing
- **features**, Array of generalized [ol.Features](http://openlayers.org/en/v4.6.5/apidoc/ol.Feature.html)
- **style**, will be used as style of [ol.layer.Vector](http://openlayers.org/en/v4.6.5/apidoc/ol.layer.Vector.html) that will contain returned features, one of
   - [ol.style.Style](http://openlayers.org/en/v4.6.5/apidoc/ol.style.Style.html)
   - Array of [ol.style.Style](http://openlayers.org/en/v4.6.5/apidoc/ol.style.Style.html)
   - [ol.StyleFunction](http://openlayers.org/en/v4.6.5/apidoc/ol.html#.StyleFunction)
   - null (only if feaures array is empty)

### Input assurance
```js
IN.features.forEach(feature => {
  IN.properties.forEach(prop => {
    const feature_prop = feature.properties[prop.name_id];
    if (feature_prop) {
      assert(feature_prop.values.length === feature_prop.anomaly_rates.length);
    }
  });
  assert(feature.value_index_shift >= 0);
});
```

### Implementation notes
- should be implemented as ES6 module for both browser and Node.js
- ES6 syntax can be used
