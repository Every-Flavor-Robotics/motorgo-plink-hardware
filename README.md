# MotorGo Plink
## The aim of this project is to make a 4 DC motor drive compatible with the motorgo ecosystem - specifically designed for beginner roboticists.  It should be the form factor of a pihat, but capable of operating entirely on it's own as well.

![MotorGo Plink, top side](renders/plink_top_iso.png)

Docs and getting started: [plink.motorgo.net](http://plink.motorgo.net) (forwards to docs.motorgo.net/motorgo_plink)

Current build: **December 2026 production run** (files in [`motorgo_plink/production/reorder_2026-12`](motorgo_plink/production/reorder_2026-12)).  The silkscreen is unchanged from the first run, so the board still reads rev 1.  See [what changed](#what-changed-in-the-december-2026-build) below.

### Feature list:
- Esp32s3 with Wifi and BT connectivity
- Form factor of a PiHat (we do not currently have the EEPROM requirements of the PiHat Spec)
- DC barrel jack and on-board buck from 6-15V into 5V up to 6A  (enough to power pi4 and pi5)
- 6 dof IMU (LSM6DS3TR accel and gyro).  The magnetometer footprint is on the board but not populated in this build
- USB-C programming compatible with arduino IDE
- Qwiic port x2 for easy integration with sensors
- Full gpio breakout on 40Pin header + full RPi GPIO passthrough if using as a hat
- 4 bidirectional DC motor channels, current limited to 1.5A each channel
- 4 Encoder ports for use with EncoderGo 5pin jst for close loop feedback on each motor

### Specs:

| | |
|---|---|
| MCU | ESP32-S3-WROOM-1-N16R2: dual core 240 MHz, 16 MB flash, 2 MB quad PSRAM, 2.4 GHz WiFi + BLE 5, PCB antenna, rated to 85 °C |
| Motor drivers | 4x DRV8876 H-bridge (PH/EN mode), 0.7 Ω total on-resistance, 3.5 A peak rating |
| Motor current limit | 1.5 A per channel, set in hardware by a 2.2 kΩ IPROPI resistor on each driver |
| Motor voltage | Same as the input voltage, motors are driven straight from the barrel jack rail |
| Input voltage | 6 - 15 V on the barrel jack.  Buck starts at about 4.5 V |
| Barrel jack | 5.5 x 2.5 mm, center positive.  The more common 5.5 x 2.1 mm plugs do not fit over the 2.5 mm pin |
| Battery | 2S and 3S LiPo are fine (3S is 12.6 V full).  4S is NOT ok, the input capacitors are 16 V parts |
| 5 V rail | TPS54620 buck set to 5.1 V, up to 6 A, powers the Pi through the 40 pin header.  The rail sits one Schottky drop below the buck (about 4.7 - 4.8 V) because of the backpower diode |
| 3.3 V rail | AMS1117-3.3 from the 5 V rail |
| USB | USB-C, native ESP32-S3 USB (programming + serial), ESD protected.  A Schottky diode between the buck and the 5 V rail stops USB power from back-feeding the buck |
| IMU | LSM6DS3TR 6 axis accel + gyro on its own I2C bus |
| Encoder ports | 4x JST SH 5 pin (CS, SCL, SDA, 3.3 V, GND) for EncoderGo |
| Motor ports | 4x Molex KK 2.54 mm 2 pin |
| Qwiic | 2x JST SH 4 pin, 3.3 V I2C |
| Pi connection | 2x20 socket on the bottom plugs onto the Pi, 2x20 socket on top passes every Pi pin through |
| Buttons and LEDs | Boot and Reset buttons, power LED on 3.3 V, status LED on GPIO41, user LED on GPIO42 |
| PCB | 65 x 56 mm, 4 layer (signal / GND / GND / signal), 1.6 mm, 1 oz outer and 0.5 oz inner copper, lead free HASL, parts on both sides |

### Pin map:

| Function | ESP32-S3 GPIO |
|---|---|
| Motor 1 PH / EN | 15 / 16 |
| Motor 2 PH / EN | 18 / 17 |
| Motor 3 PH / EN | 3 / 8 |
| Motor 4 PH / EN | 12 / 11 |
| Encoder chip select 1 / 2 / 3 / 4 | 4 / 5 / 10 / 9 |
| Encoder bus SDA / SCL | 6 / 7 |
| Qwiic + Pi I2C SDA / SCL | 1 / 2 |
| IMU I2C SDA / SCL | 13 / 14 |
| SPI to the Pi: MOSI / MISO / SCK / SS | 35 / 48 / 47 / 21 |
| UART TX / RX | 43 / 44 |
| Status LED / user LED | 41 / 42 |
| Spare GPIO on the top header | 37, 38, 39, 40 |

IMU axes as mounted: X points toward the Pi header, Y points toward the ESP32 module, Z points up out of the top of the board.

GPIO35, 36 and 37 go to the Pi header (35 is the SPI MOSI line).  Those three pins are used internally by ESP32-S3 modules with octal PSRAM (the -R8 and -R16V parts), so only fit modules with no PSRAM or quad PSRAM (N16, N16R2).  If you turn PSRAM on in firmware, pick QSPI PSRAM, not OPI.

### Power notes:
- There is no low voltage cutoff and the ESP32 can't read the battery voltage.  If you run from a LiPo, use a pack with its own protection or a LiPo alarm.
- Motors see the full input voltage.  If your motors are rated lower than your battery (Geekservo motors are 3-5 V), cap the PWM duty in firmware.
- At the 1.5 A limit each DRV8876 makes about 1.6 W of heat.  One stalled motor is fine.  Several motors stalled for a long time in a closed housing will trip the drivers' thermal shutdown (they recover on their own once cool).

### What changed in the December 2026 build:
- Motor drivers are DRV8876 instead of DRV8874 (same footprint and pinout).  The current limit resistors went from 4.87 kΩ to 2.2 kΩ to keep the limit at 1.5 A
- ESP32 module is pinned to the N16R2 so GPIO35-37 stay free for the Pi SPI link
- Magnetometer (LIS3MDLTR) is not populated
- Bottom layer has a ground pour with extra ground vias under the motor drivers to pull heat out
- 22 nF and 0.1 µF capacitors are now 50 V parts
- New part numbers for the buttons and the 2x20 sockets
- Gerbers, BOM and placement file for JLCPCB are in [`motorgo_plink/production/reorder_2026-12`](motorgo_plink/production/reorder_2026-12)

### Renders:
- Top
![Top view](renders/plink_top.png)

- Bottom (ground pour, QR code and the socket that plugs onto the Pi)
![Bottom view](renders/plink_bottom.png)

- Motor drivers, motor ports and encoder ports
![Motor driver closeup](renders/plink_drivers_closeup.png)

### Schematics: 
The schematic images are from rev 1.0.  They still show the DRV8874 and 4.87k current limit resistors, see the list above for what is fitted now.
- Top level
![image](https://github.com/user-attachments/assets/46971f5e-88b7-499d-a4db-0fa14fc34dd8)

- Motor drivers
![image](https://github.com/user-attachments/assets/8e20d847-9494-4d3b-89d4-70819a153c33)

- IMU 
![image](https://github.com/user-attachments/assets/7b167ef6-7942-4b3c-a94c-fcc13daed4d6)

- Power system 
![image](https://github.com/user-attachments/assets/a7ccc587-862d-4dd4-a461-4bea1ef4754c)

- connectors 
![image](https://github.com/user-attachments/assets/af52febb-76ac-4a91-a71f-54a55d24eec4)

### Layout:
The layout images are from rev 1.0, before the bottom ground pour was added.
- Top - signals components and power
![image](https://github.com/user-attachments/assets/87813257-bdae-4176-9abd-03a49c26bd78)

- Inner 1 - GND (I left faint top layer to show ground relative to traces)
![image](https://github.com/user-attachments/assets/dbecf977-5f57-480d-889b-e9a645e3dd59)

- Inner 2 - GND and a tiny tiny power traces where needed
![image](https://github.com/user-attachments/assets/a202432c-91c7-4abe-baae-86d4832ffd88)

- Bottom - signals and power
![image](https://github.com/user-attachments/assets/bc55da6b-1892-4916-8866-5448f8465be3)

- Dimensions
![image](https://github.com/user-attachments/assets/22c7f30d-700c-4056-9f08-6dc1528d7d30)

- Full
![image](https://github.com/user-attachments/assets/08fe2d1f-9a51-48d9-94c5-0d79055b7677)
![image](https://github.com/user-attachments/assets/0174be1c-5cfc-44c0-b2fe-31ce48aebfa0)
![image](https://github.com/user-attachments/assets/288e9c9e-d7ad-4278-9922-6ebc89d9881d)
