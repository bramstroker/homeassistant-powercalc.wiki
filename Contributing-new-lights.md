## Warning!

Incorrect use of electrical and measuring devices carries a risk of electric shock (electrocution). It can cause serious injury or even death!

## Preparation

To start measuring you'll need the following:

- A computer (Windows, Linux, MacOSX) with Python 3.8 or higher
- Supported smartplug which can accurately measure small currents (Shelly, Kasa/Tapo, todo other recommendations)
- A fixture in which you can fit your light and a power plug on the other end which you can connect to your smartplug (TODO, add some pictures)

## Taking measurements

A script is available which will walk through different brightness and color settings and take measurements with your smart plug.
The script can be found at the following location: https://github.com/bramstroker/homeassistant-powercalc/tree/master/utils/measure
Follow the [readme](https://github.com/bramstroker/homeassistant-powercalc/tree/master/utils/measure/README.md) to get the script up and running.

Before you are going to take the actual measurements you have to select a `POWER_METER` and `LIGHT_CONTROLLER` by editing the `.env` file. You also need to set the credentials and information depending on which power meter and light controller you are using.

> NOTE: make sure you temporarily pause possible automations you have in HA for your lights, so the light won't be switched in the middle of measuring session.

Next, you'll need to take note of the `supported_color_modes` of the light you are about to measure. You can find that in "Developer tools" -> "States". Search for your entity there and look at the attributes column. For each of the supported color modes you need to run the measure tool.

Now start the script to begin the measurements:

`python3 measure.py`

The script will ask you a few questions and will start switching your light to all kind of different settings.
Depending on the selected color mode and sleep settings this will take a while. Somewhere from a few hours to 2 days.

### Troubleshooting
#### Tuya power plug will not connect
For Tuya measuring devices, disable or delete the plug from local tuya and reboot the plug as they only support 1 connection at a time.

#### The globe is not reading on my power meter

Sometimes, measuring multiple of the same light is required to get an accurate set of readings.

To do this, use the [group integration](https://www.home-assistant.io/integrations/group/) - ensure your lights are configured in an identical fashion.

#### Which color modes do I measure?

The best way to tell if unclear, particularly for Tuya based light models, is to check the raw contents of your `config/.storage/core.entity_registry` to find the `supported_color_modes` entry for your device.

Note: some lights incorrectly claim multiple modes which are incompatible. ie; Hue/Sat and Brightness. This conflicts with the HomeAssistant light model guidance.
For now, record for all modes, but submit a bug upstream.

## Measure smart speakers

For smart speakers (for example Sonos, Google Home etc) you can use the following procedure.
Typically these devices use more power depending on the volume level. We are going to use the linear strategy for this with the calibrate option.
To get started you can use the following model.json as your template:

To measure you can use average option of the measure tool. We are going to sample 60 seconds using the following command:
`python3 measure.py average 60` 

Docker: `docker run --env-file=.env bramgerritsen/powercalc-measure:latest average 60`

1. Measure the standby power of the speaker. Make sure your devices is in off or idle state in HA. Next run the measure command, and add the value to `standby_power` in model.json
2. Measure the power for each volume level, starting with 10 until 100 (with steps of 10 between). We do that by streaming a song from Spotify, recommended song Come Around Again by Armin van Buuren (https://open.spotify.com/track/55Y4oE6oE6XBT2e71vK2yA?si=4aaeb58ca55a4766). First set the volume level to 10 in HA with the mediaplayer control. Play the song and just after you start it run the measure command. Rinse and repeat 10 times. Add all the values to the calibrate table in model.json
3. Measure when muted. Play the song again and mute the volume with the mediaplayer control. Run the measure command again. Add this value to the 0 key in the calibrate table
4. Modify the other fields (name, measure_description, measure_device etc.) to match your case.

## Prepare / finalize the files

When the script has finished you can find the actual files in `/utils/measure/export` directory.

You can inspect the CSV files for correctness by checking for 0 values or large inconsistencies.
When everything looks fine you can safely remove the CSV file (only keep the .csv.gz file) as this is not needed when submitting to the repository.

Next create a manufacturer and model folders in data directory and copy the files there. See the other directories for examples how this is structured.

## Submitting your work with a Pull Request

To create a PR you first have to fork the repository (make your own copy). You can do that with the fork button on the top right.


### Common Problems

Some power sensors, such as Arlec PC191HA, PC287HA appear not able to sense small amounts of current/power.