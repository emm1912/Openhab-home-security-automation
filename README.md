# OpenHAB Home Security & Automation

A low-cost home-automation prototype built around a **Raspberry Pi 2** running **openHAB 3**. The project reuses available wiring and sensors, connects PIR and water-detection inputs through a modified Sonoff device, and publishes environmental readings from a BME280 sensor over MQTT.

## Project goals

- Reuse available sensors, cables, relays and hardware to build a practical home-automation setup.
- Monitor PIR motion and water detection inputs.
- Display temperature, humidity and pressure readings in openHAB.
- Make sensor data available to the openHAB interface through MQTT.

## System overview

### Central controller

- **Platform:** Raspberry Pi 2
- **Home automation:** openHAB 3
- **Messaging:** MQTT broker running on the Raspberry Pi

### Sensors and edge hardware

- **Motion detection:** PIR sensor(s)
- **Water detection:** Water sensor mounted to a PVC pipe
- **I/O interface:** Modified Sonoff module using an ESP8266
- **Firmware:** Tasmota, flashed onto the Sonoff module
- **Environmental monitoring:** BME280 temperature, humidity and pressure sensor
- **Sensor enclosure:** 3D-printed base/enclosure for the BME280

The modified Sonoff module was expanded with additional relay outputs and inputs. It communicates with the Raspberry Pi through MQTT messages. The BME280 readings are collected by a Python script, launched at startup through a shell script, and published over MQTT for use in openHAB.

## Repository contents

| Path | Contents |
|---|---|
| `assets/` | Screenshots and photographs of the openHAB interface, sensors, modified Sonoff and BME280 enclosure |
| `docs/project-overview.pdf` | Original project notes and system walkthrough |

## Architecture

```text
BME280 sensor
     |
Python acquisition script
     |
    MQTT
     |
Raspberry Pi 2 / MQTT broker
     |
  openHAB 3
     |
Browser / mobile interface


PIR sensor + water sensor
     |
Modified Sonoff (ESP8266 + Tasmota)
     |
    MQTT
     |
Raspberry Pi 2 / openHAB 3
```

The diagram represents the arrangement described in the original project notes. Exact topic names, message payloads, GPIO assignments and configuration files were not included in the supplied archive.

## Demonstration videos

Watch the project recordings:

- [Modified Sonoff operation](https://youtube.com/shorts/TQKMDjwZrd8)
- [Raspberry Pi with GPIO-connected relays](https://youtu.be/RuabSMTjjZk)
- [Temperature, pressure and humidity updates every 10 seconds](https://youtu.be/u_WqtIyJDrE)

The recordings are hosted on YouTube and are not stored in this repository, keeping the source repository lightweight. See [`media/README.md`](media/README.md) for the recording inventory.

## Sensor enclosure design

The original project notes include design-stage images of the custom BME280 sensor enclosure. Selected design renders are included here alongside the photographs of the installed sensor.

![BME280 enclosure design 1](assets/design-process/bme280-enclosure-design-01.jpg)

![BME280 enclosure design 2](assets/design-process/bme280-enclosure-design-02.jpg)

## Project gallery

![openHAB browser interface](assets/openhab-browser-interface.jpg)

![PIR and water sensors](assets/pir-and-water-sensors.jpg)

![Modified Sonoff ESP8266 module](assets/modified-sonoff-esp8266.jpg)

![BME280 enclosure](assets/bme280-enclosure-01.jpg)

## Documentation and current repository scope

The repository includes project photographs, selected BME280 enclosure design renders, an edited technical overview and the original author notes. It **does not contain the Python acquisition script, shell startup script, openHAB configuration, MQTT broker configuration or Tasmota configuration export**. Those implementation files can be added later if they are still available.

See [`docs/project-overview.pdf`](docs/project-overview.pdf) for the edited technical overview and [`docs/original-project-notes.pdf`](docs/original-project-notes.pdf) for the original notes.

## Safety note

The original project involved modifying a mains-powered Sonoff device. Do not reproduce mains wiring or enclosure modifications based only on photographs. Use appropriately rated, isolated equipment and follow relevant electrical safety requirements.

## License

No license is currently specified. Unless a license is added, all rights remain with their respective authors and reuse is not automatically permitted.
