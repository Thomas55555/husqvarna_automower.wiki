Let your mower only mow during daytime to protect wildlife. Schedule is updated daily.

```
- alias: Automower_set_schedule
  id: "enklfjf76"
  description: "Mow from dawn till dusk"
  trigger:
    - platform: time
      at: "23:58"
  action:
    service: husqvarna_automower.calendar
    data:
      start: '{{ states("sensor.sun_next_rising") | as_timestamp| timestamp_custom("%H:%M") }}'
      end: '{{ states("sensor.sun_next_setting") | as_timestamp| timestamp_custom("%H:%M") }}'
      monday: true
      tuesday: true
      wednesday: true
      thursday: true
      friday: true
      saturday: true
      sunday: true
    target:
      entity_id: vacuum.haffi
 ```