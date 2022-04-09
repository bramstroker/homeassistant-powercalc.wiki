# Frequently Asked Questions

- [What is the difference between power and energy?](#what-is-the-difference-between-power-and-energy)
- [Why is no power sensor appearing for my light?](#why-is-no-power-sensor-appearing-for-my-light)
- [I don't see energy appearing in the energy dashboard, why is that?](#i-dont-see-energy-appearing-in-the-energy-dashboard-why-is-that)
- [How can I setup an energy sensor for a device which has no entity in HA?](#how-can-i-setup-an-energy-sensor-for-a-device-which-has-no-entity-in-ha)
- [My light model is not supported, what can I do?](#my-light-model-is-not-supported-what-can-i-do)

## What is the difference between power and energy?

**power** is measured in Watt (W) and represents the instantaneous power your device is consuming.  
**energy** is measured in kWh or Wh and indicates how much power is used over time. When you have a device is 1000 Watt and you leave it one for one whole hour you have used 1000 Wh or 1 kWh.  
Powercalc also uses this terminology to name your sensors. It creates a `_power` and `_energy` sensor by default.

## Why is no power sensor appearing for my light?

- Make sure you have `powercalc:` entry added to your configuration. 
- Check if your light model is in the [supported models list](https://github.com/bramstroker/homeassistant-powercalc/blob/master/docs/supported_models.md)
- Check the HA logs for errors

## I don't see energy appearing in the energy dashboard, why is that?

It can take up to an hour for HA to gather statistics for the energy sensor. So when it is not appearing immediately just wait for a bit.

## How can I setup an energy sensor for a device which has no entity in HA?

See the [Daily fixed energy](https://github.com/bramstroker/homeassistant-powercalc#daily-fixed-energy) option in the Readme.

## My light model is not supported, what can I do?

New LUT files are created by measuring the light bulbs using an automated script. 
To run this script you'll need the bulb itself, a smart plug , some technical affinity and some time. See [Contributing new light](https://github.com/bramstroker/homeassistant-powercalc/wiki/Contributing-new-lights) for some documentation how to do this.

When you can't contribute for whatever reason you can request a new light model on the [discussion section](https://github.com/bramstroker/homeassistant-powercalc/discussions/categories/request-light-models). However it is no certainty if and when it will be added.

Alternatively you can use the `fixed` or `linear` modes for manual configuration to get an approximation. 
