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

# Digital_hygiene

This module controls the parameters of the user's external environment devices based on his psychoemotional state
and data from the external physical and digital environment. 
Management is carried out in order to improve the psychoemotional state of the user

## Usage

1. Place dataset into `data` folder (the table with links below)

2. Train model or download [weights](https://drive.google.com/file/d/1VL3hRUZzyV6z3jcslDKUC0XS7F_lupuw/view?usp=sharing)
   and place them into `checkpoint` folder

  ```bash
  pdm run python train.py 
  ```

3. Predict

  ```bash
  pdm run python test.py
  ```

---

## Models

| Model | Full name | Paper | 
| ------| --------- | ----- | 
| NRMS | Neural News Recommendation with Multi-Head Self-Attention | <https://www.aclweb.org/anthology/D19-1671/> |

---

## Datasets

| Dataset     | Full name | Paper |
| ----------- | --------- | ----- |
| MIND<br> + google translate (en → ru) | A Large-scale Dataset for News Recommendation | <https://msnews.github.io/assets/doc/ACL2020_MIND.pdf> |

---

## Results

| Model | News information |  AUC  |  MRR  | nDCG@5 | nDCG@10 |                 Configuration                 |
  | :---: | :--------------: | :---: | :---: | :----: | :-----: | :-------------------------------------------: |
| NRMS |     title       | 66.61 | 31.86 | 35.19  |  41.46  | batch size 128 <br> 4 epochs<br>lr 3e-4 |

---

[in progress]

