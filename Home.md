<img align="left" alt="eddy-ng" src="https://github.com/user-attachments/assets/b4fe8581-0d81-40e6-a82c-b0a96e82b1f9" width="150px"> 

# eddy-ng

_eddy-ng_ improves the Eddy current probe support in Klipper to add accurate Z-offset setting by physically making contact with the build surface. These probes are very accurate, but suffer from drifts due to changes in conductivity in the target surface as well as changes in coil parameters as temperatures change. Instead of doing temperature compensation, the approach _eddy-ng_ takes a more physical approach:

1. Calibration is performed at any temperature (cold).
2. Z-homing via the sensor happens using this calibration, regardless of current temperatures. This is a "coarse" Z-home -- it is not accurate enough for printing, but is sufficient for homing, gantry leveling, and other preparation.
3. A precise Z-offset is taken with a "tap" just before printing, with the bed at print temps and the nozzle warm (but not hot -- you don't want filament drooling or damage to your build plate).
4. At the same time as the tap, the difference between the actual height (now known after the tap) and what the sensor reads at that height is saved. This offset then gets taken into account when doing a bed mesh, because it indicates the delta (due to temperatures) between what height the sensor thinks it is vs. where it actually is.

This means that there will be nozzle-to-bed contact during step 3. The max limit of this contact is configurable; by default, it is _at most_ z=-0.250. This is not any worse than manually setting Z and stepping down one notch too far, and in general successful taps will not go beyond -0.100 or so.

> 🛑 Make sure that you read the "quad_gantry_level"/"z_tilt_adjust" sections of configuration below. Failure to set this up can cause your toolhead to crash into your build plate during these operations!

You'll need to be comfortable adding new files to your Klipper installation and re-flashing your sensor device or toolhead with updated firmware. If your current version of Klipper is too old, you may need to move to a newer version which may require reflashing the rest of your devices.

### Questions, Discussion, Help

Questions? Come ask on the Sovol 3D Printers Discord, you can find that one under discover tab in Discord -> "Sovol 3d Printers" and then the "eddy-ng" forum (Nothing Sovol-specific in `eddy-ng`, just where all this work started!)

You can also file issues in [this `eddy-ng` github repo](https://github.com/vvuk/eddy-ng/issues).

# Updates

## 22-Feb-2025

* Added `HOME_Z=1` optional parameter to `TAP`. If set, tap will now home the Z axis to the computed tap position instead of setting a G-Code offset.
* Support Z offset modifying and saving. After a tap (with or without `HOME_Z=1`), if the Z offset is manually modified, calling `Z_OFFSET_APPLY_PROBE` (via the save icons in Mainsail/Fluidd) will update `tap_adjust_z`.
* Added `max_errors` configuration to allow changing the number of sequential sensor errors that are to be ignored, instead of aborting the operation. The default is 0, meaning that any sensor error will abort tap/homing (this was the previous behaviour).
* New status values: `tap_adjust_z`: current tap_adjust_z value. `last_tap_z`: the last raw Z tap value (before adding tap_adjust_z).
* Wiki documentation updates will follow.

## 11-Feb-2025

* Fixed a bug that would cause tap to be detected later than it should. The value is the same, but the toolhead was moving more than it needed to be.
* Properly update `last_probe_value` status value, which is accessible to macros after a `EDDY_NG_PROBE`/`EDDY_NG_PROBE_STATIC` command.

## 8-Feb-2025

* Introduced `EDDY_NG_SETUP`, which attempts to set up and calibrate both homing and tap configurations automatically. If it doesn't work, the regular process can be used.
* `EDDY_NG_PROBE_STATIC` with `HOME_Z=1` will no longer print the probe results to the console. (This is typically used during homing, and the results are not very meaningful to view in the middle of homing.)

## 1-Feb-2025

* Changed the calibration Z start to 15.0 from 5.0. This significantly improves accuracy in the 5-10mm range, which is helpful for doing QGL or Z-Tilt adjustments higher up off the build plate in case drastic adjustments are needed. It's recommended to recalibrate, but not necessary. There is no need to recalibrate a separate tap drive current, if you have one.
* Added support for Mellow Fly boards. Use `sensor_type: mellow_fly`. _If you already already using a Mellow Fly board with the generic ldc1612 sensor type, you must recalibrate if you switch your sensor type! Don't home Z without recalibrating!_
* Improved `PROBE_EDDY_NG_PROBE_ACCURACY` to do something useful and report useful results. This command this will run a probe every 0.5mm starting from `Z` (5.0 by default) down to 0.5mm and report results.
* Introduced `write_tap_plot` boolean config, to disable writing the plot if desired. Computing the plot takes a few seconds on underpowered CPUs.
* Fixed `Already sampling!` error after a failed QGL.
* Fixed a miscalculation for LDC settle time, which could cause the sensor to occasionally incorrectly report sensor errors.
* Fixed old-API `run_probe` return value (for Kalico)

## 28-Jan-2025

* Made `butter` mode the default. `scipy` is not required to use it as long as the filter parameters are kept to the default, and the data rate is 250 (default) or 500. To use the previous detection mode, set `tap_mode: wma`, though there should be little reason to do so. If you have a tuned threshold, consider starting from the default (250) and re-tuning.

## 26-Jan-2025

* Introduced `tap_samples`, `tap_max_samples`, and `tap_samples_stddev` to specify the number of samples to average together, the maximum number of samples to take, and the maximum standard deviation any group of `tap_samples` needs to have in order to be used. This can greatly increase the accuracy of tap results by throwing out outliers. Default values are 3 samples, 5 max samples, and 0.025 standard deviation.
* Introduced `tap_mode` to specify different approaches for calculating the tap. Each mode has a different threshold value, so if you switch modes, either remove your threshold to use the default, or calculate it beforehand by using the `TAP` command with an explicit `MODE` and `THRESHOLD`. The two modes are:
  * `wma`: Computes tap position based on moving averages of the frequency and their derivatives. Very sensitive to noise. 
  * `butter`: Use a Butterworth filter to compute tap position. Much more accurate than `wma` and less sensitive to noise, it can greatly improve tap accuracy. Recommended, and is likely to become the default soon.
* Removed `scipy_*` options. These became the `butter` tap mode, which is now computed on the MCU.

# Requirements

## Hardware and Software
A printer running recent Klipper (using Python 3.x).

This should work on any LDC1612-based Eddy current probe. It has been tested:
  * BTT Eddy Duo (USB/CAN)
  * BTT Eddy Coil (I2C)
  * Cartographer (v3) (USB/CAN)
  * Mellow FLY (USB/CAN)

It should work with any LDC1612-based probe (Cartographer, Mellow Fly Pro, etc.) with additional configuration, some of which will need to be made in the code and some that can be made in config files.

## Probe location
Tap functionality and accuracy are highly sensitive to the distance between the probe coil and the tip of the nozzle. Best success seems to be with the coil of a BTT Eddy mounted at about 2.95mm above the tip of the nozzle. Note that this refers to the _bottom of the coil PCB_, not the bottom of the case. (The case wall is about 1.2mm thick.)

The sample size for this is small, so please give things a try even if your sensor is not at this height. Docs below will give you ways to diagnose whether things are working and how well.

Known good working mounts are listed below.
  * Sovol SV08 stock toolhead:
    * [Vlad's hacky mount](https://www.printables.com/model/1147774-sovol-sv08-btt-eddy-mount-for-tap)
    * [Rappetor's mount (low version only)](https://www.printables.com/model/968900-sovol-sv08-btt-eddy-mount)
    * [HVFdesigns' nice minimal SV08 mount](https://makerworld.com/en/models/972760#profileId-944824)

# Klipper setup

Clone this repository and run the install script:

```
cd ~
git clone https://github.com/vvuk/eddy-ng
```

2. Run the install script:

```
cd ~/eddy-ng
./install.sh
```

(If your klipper isn't installed in `~/klipper`, provide the path as the first argument, i.e. `./install.sh ~/my-klipper`.)

## Updating

Run a `git pull` and then run `./install.sh` again:

```
cd ~/eddy-ng
git pull
./install.sh
```

## Updating klipper

If you experience problems with updating Klipper via git commands after installing, clear out the changes made first:

```
cd ~/klipper
git restore src/Makefile klippy/extras/bed_mesh.py
```

And then update Klipper. Run `install.sh` again after updating.

## Moving from the full repository

If you have already set this up using my full Klipper repository, simply `git checkout master` (or whatever Klipper branch you'd like to use -- you can use KAIUH for this as well) to revert back to the normal Klipper repo, and then follow the `install.sh` instructions as described above.

## Installing `plotly` and `scipy` (highly recommended)

If you install `plotly` in your klipper python venv, some very helpful graphs will be generated that can help you (and me) diagnose issues. Installing `scipy` adds more detail to the plot and allows for more filter configuration. Often this is as simple as:

```
~/klippy-env/bin/pip3 install plotly scipy
```

(You may need to modify this if your Klippy venv is in a different location.)

Graphs are generated in `/tmp` -- it's handy to start a web server there by running `cd /tmp ; python3 -m http.server` so that you can just reload graphs as they're generated. This server listens on port 8000 by default, so for example a tap graph would be at `http://your-printer:8000/tap.html`

--------

# Configuration

## Probe setup

### Using BTT Eddy

You will need to rebuild the firmware and re-flash your Eddy. You can [follow the Compiling Firmware instructions here](https://github.com/bigtreetech/Eddy?tab=readme-ov-file#compiling-firmware), *but skip the `git checkout master` part*.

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
sensor_type: ldc1612
# Eddy USB/Duo values below. For Eddy Coil, replace these two with mcu/bus for your setup.
i2c_mcu: eddy
i2c_bus: i2c0f
x_offset: # INSERT VALUE FOR YOUR PROBE POSITION
y_offset: # INSERT VALUE FOR YOUR PROBE POSITION 
```

If you are moving from an existing BTT Eddy setup, you will need to comment out/remove your `probe_eddy_current` section. Klipper will give errors about missing required config options. This is because the saved values section "defines" these sections, even if they're not present elsewhere. The easiest way around this is to copy the saved values directly into your config (removing the `#*#` prefix). Also, I recommend changing your `temperature_probe btt_eddy` section to `temperature_sensor`. `temperature_probe` provides no value with eddy-ng.

There are also a number of added macros in the stock BTT Eddy files are not needed, and will cause problems. Comment them out. Or, better yet, create a new `eddy-ng.cfg` configuration file create a setup from scratch as above. This will make it easy for you to switch back and forth, so that you can quickly go back to the previous eddy setup if things don't work for you.


### Using Cartographer

_Note: Cartographer hardware support has only been lightly tested! Please report back with how it goes for you._

Building for Cartographer hardware requires additional files not present in the `eddy-ng` repo. Specifically, you'll need the changes in the src/stm32 directory in [this commit](https://github.com/vvuk/klipper/commit/b17c55ed7c0ac5caaffd09b0c6c3596290082367). (If that doesn't mean anything to you, apologies -- proper support/integration will show up soon.)

You'll need to build and flash your Cartographer with a new Klipper firmware build. Select `STM32` -> `STM32F042`, `8kb flash offset`, `24MHz reference clock`. Under "Optional features", disable everything except for ldc1612. Run `make`, then `make flash FLASH_DEVICE=/dev/serial/by-id/...Cartographer...`. You can go back to the original Cartographer firmware by [following the Cartographer instructions](https://docs.cartographer3d.com/cartographer-probe/firmware).

Sample Cartographer configuration:

```
[mcu carto]
# Note: this changes to usb-Klipper from Cartographer
serial: /dev/serial/by-id/usb-Klipper_stm32f042x6_060001001143304146393320-if00
restart_method: command

[probe_eddy_ng btt_eddy]
sensor_type: cartographer
i2c_mcu: carto
i2c_bus: i2c1_PB6_PB7
x_offset: ...
y_offset: ...
```

### Using Mellow Fly boards with LDC1612 sensors

Build and reflash your Mellow Fly board. (TODO: instructions)

Sample Mellow Fly configuration:

```
[probe_eddy_ng mellow_eddy]
sensor_type: mellow_fly
samples_per_second: 500 # 250 by default
i2c_mcu: # whatever is appropriate
i2c_bus: # whatever is appropriate
x_offset: ...
y_offset: ...
```

### Moving from other probes

There's no specific information here, unfortunately! You'll need a `probe_eddy_ng` section that specifies the mcu your sensor is on, and your i2c information (`i2c_mcu/_bus/_address`). You may also need to update frequencies and other configuration values in `ldc1612_ng.py`.


## Homing, Leveling, and Meshing

A few homing, leveling, and meshing features need some additional configuration for optimal and safe performance.

### `safe_z_home`

The probe must be over the bed when you home Z. Ensure you have `safe_z_home`, `homing_override`, or some other set up to move your toolhead to be over the bed before Z is homed.

### `quad_gantry_level`

Quad gantry leveling will take place at whatever value `horizontal_move_z` is set to, which by Klipper default is 10mm. This is rather high, and precision won't be great. However, because the toolhead will move to the QGL points at this height, using a low value risks the nozzle crashing into the bed if the gantry is very askew.

In order to work around this, it's best to do QGL in two stages: once at a high height (5-10mm) to correct any major issues, and then finish with a low (2mm) QGL to more precisely tune it. The below macro does this. (Thank you to the Mellow folks for [this suggestion in their docs](https://mellow.klipper.cn/en/docs/ProductDoc/ToolBoard/fly-sht36/sht36_v3/1612#quad_gantry_level-bed-probing-optimization)!)

```
[gcode_macro QUAD_GANTRY_LEVEL]
rename_existing: _QUAD_GANTRY_LEVEL
gcode:
    SAVE_GCODE_STATE NAME=STATE_QGL
    BED_MESH_CLEAR
    # if QGL has not been done yet, correct for any major skew first
    {% if not printer.quad_gantry_level.applied %}
    _QUAD_GANTRY_LEVEL horizontal_move_z=10 retry_tolerance=1      
    {% endif %}
    # Finish off with a low QGL for precision
    _QUAD_GANTRY_LEVEL horizontal_move_z=2
    RESTORE_GCODE_STATE NAME=STATE_QGL

```

### `z_tilt_adjust`

Like `quad_gantry_level`, this adjustment will take place at whatever `horizontal_move_z` is set to. If Z Tilt has not been done yet, using too low of a value may cause the toolhead to crash into the bed if there is significant skew. The following macro will first do a coarse tilt adjust, and then a fine tuned one at a more accurate level.

```
[gcode_macro Z_TILT_ADJUST]
rename_existing: _Z_TILT_ADJUST
gcode:
    SAVE_GCODE_STATE NAME=STATE_Z_TILT
    BED_MESH_CLEAR
    {% if not printer.z_tilt.applied %}
    _Z_TILT_ADJUST horizontal_move_z=10 retry_tolerance=1
    {% endif %}
    _Z_TILT_ADJUST horizontal_move_z=2
    RESTORE_GCODE_STATE NAME=STATE_Z_TILT
```

### `bed_mesh`

`bed_mesh` will work best with `horizontal_move_z` to `2.0`. This parameter sets the height that bed meshing is done at, and if it's a fairly low value with good precision. There is no retraction and Z movement with eddy probes, as scanning can be done at any height. There is no advantage to moving the toolhead up and down when probing with Eddy current probes; in fact, it likely reduces precision.

--------

# Calibration and Homing

## Initial verification

After flashing and configuring everything, make sure that we can communicate with the sensor. Run:

```
PROBE_EDDY_NG_STATUS
```

(`PES` for short -- there's a few short commands because I've been typing them a ton)

If you see something like:

```
Last coil value: 3189314.38 (-infmm) raw: 0x4409e8b
  (Not calibrated) status: 0x48 UNREADCONV1 DRDY
```
or `status: 0x0`, you're good.

If you see `raw: 0x0` then no data's coming through yet. Give it a sec and try `PES` a a few more times. If you get no data, but no error, it's safe to continue. If nothing works, look at your klippy logs and file a Github issue.

## Calibration

The sensor must be calibrated before it can be used for homing or tapping.

Start by homing XY:
```
G28 X Y
```
(make sure you have a space between X and Y)

Heat your bed to 50-60C or so. This helps with setup finding values that will work across temperatures; in some situations, setup can find a configuration that works while cold, but not when warmed up. Move your toolhead to the center or to some convenient paper-calibration position. Start the setup process with:

```
PROBE_EDDY_NG_SETUP
```

This will have you set a manual Z and then try to find setup parameters. You don't have to be super precise with the paper test, just "good enough" is fine.

If everything succeeds, jump down to "Post Calibration" below. Otherwise, you may need to do manual calibration. You may also need to do manual calibration if you need to choose specific drive currents if the ones chosen by setup are not appropriate.

## Manual Calibration

The sensor must be calibrated before it can be used for homing or tapping.

Start by homing XY:
```
G28 X Y
```
(make sure you have a space between X and Y)

Move your toolhead to the center or to some convenient paper-calibration position. Start calibration with:

```
PROBE_EDDY_NG_CALIBRATE
```

Do this with the bed warm, 50-60C should be sufficient. It can also be done cold, but there are scenarios where the sensor will be unable to detect the bed at warmer temperatures and this will help sort those out before you get to a print. You don't have to be super precise with the paper test -- it doesn't have to be the perfect friction feel of the paper. Just "good enough" is fine.

The calibration process writes out `/tmp/eddy-calibration.csv` -- this file is useful for debugging. If you installed Plotly as recommended above, you will also have `/tmp/eddy-calibration.html` that you can open with a web browser for an interactive graph.

Calibration will print out some useful values:

```
Calibration for drive current 26: height: 0.005 to 4.995, freq spread 2.12% (max freq: 3075681.0), RMSE F->H: 0.0003, H->F: 2.98
```

This is a good result. On a BTT Eddy, you'll probably see `height: 0.040 to 4.995` (or some other values that don't quite go down to 0.0). That's fine.

Calibration failed? Jump down to troubleshooting.

## Post Calibration

If everything completes successfully, don't save yet! First, test things out:

```
PROBE_EDDY_NG_PROBE_STATIC      (PEPS for short)
```

You should see a reasonable height come back. Try homing below first before saving.

## Homing

> ⚠️ You must have `safe_z_home` or a `homing_override` set up to move your toolhead to be over the bed before doing a Z home. The sensor needs metal underneath it, and if you try to home at 0,0 you'll have a bad time depending on the location of your sensor.*

Now, you can try homing Z.

***⚠️ Watch your printer the first time and be ready to hit the e-stop or pull the power in case something goes wrong! If homing fails, your printer will keep trying to push your toolhead through your build plate. ***:

```
G28 Z
```

If everything's good, move the toolhead down to 2mm. Run `PEPS` again: the probed height you get back should be close to 2.0, +/- 0.025mm or so. It should be most accurate in the 1mm-3mm range; try a few different positions. If it's not or somehow seems wildly off, try recalibrating.

If you get errors, e.g. `Error during homing z: Sensor error ...`, jump down to Troubleshooting.

Now, run `SAVE_CONFIG`.

## Safety/functionality checks

You should now verify a few things:

1. `PROBE_EDDY_NG_PROBE_STATIC` should give pretty accurate values when you move your toolhead to the 1-3mm range, and mostly accurate up to 5mm.

2. `PROBE_EDDY_NG_PROBE_ACCURACY` should work fine, and should report back a fairly accurate probe.

3. Make sure you have `QUAD_GANTRY_LEVEL` set up according to the instructions in this document to avoid potential nozzle crashes, then check that `QUAD_GANTRY_LEVEL` succeeds.

4. `BED_MESH_CALIBRATE METHOD=rapid_scan` should succeed.

--------

# Tap

The "tap threshold" is essentially how long to wait after the system thinks that the toolhead has physically stopped moving down. It's not based on time, but instead on the rate of change of the sensor's frequency values. Higher threshold values will result in a longer "wait" before a tap is recognized.

The default `TARGET_Z` is `-0.250` and the default threshold is `1000`. These default values are configurable in the settings, or you can specify them to the commands to fine tune.

Tap depends on detecting when the sensor (thus toolhead) is no longer getting closer to the build plate. This should be caused by your nozzle touching the build plate. It will also be caused by extra filament goop at the tip of your nozzle, leading to wrong (way too high) z offset results. Ensure your nozzle is clean before doing a tap (see below for macro suggestions).

There is also usually some flex in the entire printer that can absorb some force when the initial contact happens. This means that the contact may be detected a little later than the first time the nozzle actually touched the plate. You can use the `tap_adjust_z` parameter to add a value to the calucated height, because this amount of flex generally won't change.

There are two ways that tap is calculated: one on the sensor itself, and a second afterwards using the `scipy` module and a more extensive filter mechanism. By default, only the sensor value is used, though both are printed. The alternate tap calculation mechanism is described below.

## First Tap

With XYZ homed, try:

```
PROBE_EDDY_NG_TAP
```

This will make contact with your build plate -- maximum contact -0.250, which is the default target Z at a default 3mm/s; the risk of build plate or nozzle damage is minimal, but if you're concerned you can experiment with `TARGET_Z=-0.100`. You can also specify `SAMPLES=1` to only do one sample. If it is successful, it will set a Z-offset as well as a "tap offset", which is used for more accurate bed meshing following a tap. 

This command will write out `/tmp/tap-samples.csv` on both success and failure. If you have problems, save this file and include it in a Github issue to help me diagnose.

If you installed Plotly, a graph will be generated in `/tmp/tap.html`. See "Tap Graph" below for information about how to read this graph.

If you see errors, e.g. `Error during homing probe: Sensor error (ldc status: UNREADCONV1 DRDY` and `Tap failed at xxxx`, jump down to troubleshooting.

If you see "probe completed movement without triggering" errors, this means that the steppers moved down to `TARGET_Z` and the probe didn't trigger. You may also see a "successful" tap, but the value may be suspiciously close to your `TARGET_Z`. In both these cases, manually move the toolhead to TARGET_Z and check that it's actually making contact with the build plate (and not just lightly), as it probably won't be. Depending on your printer, you may need a lower `TARGET_Z`, or re-calibrating may help. The TARGET_Z number does not mean the toolhead will move to that Z; if all goes well, a tap will be detected and the toolhead will be stopped well before. (As an example, on my wet noodle Ender 3, I need `TARGET_Z=-0.500` for succesful taps, but typical Z offsets are in the -0.200 range.)

## Successful Tap

After a successful tap, you should verify two things:

First, check that `Z=0.0` feels reasonable. Put a piece of paper under the toolhead and manually move it down to 0 (or start at 0.5 and step down by 0.1). If everything worked well, there will be a good amount of friction.

If it's too much friction, or too little, run a few more taps. If the detection looks consistent, you can try to set `tap_adjust_z` to add a constant value. You can experiment with changing this value at runtime: `PROBE_EDDY_NG_SET_TAP_ADJUST VALUE=0.050`, then run `PROBE_EDDY_NG_TAP` again (see "Adjusting Tap Z" just below). The default tap setup does a maximum of 5 taps, looking for any 3 to have a standard deviation of 0.025 or less, and then takes the average of the 3. All of those values are configurable.

You can also look at the tap graph and see if tap detection looks early or late.

Second, do a bed mesh with `BED_MESH_CALIBRATE METHOD=rapid_scan`. If everything is working correctly, the bed mesh deviation at the tap point should be very close to 0 (+/-0.005).

### Adjusting Tap Z

When the toolhead comes into contact with the build plate and the steppers keep moving, the entire system flexes slightly, because the force that the steppers are exerting has to go somewhere. Depending on threshold, the stiffness of the rest of the system, and other factors, the detected tap Z offset may be (usually) slightly too low or (rarely) too high. You can use the config parameter `tap_adjust_z` to specify a fixed value that will be added to the calculated Z offset when tapping, e.g.:

```
tap_adjust_z: 0.025
```

You can figure out this value by doing a `TAP`, then manually moving the toolhead to 0.0 with a piece of paper underneath it. If it's too tight, move the toolhead up a bit until you get to what feels good to you for a first layer (don't forget to move up a bit higher and then back down to compensate for backlash). Once you get to what feels good, your Z position is your `tap_adjust_z`. You can set this value in your config or override it at runtime using a command like `PROBE_EDDY_NG_SET_TAP_ADJUST_Z VALUE=0.050`. This is useful if you want different `tap_adjust_z` values for different materials, as you can include this in your slicer or start print.

### Adjusting the Tap Threshold

Lower threshold values are beneficial only in order to have the tap operation make shorter contact with the build plate, but lower values also increase the chance of false positives.

The graph will show you a graph for "butter"; the threshold is compared to the distance between a peak and the next through, triggering as soon as that distance goes beyond the threshold. You can eyeball an appropriate threshold for your setup. You want the lowest value that won't trigger false taps earlier, plus a bit of margin.

### Alternate Tap Mode

The default tap mode is `butter`, which uses a Butterworth filter to accurately detect a tap. There is a less accurate moving-average mode called `wma` (this used to be the original mode, but was replaced). It may be useful in some situations; the threshold for this mode tends to be higher. But it's also just as likely to be removed in the near future. If you run into scenarios where `butter` does not give you a good result, but `wma` does -- please let me know!

### Tap Graph

If you install Plotly, you will also have `/tmp/tap.html` that you can look at:

![good-tap-graph](https://hackmd.io/_uploads/Sy4yNFVPJe.png)

You can click items in the legend to hide/show different lines, and you can scroll around and zoom in teh graph.

To read this graph, briefly:
- The `butter` line shows the filtered signal for `butter` mode. The threshold is compared to the distance between a peak and the next through (ignoring the first heavily wavy part of the signal graph). Note this will only show up on the graph if the `scipy` package is installed.
- The `accum` line shows the value that the tap threshold is compared to _for `wma` mode_.
- The current set tap threshold is shown as a dotted horizontal line
- Both what the sensor thinks the height is (`Z`) and where the toolhead thinks it is (`KinZ`) are shown. If a tap is done at the same temperature calibration was done at, these should be fairly close, especially at lower heights. At higher temperatures there may be a difference between these (and that's fine), but it typically shouldn't be more than 1mm.
  - At some point the `Z` will flatten out while `KinZ` continues decreasing. This is the point of contact with the bed (the sensor isn't getting any closer, even though the steppers think they're moving the toolhead lower).
- The `Freq` line is the raw frequency reading from the sensor (this is converted into `Z` based on the calibration data). `wma`, `wma_d`, `wma_d_avg` are a windowed moving average of the frequency, the derivative of that, and the average of that. These are used to calculate the `accum` value.
- Two vertical lines are shown -- the second is the point at which tap triggered, and the first is the start of the tap, which is the position that's reported as the tap position.
- 
It's hard to see in the above graph because the actual "tap" happens all the way on the right edge. A full graph where the toolhead completes the movement without a tap being detected (on purpose, by setting the threshold very high) looks like this:

![image](https://hackmd.io/_uploads/SJ21FvrDyg.png)

The blue line (Z from sensor) flattens out before the red line (stepper Z), meaning that the sensor stopped moving closer to the plate even though the steppers wanted it to. That's the tap point.

## Macros

### Homing

⚠️ You must have `safe_z_home` or a `homing_override` set up to move your toolhead to be over the bed before doing a Z home. The sensor needs metal underneath it, and if you try to home at 0,0, you'll have a bad time depending on the location of your sensor.*

A suggested Z homing sequence can look like this (via `homing_override`):

```
    G28 Z                      ; do the coarse home
    G90                        ; set absolute positioning
    G0 Z2 F1000                ; to 2mm -- home height (or whatever you'd like), for maximum sensor accuracy
    G4 S1                      ; chill for a sec
    M400                       ; wait for move to finish
    PROBE_EDDY_NG_PROBE_STATIC HOME_Z=1 ; read the current exact height from sensor and home Z to it
    G0 Z5 F1000 ; to 5mm as home
```

Doing a `PROBE_STATIC` with `HOME_Z=1` isn't strictly necessary (in other words, this could just be a straight `G28 Z`), but it can help give a more precise general Z home. Tap will take care of setting an accurate z offset.

### Start Print

A suggested start print flow is:

1. Home (G28)
2. Heat soak
3. QGL
4. Clean nozzle at 150C. You can go higher, but be aware of filament oozing out of your toolhead at higher temps which will throw off tap.
5. Move the toolhead to a position where you'd like to tap to set the Z offset from. This can be the center position, a position based on what you're printing, or somewhere else.
7. `PROBE_EDDY_NG_TAP` -- this will _overwrite_ any current GCode "Z Offset". However, any changes to Z Offset after this point will work as normal (i.e. babystepping or slicer GCode).
8. Clean nozzle again at regular temp (this may not be necessary, because if the nozzle was dirty it would affect tap).
9. Bed mesh
10. Print

Depending on what your start print macros are, you'll generally only need to insert the lower temperature nozzle clean and the `TAP`. Make sure `TAP` happens _after_ QGL and _before_ bed mesh. The `TAP` command also computes a probe reading height offset that makes bed mesh more accurate.

### End Print

`PROBE_EDDY_NG_TAP` sets both the z offset and a "tap offset" that's applied to bed mesh and other probe operations.
These are only valid for the previous tap. I suggest clearing the tap offset at the end of a print (and probably the
z offset as well) to avoid confusion:

```
PROBE_EDDY_NG_SET_TAP_OFFSET VALUE=0
```

I also `BED_MESH_CLEAR` here, because I build an adaptive bed mesh, and it doesn't make sense to keep it around.

# Troubleshooting

### Sensor errors during homing

If you see errors like this:

```
Error during homing z: Sensor error (ldc status: UNREADCONV1 ERR_ALE)
```

This indicates an "amplitude error", and is usually caused by one of two things:

- Eddy coil mounted at wrong offset from nozzle (either too high or to low)
- Wrong drive current is set for coil

The default drive current is 15. In some cases, some additional current can help, but it can also introduce errors in the other direction.

See "Drive Currents" below.

### Sensor errors during tap operations

These are the same cause as errors during homing, but if the errors appear only during tapping, you can increase your drive current for tap operations only. See "Drive Currents" below.

### Tap stopping too early with the toolhead in the air

This is caused by the tap threshold being too low and triggering before nozzle-plate contact occurs. Looking at the plot can help identify what's going on.

Also verify that there is no filament on your nozzle. Tap detects physical contact, but if there's a bit of filament at the tip, that will count, too.

### Tap erroring with "Probe completed movement before triggering"

This is caused by one of two things:

1. The tap threshold is too low, and a tap isn't detected before the toolhead reaches the target position (default -0.250).
2. The base sensor calibration is too far off, and actual zero is lower than -0.250 on the Z axis.

To check the second one, put a piece of paper under the toolhead and manually move the toolhead to 0. Then keep stepping it downwards by 0.1 until you can no
longer move the paper (or it's very difficult). If this is below -0.250, you can redo calibration, or you can set a lower tap target Z; but be aware that this
increases the amount of nozzle-build plate contact.

If it's not the second one, then looking at the plot can help identify what's going on with the threshold value.

### "Already sampling" error

If you see errors like this:

```
EDDYng Already sampling
```

This often happens after a `QUAD_GANTRY_LEVEL` aborts due to increasing offset values. Unfortunately the way
that error is reported doesn't seem to go through the normal command error paths. A `RESTART` is required.
(TODO: add a `PROBE_EDDY_NG_STOP_SAMPLING`) If you see this and there wasn't an aborted QGL or bed mesh,
please file a bug.

## Drive Current Configuration

(You can skip this explanation and jump down to commands to run to try to fine tune, but the explanation helps understand what's going on!)

The LDC1612's "drive current" setting controls the amount of current supplied to the LDC sensor's inductor. This directly affects the sensor's oscillation amplitude and sensitivity. A higher drive current leads to stronger oscillations, and may be necessary to overcome oscillation damping caused by stronger Eddy currents when the sensor is close to the target.

The design of the sensor coil heavy influences both the drive current necessary and the sensor resolution. The BTT Eddy in particular may need adjustment here, while Cartographer should work for all use cases with the default value (26).

At some distances both too close and too far from the target, the LDC chip will see either too high amplitudes or too low amplitudes for detection. These will result in no sensor data being provided, and the sensor won't be usable in that range. _The offset of the sensor coil from the toolhead also influences this_ --- ultimately it's the distance between the sensor coil and the conductor that matters, but we care about the final distance between the toolhead and the bed.

For homing, the sensor needs to provide data from *~5mm down to ~1mm* of toolhead-to-bed distance. Because the Z axis isn't homed at this point, for homing to succeed, the sensor needs to move first through the detected height given by adding `home_trigger_height` (default 2.0) and `home_trigger_safe_start_offset` (default 1.0). Calibration needs to succed at 1.0mm above this range. So, with default settings, calibration must succeed in the 4mm down to 1mm range.

For tap, the sensor needs to provide data from *~3mm down to ~-0.250mm (i.e. pressing into the bed)*. The tap start height is configurable via `tap_start_z`, or via the `START_Z` parameter to the tap command. For example, if your sensor can only reliably provide data from 2.9mm down to -0.250mm, you can set `tap_start_z` to 2.9.

Sometimes, these ranges can be handled better with different drive current settings. The configuration `reg_drive_current` is the drive current used for homing. `tap_drive_current` is used for tap, and defaults to `reg_drive_current` if not set.

> Running calibration will default to the `reg_drive_current` value. But if `tap_drive_current` is different, you need to calibrate that value as well by running `PROBE_EDDY_NG_CALIBRATE DRIVE_CURRENT=[value]`.

### Figuring out appropriate drive current settings

With the probe about 10mm off the bed `LDC_NG_CALIBRATE_DRIVE_CURRENT CHIP=[your chip name]` (e.g. `btt_eddy`) can give a good starting point. This will vary significantly with the type of sensor --- BTT Eddy will have a different base drive current than a Cartographer.

If you are seeing `No samples received` errors or `Sensor error` during homing or tapping, verify your drive current settings. Use:

```
PROBE_EDDY_NG_TEST_DRIVE_CURRENT
```

This command takes three arguments:
* `DRIVE_CURRENT` -- the drive current to test. Defaults to `reg_drive_current` if not specified.
* `Z_MAX` -- what Z to start sampling at. Defaults to `calibration_z_max` (5.0)
* `Z_TARGET` -- what Z to move down to while sampling. Defaults to 0.010

At the end, it will print the minimum and maximum Z value where samples were received. This may be a smaller range than Z_MAX..Z_TARGET -- with your sensor mounted at the position it's in, that's the (toolhead Z) range at which samples can be detected.

You can try with a higher drive current, for example `PROBE_EDDY_NG_TEST_DRIVE_CURRENT DRIVE_CURRENT=16` if your default setting is 15. You can also try with a lower value. It's not recommended to increase the drive current by more than a few steps. (The values range from 0..31, and the actual current is given in the LDC1612 datasheet.)

If you are unable to find a good drive current for both homing and tap operations, your remaining option is to move the sensor higher or lower relative to the nozzle.

You can also experiment with moving the toolhead to a Z position where you have problems, and then using the low-level `PROBE_EDDY_NG_STATUS` command to look at the low-level status of the sensor. You may need to run this a few times to capture an up-to-date error. You can also change the current drive current via `LDC_NG_SET_DRIVE_CURRENT CHIP=[your chip] VAL=xx`.

### That's too many words

1. Move the toolhead to approximately 10mm off the bed. (Note: if you are unable to home Z at all, do a manual Z home first.)
2. Run `LDC_NG_CALIBRATE_DRIVE_CURRENT CHIP=[your chip name]` (your chip name is the `...` part of `[probe_eddy_ng ...]` in your config)
3. Take note of the value it shows.
4. Run `PROBE_EDDY_NG_TEST_DRIVE_CURRENT DRIVE_CURRENT=[that value]`. Take note of the height range. If it includes the 1mm..4mm range, this is a good drive current for homing. Set `reg_drive_current: ...` to this value in your config. If the height goes all the way down to 0.0xx, this should be a good drive current for tap operations as well. In that case, stop here. If it doesn't go down to 0.0xx, continue.
5. If the range that's returned is higher than the range needed for home and/or tap, run again with `DRIVE_CURRENT=` 1 higher than previously. If the range returned is lower, run with 1 lower.
6. Try to find an appropriate drive current for homing and tapping. When you find a drive current for tap that's different than the homing one, set `tap_drive_current: ...` in the config.
7. If you're unable, consider moving the sensor higher or lower.

# Configuration and Command Reference

## Configuration

The configuration options and their default values are listed here. These configuration options go in your `[probe_eddy_ng ...]` section. Do not make changes to any python files!

### Basic Configuration

* `probe_speed: 5.0` - The speed at which to perform normal homing operations
* `lift_speed: 10.0` - The speed at which to lift the toolhead during probing operations
* `move_speed: 50.0` - The speed at which to move in the xy plane (typically only for calibration)
* `home_trigger_height: 2.0` - The height at which the virtual endstop should trigger. A value between 1.0 and 3.0 is recommended, with 2.0 or 2.5 being good choices. This is also the height that is used for scanning operations.
* `x_offset: 0.0`, `y_offset: 0.0` - Probe position relative to the toolhead.
* `calibration_z_max: 5.0` - The maximum z value to calibrate from. 5.0 is a good default, calibrating from higher values is not needed. Calibration will automatically involve invalid values at the start and end of calibration.
* `reg_drive_current: 15` - The "drive current" for the LDC1612 sensor. This value is typically sensor specific and depends on the coil design and the operating distance. The default for BTT Eddy is 15. (A starting value can be obtained by placing the toolhead ~10mm above the bed and running `LDC_NG_CALIBRATE_DRIVE_CURRENT`.)

### Tap Configuration

* `tap_drive_current: 0` - The "drive current" to use for tap operations. If zero or not set, `reg_drive_current` is used. Tapping involves reading values much closer to the print bed than basic homing, and may require a different, typically higher, drive current. For example, BTT Eddy performs best with this value at 16. Note that the sensor needs to be calibrated for both drive currents separately. Pass the `DRIVE_CURRENT` argument to `EDDY_NG_CALIBRATE`.
* `tap_start_z: 3.2` - The Z position at which to start a tap-home operation. This height will need to be fine-tuned to ensure that the sensor can provide readings across the entire tap range (i.e. from this value down to tap_target_z), which in turn will depend on the tap_drive_current. When the tap_drive_current is increased, the sensor may not be able to read values at higher heights. For example, BTT Eddy typically cannot work with heights above 3.5mm with a drive current of 16 (but at drive current 15 cannot read values below 0.5mm)  (Note that all of these values are in terms of offsets from the nozzle to the toolhead. The actual sensor coil is mounted higher -- but must be placed between 2.5 and 3mm above the nozzle, ideally around 2.75mm. If there are amplitude errors, try raising or lowering the sensor coil slightly.)
* `tap_target_z: -0.250` - The target Z position for a tap operation. This is the lowest position that the toolhead may travel to in case of a failed tap. Do not set this very low, as it will cause your toolhead to try to push through your build plate in the case of a failed tap. A value like -0.250 is no worse than moving the nozzle down one or two notches too far when doing manual Z adjustment.
* `tap_mode` - How to compute the tap. Options are `wma` (default) or `butter`. `wma` uses a moving average derivative, `butter` uses a Butterworth filter which will be more accurate and less sensitive to noise.
* `tap_threshold` - The threshold at which to detect a tap. This value is sensor and tap mode specific. For `wma`, the default is `1000`. For `butter`, the default is `250`. A good value can be obtained by running `PROBE_EDDY_NG_TAP` and examining the graph. You can also experiment to arrive at this value. A lower value will make tap detection more sensitive. A higher value will cause the detection to wait too long before recognizing a tap. You can use a manual `THRESHOLD` parameter to the `TAP` command to experiment to find a good value. You may also need to use different thresholds for different build plates.
* `tap_speed: 3.0` - The speed at which a tap operation should be performed at. This shouldn't be much slower than 3.0, but you can experiment with lower or higher values. This shouldn't be too high, as Klipper needs some small amount of time to react to a tap trigger and the toolhead will still be moving at this speed even past the tap point. So, consider any speed you'd feel comfortable triggering a toolhead move to tap_target_z at.
* `tap_adjust_z: 0.0` - A constant additional amount to add to the computed tap Z offset. Use this if the computed tap is a bit too high or too low for your taste. Positive values will raise the toolhead, negative values will lower it.
* `tap_samples: 3` - The number of tap samples to consider when computing the tap offset.
* `tap_max_samples: 5` - The maximum number of tap samples to take before giving up.
* `tap_samples_stddev: 0.025` - The maximum standard deviation any `tap_samples` count samples must have in order to be considered. In other words, with the default configuration, 3 taps will be taken (`tap_samples`). If they have less than `tap_samples_stddev`, their average will be used. If they do not, additional taps will be taken up to `tap_max_samples` until a group of 3 samples has a low enough standard deviation.

## Commands

* `PROBE_EDDY_NG_STATUS` - Report the raw status value from the sensor.
* `PROBE_EDDY_NG_CALIBRATE` - Calibrate the probe.
  * `DRIVE_CURRENT=` - The drive current to calibrate
  * `Z_MAX=` - The Z height to start from calibration
  * `Z_TARGET=` - The Z target to calibrate down to
  * `SPEED=` - The speed at which to move the toolhead down (generally no need to change)
  * `LIFT_SPEED=` - The speed at which to move the toolhead up (generally no need to change)
* `PROBE_EDDY_NG_CLEAR_CALIBRATION` - Delete a saved calibration.
  * `DRIVE_CURRENT=` - What drive current to clear. If not specified, all calibration will be cleared.
* `PROBE_EDDY_NG_PROBE` - Probe the height using the sensor, moving the sensor to `home_trigger_height` first.
  * `DURATION=` - How long to capture samples for
* `PROBE_EDDY_NG_PROBE_STATIC` - Probe the current height using the sensor, without moving the toolhead.
  * `DURATION=` - How long to capture samples for
  * `DRIVE_CURRENT=` - What drive current to use
  * `HOME_Z=1` - If set, the Z axis will be re-homed based on this probe. (In other words, if the probe reports back 2.12mm, the Z position of the toolhead will be set to 2.12mm.)
* `PROBE_EDDY_NG_PROBE_ACCURACY` - Probe the sensor at various Z heights, reporting each value. For example, `PROBE_EDDY_NG_PROBE_ACCURACY Z=5.0 OFFSETS=-1,-2,-3,-4` will probe at 5.0mm, 4.0mm, 3.0mm, 2.0mm, and 1.0mm. (TODO: This command will be reworked.)
  * `Z=` - Start Z height
  * `OFFSETS=` - Comma-separated list of offsets from Z at which to probe. 
  * `DURATION=` - How long to capture at each sample
  * `SPEED=` - The speed at which to move the toolhead down
  * `LIFT_SPEED=` - The speed at which to move the toolhead up
* `PROBE_EDDY_NG_TAP` - Calculate a Z offset by touching the build plate.
  * `START_Z=` - Z positon to start the tap move at
  * `TARGET_Z=` - Z position to target the tap move
  * `MODE=` - Use the given tap mode (`wma` or `butter`)
  * `THRESHOLD=` - The tap detection threshold (Alias `TT=`)
  * `TAP_ADJUST_Z=` - A static value to add to the MCU-detected tap Z offset (overrides `tap_adjust_z`)
  * `SAMPLES=` - The minimum number of samples to take (overrides `tap_samples`)
  * `MAX_SAMPLES=` - The maximum number of samples to take (overrides `tap_max_samples`)
  * `SAMPLES_STDDEV=` - The maximum standard deviation a group of `SAMPLES` count taps must have to be valid (overrides `tap_samples_stddev`)
  * `SPEED=` - The speed at which to move the toolhead down (generally no need to change)
  * `LIFT_SPEED=` - The speed at which to move the toolhead up (generally no need to change)
  * `RETRACT=` - Whether to retract the toolhead after finishing the tap operation (1 or 0). Setting to 0 is useful for seeing how much contact is actually taking place during tap.
* `PROBE_EDDY_NG_SET_TAP_ADJUST_Z` - Set `tap_adjust_z`.
  * `VALUE=` - The value to set
  * `ADJUST=` - A value to add to the current tap adjust
* `PROBE_EDDY_NG_SET_TAP_OFFSET` - Set the tap offset used for scanning operations. It's recommended to reset this to 0 if the Z offset is cleared.
  * `VALUE=` - The value to set
  * `ADJUST=` - A value to add to the current tap offset
* `PROBE_EDDY_NG_TEST_DRIVE_CURRENT` - Test the given drive current in the given range, and report the Z range of valid samples.
  * `DRIVE_CURRENT=` - The drive current to use
  * `Z_MAX=` - The Z height to start from 
  * `Z_TARGET=` - The Z target to test down to