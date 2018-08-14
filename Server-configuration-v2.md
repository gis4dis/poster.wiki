**:warning: Under construction :warning:**
## What's new
- **topic** concept was added, wrapping previous configuration
- the whole configuration may contain more topics
- value_frequency was moved from property to the topic

## Location
MC server configuration is currently in [mc/settings.py](https://github.com/gis4dis/poster/blob/master/apps/mc/settings.py). It should be imported through django's [settings.py](https://github.com/gis4dis/poster/blob/master/poster/settings.py) as `APPLICATION_MC` variable:
```python
from django.conf import settings

print(settings.APPLICATION_MC.PROPERTIES)
```

## Sample of `mc/settings.py`

```python
# mandatory, dictionary, at least one topic must be specified
TOPICS = {
  # common.Topic.name_id, dictionary, at least one property must be specified
  # topic represents an emergency situation, e.g. drought or floods
  'drought': {

    # dictionary of properties related to the topic
    # mandatory, at least one property must be specified
    'properties': {

      # common.Property.name_id
      'air_temperature': {
  
        # dictionary of observation providers of given property
        # mandatory, at least one provider must be specified
        'observation_providers': {
  
          # path to Django model
          # the model must be subclass of common.AbstractObservation
          'apps.processing.ala.models.Observation': {
  
            # mandatory, name_id of common.Process
            'process': 'avg_hour',
          },
        },
      },
  
      # ...
    }

    # mandatory, number of seconds
    'value_frequency': 3600,
  },

  # ...
}