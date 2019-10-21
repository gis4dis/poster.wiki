**:warning: Under construction :warning:**
## What's new
- time_series renamed to **TIME_SLOTS**
- TIME_SLOTS is identifiable by name_id
- aggregated value can be computed either from base values, or from other aggregated values
- single property in AGGREGATED_OBSERVATIONS can be aggregated by multiple aggregate functions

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
                        'process': 'apps.common.aggregate.arithmetic_mean'
                    },

                    # ...
                },
            },

            # ...
        },

        # list of common.TimeSlots.name_id, see TIME_SLOTS
        'time_slots': ['1_hour_slot']
    },

    # ...
}

# mandatory, dictionary, at least one timeslots must be specified
TIME_SLOTS = {
    # common.TimeSlots.name_id, dictionary
    # timeslots represent series of time ranges, e.g. one-hour slots, one-day slots, 24h slots starting every hour, etc.
    # mandatory props: zero, frequency, range_from, range_to, name
    "1_hour_slot": {
        'zero': '2000-01-01T00:00:00+01:00',
        'frequency': 'PT1H',
        'range_from': 'PT0S',
        'range_to': 'PT1H',
        'name': '1_hour_slot'
    },
}

# mandatory, list of dictionaries
AGGREGATED_OBSERVATIONS = [

    # dictionary representing set of aggregated observations
    {

        # list of references to common.TimeSlots and ways of aggregation
        'time_slots': [
            # 'id' refers to common.TimeSlots
            # either 'process' or 'referenceTimeSlots' defined what input values should be used
            #    for computing the aggregated value
            # 'process' states process of input values,
            #    typically it's some non-aggregating process, e.g. measure or value
            # 'referenceTimeSlots' states time slot of input values
            #    and it implies to use other aggregated values as input values;
            #    typically it's shorter time slot then the one referenced by 'id'

            # this means to compute aggregated values for one-hour slots
            #    from values obtained by 'measure' process
            {'id': '1_hour_slot', 'process': 'measure'},
            # whereas this means to compute aggregated values for 24-hours slots
            #    from aggregated values of one-hour slots
            {'id': '24_hour_slot', 'referenceTimeSlots': '1_hour_slot'},
            {'id': '30_days_daily', 'referenceTimeSlots': '24_hour_slot'},
        ],

        # dictionary of observation providers
        # mandatory, at least one provider must be specified
        'observation_providers': {

            # path to Django model
            # the model must be subclass of common.AbstractObservation
            'apps.processing.ala.models.Observation': {

                # mandatory, name_id of common.Process
                'process': 'measure',

                # mandatory, list of name_ids of common.Property
                'observed_properties': ['precipitation', 'air_temperature'],
            },

        },

        # dictionary of properties and aggregate functions to use for their aggregation
        # optional (if specific property is omitted, common.Property.default_mean is computed), 
        'properties': {
             # name_id of common.Property
             # list of name_ids of common.Process that should be used to calculate aggregated values of the property
             # more processes mean more values are computed
            'precipitation': [
                'apps.common.aggregate.arithmetic_mean',
                'apps.common.aggregate.sum_total'
            ],

            # ...
        }
    },
]
```