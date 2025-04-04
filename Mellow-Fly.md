# Mellow Fly boards

Mellow toolboards such as the SHT36 are supported by `eddy-ng`. These "Pro" version
of these boards have a built-in LDC1612 sensor and are connected to the mainboard
via USB or CAN.

## Hardware setup

The Mellow Fly sensor board should be placed around 5mm-6mm above the nozzle.

## Software setup

Build and flash your Mellow Fly board. (TODO: instructions)

Sample Mellow Fly configuration:

```
[probe_eddy_ng mellow_eddy]
sensor_type: mellow_fly
i2c_mcu: # whatever is appropriate
i2c_bus: # whatever is appropriate
x_offset: ...
y_offset: ...
```
## Notes

The Mellow sensor generally works with a Drive Current setting of 15,
which should be valid across the entire 0mm-15mm range. If the minimum
valid height range is too high, this usually means the sensor is
mounted too low.

