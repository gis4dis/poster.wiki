MC server configuration is currently in [mc/settings.py](https://github.com/gis4dis/poster/blob/master/apps/mc/settings.py). It should be imported through django's [settings.py](https://github.com/gis4dis/poster/blob/master/poster/settings.py) as `APPLICATION_MC` variable:
```python
from django.conf import settings

print(settings.APPLICATION_MC.PROPERTIES)
```

## Sample of `mc/settings.py`

```python
# mandatory, dictionary, at least one property must be specified
PROPERTIES = {
  # common.Property.name_id
  'air_temperature': {
      
    # dictionary of observation providers of given property
    # mandatory, at least one provider must be specified
    'observation_providers': {

      # path to Django model
      # the model must be subclass of common.AbstractObservation
      'apps.processing.ala.models.Observation': {

        # currently empty, will be used later for optional filter
      },
    },

    # mandatory, number of seconds
    'value_frequency': 3600,

    # mandatory, name_id of common.Process
    'process': 'avg_hour',
  },

  # ...
}
```