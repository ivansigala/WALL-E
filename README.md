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
| `main` → `ESP32_WIFI/RX`, `ESP32_WIFI/TX` | The two ESP32-C3 bridge programs (ESP-IDF 5.3.1) |
| `main` → `ESP32_WIFI/TX/*.md` | Notes on the SPI link between the MCXN947 and the ESP32-C3 |
| `main` → `ARCHITECTURE.md` | Design document for the whole system |
| branch `JOYSTICKS` | Joystick reading on the MCXN947: two LPADC channels with a centre offset and a dead zone |
| branch `IMU_Module` | MPU-9250 over I2C on the MCXN947, with offset calibration |
| branch `IVAN_PROGRESS` | FlexPWM project for the motor outputs (NXP SDK example as the starting point) |

The MCUXpresso projects for the robot controller and for the complete remote are not part of this repository. The `REMOTE_CONTROL/` entry on `main` is a link to a project that was not uploaded.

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

## Authors

- Diego Sigala
- David Barragan
