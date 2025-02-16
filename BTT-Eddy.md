## BTT Eddy

`eddy-ng` supports the BTT Eddy well. Because of the compact size of the Eddy, it's easier to use it on many toolheads. The downside is that the compact coil size makes it more difficult to calibrate, especially for tap. However, once calibrated, it works very well.

You will need to rebuild the Klipper firmware after installing `eddy-ng` and re-flash your Eddy. You can [follow the Compiling Firmware instructions here](https://github.com/bigtreetech/Eddy?tab=readme-ov-file#compiling-firmware), *but skip the `git checkout master` part*.

A sample configuration is below:

```
# For Eddy USB/Duo, include the mcu and temperature sensor sections.
# Omit for Eddy Coil
[mcu eddy]
# Or whatever is appropriate for CAN
serial: /dev/serial/by-id/usb-Klipper_rp2040_5044340310A9D51C-if00
restart_method: command

[temperature_sensor btt_eddy_mcu]
sensor_type: temperature_mcu
sensor_mcu: eddy
min_temp: 10
max_temp: 100

[temperature_sensor btt_eddy]
sensor_type: Generic 3950
sensor_pin: eddy:gpio26

# For all Eddy (USB/Duo/Coil)
[probe_eddy_ng btt_eddy]
sensor_type: btt_eddy
# Eddy USB/Duo values below. For Eddy Coil, replace these two with mcu/bus for your setup.
i2c_mcu: eddy
i2c_bus: i2c0f
x_offset: # INSERT VALUE FOR YOUR PROBE POSITION
y_offset: # INSERT VALUE FOR YOUR PROBE POSITION 
```

## Updating from stock Klipper/Eddy support

If you are moving from an existing BTT Eddy setup, you will need to comment out/remove your `probe_eddy_current` section. Make sure to also remove the `probe_eddy_current` section from the saved_variables section at the end of `printer.cfg`. (If you don't, Klipper will give errors about missing required config options.)

Also, I recommend changing your `temperature_probe btt_eddy` section to `temperature_sensor`. `temperature_probe` provides no value with eddy-ng.

There are also a number of added macros in the stock BTT Eddy files are not needed, and will cause problems. Comment them out. Or, better yet, create a new `eddy-ng.cfg` configuration file create a setup from scratch as above. This will make it easy for you to switch back and forth, so that you can quickly go back to the previous eddy setup if things don't work for you.

