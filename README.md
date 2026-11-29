# WALL-E: Wireless Omnidirectional Rover

Final project for an embedded systems course: a four-wheel omnidirectional rover driven from a handheld remote. Each side has an NXP MCXN947 (ARM Cortex-M33) for the application and an ESP32-C3 that carries the data over ESP-NOW.

## System Overview

```mermaid
graph TD
    subgraph RC["Remote Control"]
        JS["Joysticks<br/>ADC input"]
        RCMCU["MCXN947<br/>command generation<br/>SPI master"]
        TXWIFI["ESP32-C3<br/>SPI slave"]
        JS --> RCMCU
        RCMCU <-->|SPI, 40 bytes| TXWIFI
    end

    subgraph ROBOT["Robot"]
        RXWIFI["ESP32-C3<br/>SPI slave"]
        ROBMCU["MCXN947<br/>motor control<br/>SPI master"]
        MOTORS["4 omni wheels"]
        SENSORS["Encoders, ADC"]
        RXWIFI <-->|SPI, 40 bytes| ROBMCU
        ROBMCU --> MOTORS
        SENSORS --> ROBMCU
    end

    TXWIFI <-->|"ESP-NOW 2.4 GHz"| RXWIFI
```

| Component | MCU | Role |
|-----------|-----|------|
| **Remote control** | MCXN947 | Reads the joysticks, builds the velocity command |
| **Remote bridge** | ESP32-C3 | Forwards commands over ESP-NOW, returns telemetry |
| **Robot bridge** | ESP32-C3 | Forwards telemetry over ESP-NOW, returns commands |
| **Robot controller** | MCXN947 | Drives the four wheels, reads the sensors |

## What Is in This Repository

| Where | Content |
|-------|---------|
| `OMNIROVER/MCXN947_Project/` | Robot controller for the MCXN947 (MCUXpresso project): motor control, kinematics, telemetry |
| `REMOTE_CONTROL/ADC_FOR_Joysticks_lpadc_interrupt_cm33_core0/` | Joystick reading for the remote on the MCXN947 (MCUXpresso project) |
| `ESP32_WIFI/RX`, `ESP32_WIFI/TX` | The two ESP32-C3 bridge programs (ESP-IDF 5.3.1) |
| branch `IMU_Module` | Stand-alone MPU-9250 test over I2C with offset calibration |

## The Robot Controller

`OMNIROVER/MCXN947_Project/` is the firmware of the rover. Our code is in `source/` and `drivers/omnidriver.c`; the remaining folders are the NXP SDK.

```mermaid
graph LR
    CMD["Command from the remote<br/>vx, vy, phi"] --> KIN["Inverse kinematics<br/>4 wheel speed targets"]
    KIN --> PID["Speed PID × 4"]
    ENC["Encoders<br/>CTimer input capture"] -->|measured speed| PID
    PID --> PWM["FlexPWM + direction pins<br/>4 motor drivers"]
    ENC --> TEL["Telemetry packet"]
    ADC["Motor ADC channels"] --> TEL
    TEL -->|SPI| ESP["ESP32-C3 bridge"]
    ESP -->|SPI| CMD
```

- **Command to wheel speeds** (`ROBOT_compute_kinematics`): the body velocity `vx`, `vy` and rotation rate `phi` are converted into four wheel speed targets with the robot's geometry (`ROBOT_LX`, `ROBOT_LY`, `WHEEL_RADIUS`), each clamped to ±10 rad/s.
- **Wheel speed measurement:** one CTimer capture channel per encoder measures the time between edges and converts it to rad/s. A wheel with no edge for 0.2 s is reported as stopped.
- **Speed control** (`pid_compute`): one PID per motor with a clamped integrator, run from a periodic timer interrupt. The output sets the PWM duty cycle and the direction pins.
- **Link to the bridge** (`ESP_SPI.c`, `RobotTelemetry.c`): an interrupt-driven SPI master at 8 MHz. Each 40-byte transfer sends the telemetry packet (four wheel speeds, four ADC readings, counter) and receives the latest command, which is accepted only if its header byte is `0xC5`.
- **Drivers** (`source/`): thin wrappers for GPIO, PWM, ADC and the low-power timers of the MCXN947.
- **IMU** (`mpu9250_driver.c`): the MPU-9250 is calibrated at start-up and its raw readings are printed on the debug console; they are not used by the control loop.

To build it, import the folder in **MCUXpresso IDE** (*File → Import → Existing Projects into Workspace*) with the MCXN947 SDK installed.

## The Remote

`REMOTE_CONTROL/ADC_FOR_Joysticks_lpadc_interrupt_cm33_core0/` reads the two joystick axes with the LPADC, applies a centre offset and a dead zone, shows the direction on the board's RGB LED and prints the scaled X and Y values. It is the joystick module of the remote; sending the command to the bridge over SPI is not part of this project.

## The Wireless Bridge

Both ESP32-C3 boards run the same idea: an **SPI slave** that is transparent to the MCXN947 on its side.

1. The MCXN947 (SPI master) clocks a 40-byte transaction.
2. The bytes it sent (MOSI) are forwarded to the other board with `esp_now_send()`.
3. The bytes it receives (MISO) are the last packet that arrived from the other board over ESP-NOW.

So every SPI transaction sends the local packet and returns the most recent remote one, and neither MCXN947 needs to know anything about the radio. The ESP-NOW receive callback and the SPI task share the latest packet under a critical section.

The two programs differ only in detail: `TX` hands the packet to a separate send task through a queue, `RX` sends it directly from the SPI task and logs every 100 transactions.

### Packets

Both fit in the fixed 40-byte SPI payload (`SPI_PAYLOAD_SIZE`).

```c
/* Remote -> Robot, 24 bytes */
typedef struct __attribute__((packed)) {
    uint32_t header;
    float vx;               /* velocity command, x */
    float vy;               /* velocity command, y */
    float phi;              /* rotation command */
    uint32_t buttons;
    uint32_t timestamp;
} RemoteCommand_t;

/* Robot -> Remote, 36 bytes */
typedef struct __attribute__((packed)) {
    uint32_t packet_header;
    float speed_m1, speed_m2, speed_m3, speed_m4;     /* wheel speeds */
    uint16_t adc_m1, adc_m2, adc_m3, adc_m4;          /* ADC readings per motor */
    uint32_t reserved_flags;
    uint32_t timestamp;
} RobotTelemetry_t;
```

### Wiring and Settings (ESP32-C3 Super Mini)

| Signal | GPIO |
|--------|------|
| MOSI | 8 |
| MISO | 9 |
| CLK | 4 |
| CS | 3 |

- SPI mode 0, ESP32-C3 as slave on `SPI2_HOST`
- ESP-NOW on Wi-Fi channel 1, station mode, no encryption

## Communication Flow

```mermaid
sequenceDiagram
    participant User
    participant RCMCU as MCXN947<br/>Remote
    participant TXESP as ESP32-C3<br/>Remote bridge
    participant RXESP as ESP32-C3<br/>Robot bridge
    participant ROBMCU as MCXN947<br/>Robot
    participant Motor as Motors &<br/>Sensors

    User->>RCMCU: Move joystick
    RCMCU->>TXESP: SPI: command
    TXESP->>RXESP: ESP-NOW: command
    RXESP->>ROBMCU: SPI: command (next transaction)
    ROBMCU->>Motor: Update motors
    Motor->>ROBMCU: Sensor feedback
    ROBMCU->>RXESP: SPI: telemetry
    RXESP->>TXESP: ESP-NOW: telemetry
    TXESP->>RCMCU: SPI: telemetry (next transaction)
```

## Building the Bridges

Requires **ESP-IDF 5.3** (the projects were built with 5.3.1, target `esp32c3`).

```bash
cd ESP32_WIFI/RX        # or ESP32_WIFI/TX
idf.py build
idf.py -p <PORT> flash monitor
```

### Pairing

Each bridge sends to one fixed peer. Set `peer_mac` in each `main/main.c` to the MAC address of the **other** board:

```c
static uint8_t peer_mac[ESP_NOW_ETH_ALEN] = {0x8c, 0xd0, 0xb2, 0xa7, 0xed, 0xe4};
```

The MAC address of a board is printed on the serial monitor at start-up:

```
I (234) wifi: Mode(sta) MAC address: 8c:d0:b2:a7:ed:e4
```

### If the Link Does Not Work

- **ESP-NOW:** check that each `peer_mac` is the other board's address and that both use the same channel (`ESP_CHANNEL`).
- **SPI:** check the four signals and that the MCXN947 uses mode 0 and transfers exactly 40 bytes.

## References

- **ESP-IDF:** https://docs.espressif.com/projects/esp-idf/
- **ESP-NOW:** https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/network/esp_now.html
- **NXP MCUXpresso:** https://www.nxp.com/mcuxpresso

## License

Our code is released under the MIT License, see `LICENSE`. The files of the NXP MCUXpresso SDK and of ARM CMSIS inside the two MCUXpresso projects keep their own notices (BSD-3-Clause and Apache-2.0).

## Authors

- Diego Sigala
- David Barragan
