Mellow toolboards such as the SHT36 are supported by `eddy-ng`. These "Pro" versions have a built-in LDC1612 sensor and connect via USB or CAN.

## Hardware setup

The Mellow Fly sensor board should be mounted 5–6mm above the nozzle.

## Software setup

To set up your Mellow Fly board and CANBus communication, follow the steps in this order:

---

### 1. Prepare CANBus Networking

Follow the CANBus setup instructions here:  
👉 [Getting Started — CANBus Networking on the Host](https://canbus.esoterical.online/Getting_Started.html)

Summary:
- Enable `systemd-networkd`:
  ```bash
  sudo systemctl enable systemd-networkd
  sudo systemctl start systemd-networkd
  ```
- Disable wait-online service to speed up boot:
  ```bash
  sudo systemctl disable systemd-networkd-wait-online.service
  ```
- Configure CAN transmit queue length:
  ```bash
  echo -e 'SUBSYSTEM=="net", ACTION=="add", KERNEL=="can*", ATTR{tx_queue_len}="128"' | sudo tee /etc/udev/rules.d/10-can.rules
  ```
- Set up the `can0` interface at 1M baud:
  ```bash
  echo -e "[Match]\nName=can*\n\n[CAN]\nBitRate=1000000\nRestartSec=0.1s\n\n[Link]\nRequiredForOnline=no" | sudo tee /etc/systemd/network/25-can.network
  ```
- Reboot the host:
  ```bash
  sudo reboot now
  ```

Make sure you have proper 120Ω termination resistors at each end of your CANBus!

---

### 2. (If Needed) Set Up a Dedicated USB-CAN Adapter

If your host (e.g., Raspberry Pi) has no onboard CAN, install a USB CAN bridge following:  
👉 [Dedicated USB CAN Device Setup](https://canbus.esoterical.online/Dedicated_USB_Can_Device.html)

Supported adapters include BTT U2C, Makerbase UTC, Mellow UTOC, etc.

---

### 3. Flash Your Mainboard (If You Need a CAN Bridge)

If your mainboard is acting as the CAN bridge (for example an Octopus), you must flash it first:  
👉 [Mainboard Flashing Instructions](https://canbus.esoterical.online/mainboard_flashing.html)

Otherwise, skip this step if using a separate USB-CAN adapter.

---

### 4. Flash the Mellow Fly SHT36v3 Toolhead

Follow the detailed toolhead flashing instructions here:  
👉 [Toolhead Flashing Instructions](https://canbus.esoterical.online/toolhead_flashing.html)

And specifically for the Mellow Fly SHT36v3 hardware:  
👉 [Mellow Fly SHT36v3 Flashing Guide](https://canbus.esoterical.online/toolhead_flashing/common_hardware/Mellow%20Fly%20SHT36v3/README.html)

Summary:
- Use USB first to flash firmware.
- Enter DFU mode (BOOT + RESET buttons).
- Build Klipper firmware with:
  - **Microcontroller Architecture**: `STM32G0B1`
  - **Processor model**: Match your MCU (e.g., `STM32G0B1RE`)
  - **Communication Interface**: Start with **USB**.
- Flash using:
  ```bash
  make flash
  ```
- After flash, find your CAN UUID:
  ```bash
  ~/klipper/scripts/canbus_query.py can0
  ```

---

### 5. Finalize Configuration

Follow the final steps after flashing:  
👉 [Final Steps Guide](https://canbus.esoterical.online/Final_Steps.html)

Summary:
- Add your toolboard's CAN UUID to `printer.cfg`
- Verify Klipper detects the board
- Confirm communication stability

---

### 6. Example Toolhead Configuration

Use the configuration from Mellow official docs:  
👉 [Fly-SHT36 Official Config](https://mellow.klipper.cn/docs/ProductDoc/ToolBoard/fly-sht36/sht36_v3/cfg)

Example:

```ini
[mcu fly_board]
canbus_uuid: <your_fly_board_can_uuid>

[probe_eddy_ng mellow_eddy]
sensor_type: mellow_fly
i2c_mcu: fly_board
i2c_bus: 1
x_offset: -20
y_offset: 5
z_offset: 0
```

Replace `<your_fly_board_can_uuid>` with the UUID from `canbus_query.py`.

---

## Notes

The Mellow sensor generally works with a Drive Current setting of 15,
which should be valid across the entire 0mm-15mm range. If the minimum
valid height range is too high, this usually means the sensor is
mounted too low. Ensure the sensor is mounted around 5–6mm above the nozzle.

---
