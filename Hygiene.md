# Physical_hygiene

This module contains methods for obtaining recommendations for filtering negative manifestations of the physical
environment in order to increase the level of psycho-emotional state of the user.

## light_mode

This block contains the recommendation functions for lighting control based on the current user health indicators

### light_mode_with_stress_index

This function returns a list of lighting steps (recommendations) based on stress index, sleep duration, and current time
of day

```python
from hygiene.physical_hygiene import light_mode_with_stress_index
from datetime import time

steps = light_mode_with_stress_index(stress_index=50,
                                     current_time=time(hour=10),
                                     sleep_duration=time(hour=6))
```
return following list:
```python
[LightModes(step=1, duration=datetime.time(0, 30), light_temperature=2700, light_intensity=275, need_to_rest=True)]
```

### light_mode_with_pai_and_hr

This function returns a list of lighting steps (recommendations) based on activity index (cardio scores), pulse, sleep duration, and current time of day

```python
from hygiene.physical_hygiene import light_mode_with_pai_and_hr
from datetime import time

steps = light_mode_with_pai_and_hr(pai=50,
                                   hr=100,
                                   current_time=time(hour=10),
                                   sleep_duration=time(hour=6))
```

return following list:
```python
[LightModes(step=1, duration=datetime.time(0, 30), light_temperature=2700, light_intensity=275, need_to_rest=True)]
```

## device_mode
This block contains the functions of issuing recommendations for controlling smart home devices based on indicators of the state of the physical environment and the psycho-emotional state of the user

### stress_recommendations

```python
from hygiene.physical_hygiene import stress_recommendations

recommendation = stress_recommendations(stress_index=50)

```
return text command for smart speakers:
```python
SmartSpeakerCommand(text='включи расслабляющую музыку')
```