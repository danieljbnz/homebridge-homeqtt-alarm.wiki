# HomeKit Alarm States
HomeKit alarm states are mapped as follows:
| Characteristic State  | Integer Value| iOS Home Value | Description                                               |
|-----------------------|:------------:|----------------|-----------------------------------------------------------|
| STAY_ARM              | 0            | Home           | Used when the home is occupied and residents are active   |
| AWAY_ARM              | 1            | Away           | Used when the home is unoccupied                          |
| NIGHT_ARM             | 2            | Night          | Used when the home is occupied and residents are sleeping |
| DISARM / DISARMED     | 3            | Off            | Alarm is switched off                                     |
| ALARM_TRIGGERED       | 4            | Triggered      | Alarm has been triggered                                  |