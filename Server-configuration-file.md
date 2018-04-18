```python
CONFIG = {
  # mandatory, dictionary, at least one property must be specified
  'properties': {

    # common.Property.name_id
    'air_temperature': {
      
      # list of observation providers of given property
      # mandatory, at least one provider must be specified
      'observation_providers': [
        {
          # mandatory, path to Django model
          # model must be subclass of common.AbstractObservation
          'model': 'apps.processing.ala.Observation',
        }
      ],

      # mandatory, number of seconds
      'value_frequency': 3600,

      # mandatory, name_id of common.Process
      'process': 'measure',
    },

    # ...
  }
}
```