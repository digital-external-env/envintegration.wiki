This module contains methods for obtaining information about the smart home, smart home devices and managing these
devices. Modules methods allow you to separately manage smart home devices using the `YandexApi` class.
The `YandexSession`/`YandexSessionAsync` class is used to control smart speakers. The library provides convenient direct
access to device objects that allow you to access device-accessible methods

#### Smart devices

You must create an instance of the Yandex API class by specifying in the client_token attribute a token received by
instructions

```python
from envintegration import YandexApi

api = YandexApi(client_token=client_token)
```
###### Getting Smart Home Information

```python
api.get_smart_home_info()
```

To simplify the operation, direct access to devices is implemented by creating an instance of the device class, and also
to methods available for devices, obtaining properties, abilities and information about the device.

(Note that all methods except set_id are asynchronous)

###### Getting device information and device management

```python
my_purifer = api.purifer.set_id(device_id='')
my_purifer.info()
my_purifer.on_off(value=True)

my_vacuum_cleaner = api.purifer.set_id(device_id='')
my_vacuum_cleaner.get_capabilities()
my_vacuum_cleaner.mode(value='turbo')

```

#### Yandex smart speakers

You must create an instance of the YandexSession or YandexSessionAsync class by specifying the column id, obtained using
the above methods, as well as the login and password from the Yandex account.

```python
from yandex_smart_home_api.devices import YandexSession

my_station = YandexSession(login='', password='', station_id='')

```

In the future, examples will be discussed for the synchronous class YandexSession, all actions for asynchronous
YandexSessionAsync is similar except that these methods must be used asynchronously. In addition, the use of a session
is different when using an asynchronous class, so you must call the asynchronous authorization method before executing
methods:

```python
my_station.authorize()
```

All control of the column is carried out using scripts. You can obtain default and added scripts using the method:

```python
my_station.add_scenario(scenario_name='',
                        activation_command='',
                        instance='',
                        value='')
```

scenario_name - script name activation_command - voice command for script activation in Alice instance - takes the
values of:

`text_action` - to perform the action specified in the value

`phrase_action` - to voice the text specified in the value

`value-action` or phrase depending on the instance type

To update the script, use the method:

```python
my_station.update_scenario(scenario_id='',
                           scenario_name='',
                           activation_command='',
                           instance='',
                           value='')
```

To execute the script, use the method:

```python
my_station.exec_scenario(scenario_id='')
```

To delete a script, use the method:

```python
my_station.delete_scenario(scenario_id='')
```

### Alternative smart speaker manage


If the use of YandexSession fails on the server side, you can use the SeleniumQuasar class:

```python
from env_manage.yandex.selenium_quasar import SeleniumQuasar
quasar = SeleniumQuasar(login='', password='')
```

This class contains the following methods:

Method for authorization in yandex system
```python
quasar.authorization()
```
Method for add scenario
```
This method must contain an attribute 'text' or 'action'.
Attribute 'text' using for voicing phrases
Attribite 'action' using for add tasks
You also must specify smart_speaker_name and scenario_name, scenario_name must be unique.
```

```python
quasar.add_scenario(self, scenario_name: 'new_scenario', smart_speaker_name: 'Яндекс Лайт',action='Включи пылесос')
```
Method for execute scenario

```python
quasar.run_scenario(scenario_name='new_scenario')
```
Method for delete scenario
```python
quasar.delete_scenario(scenario_name='new_scenario')
```