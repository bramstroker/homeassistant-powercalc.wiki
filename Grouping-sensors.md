# Grouping energy and power sensors

Sometimes you are interested in knowing the energy consumption of multiple devices in one counter. For example the energy consumption of all your lights.
This can be achieved by using [template sensors](https://www.home-assistant.io/integrations/template/). Below are some examples to get you up and running.

* [all lights](#group-all-sensors-from-domain-light)
* [specific sensors](#group-specific-sensors)
* [light group](#group-existing-light-group)

## Group all sensors from domain light
Sum all the light sensors into a single sensor

**Energy sensor**
```yaml
template:
  - sensor:
    - name: "All light energy"
      unit_of_measurement: kWh
      state: >
        {{ states.sensor 
        | selectattr('attributes.device_class', 'equalto', 'energy') 
        | selectattr('attributes.source_domain', 'equalto', 'light') 
        | map(attribute='state') | map('float') | list | sum }}
      device_class: energy
      state_class: total_increasing
      icon: mdi:transmission-tower
```

**Power sensor**
```yaml
template:
  - sensor:
    - name: All light power
      unit_of_measurement: W
      state: >
        {{ states.sensor 
        | selectattr('attributes.unit_of_measurement', 'equalto', 'W') 
        | selectattr('attributes.device_class', 'equalto', 'power') 
        | selectattr('attributes.source_domain', 'equalto', 'light') 
        | map(attribute='state') | map('float') | list | sum }}
      device_class: power
      state_class: measurement
      icon: mdi:transmission-tower
```

## Group specific sensors

**Energy sensor**
```yaml
template:
  - sensor:
    - name: "Sonos energy"
      unit_of_measurement: kWh
      state: >-
          {{states('sensor.sonos_kitchen_energy') | float + states('sensor.sonos_livingroom_energy') | float}}
      device_class: energy
      state_class: total_increasing
      icon: mdi:transmission-tower
```

## Group existing light group
Assume you already have a light group containing a bunch of lights, you could reuse these group definitions to construct your template sensors.

```yaml
light:
  - platform: group
    name: Outdoor lights
    entities:
      - light.driveway
      - light.courtyard
```

**Energy sensor**
```yaml
template:
  - sensor:
    - name: Outdoor lights energy
      unit_of_measurement: kWh
      state: >
        {% set group_entities = expand('light.outdoor_lights') | map(attribute='attributes.entity_id') | list | first %}
        {% set ns = namespace(states=[]) %}
        {% for s in states.sensor | selectattr('attributes.device_class', 'equalto', 'energy') | list %}
          {% if s.attributes.source_entity in group_entities %}
            {% set ns.states = ns.states + [ s.state | float ] %}
          {% endif %}
        {% endfor %}
        {{ ns.states | sum | round(2) }}
      device_class: energy
      state_class: total_increasing
      icon: mdi:transmission-tower
```

**Power sensor**
```yaml
template:
  - sensor:
    - name: Outdoor lights power
      unit_of_measurement: W
      state: >
        {% set group_entities = expand('light.outdoor_lights') | map(attribute='attributes.entity_id') | list | first %}
        {% set ns = namespace(states=[]) %}
        {% for s in states.sensor | selectattr('attributes.device_class', 'equalto', 'power') | list %}
          {% if s.attributes.source_entity in group_entities %}
            {% set ns.states = ns.states + [ s.state | float ] %}
          {% endif %}
        {% endfor %}
        {{ ns.states | sum | round(2) }}
      device_class: power
      state_class: measurement
      icon: mdi:transmission-tower
```