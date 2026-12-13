# Baby Sensor Monitor

[العربية](ar.md) · [English](en.md) · [Türkçe](tr.md) · [Baby Sensor Monitor](https://yahyaalali.com/en/academic-projects/baby-monitor/)

## Pulse, oxygen saturation and the child’s surroundings, brought together

Baby Sensor Monitor brings pulse-rate and blood-oxygen estimates together with movement, sound, ambient temperature and humidity. Instead of treating every sensor in isolation, the project organizes their readings into one clear path, keeping values, freshness and channel status together.

![Generated illustration of the project’s sensors.](assets/cover.webp)

Generated illustration of the project’s sensors.

**Controller:** ESP8266 · NodeMCU

**Languages:** Arabic · English · Turkish

**Stage:** Development and verification

## 01 · Idea and visual identity

The idea starts with a simple need: understand the child’s indicators and surroundings in one context. Sensors collect the signals; the controller organizes and presents them for observation. The identity expresses this connection through two interlaced paths around a central point representing the child, with a pulse wave at their centre.

### Signals meeting around the child

![Signals meeting around the child](assets/identity-en.svg)

Two interlaced paths connect the child’s indicators with the surrounding environment. A central point evokes the child, while a wave refers to pulse. Gold and teal meet on a navy ground, keeping the identity calm and clear both small and enlarged.

**01 · Interlaced paths** — They connect optical estimates and environmental readings within one system.

**02 · Central point** — It places the child at the centre of the idea, without a medical image or a protection claim.

**03 · Pulse wave** — It represents following changes in a signal; it does not claim an implemented ECG function.

## 02 · What do the sensors observe?

### Pulse and oxygen saturation · MAX30102

The optical sensor captures changes in reflected light at the contact point. Processing the signal produces pulse-rate and oxygen-saturation estimates, connecting the project to observation of the child’s indicators.

### Ambient temperature and humidity · DHT11

The sensor reads air temperature and humidity around the child, making the surrounding conditions a clear part of observation.

### Movement around the child · HC-SR501

The sensor detects changes in movement within its coverage area, adding an activity signal alongside the other readings.

### Surrounding sound · MAX9814

The microphone captures changes in the surrounding sound signal, adding an acoustic view alongside movement and environmental readings.

## 03 · From readings to a clearer view

Each reading passes through three connected stages: the sensor captures it, the controller organizes it, and a local record presents its value and freshness. This structure makes several channels easier to follow and identifies the channel that needs attention.

**01 · Sensors capture** — Optical, environmental, movement and sound sensors provide different inputs.

**02 · Controller coordinates** — The controller orders samples and rejects unacceptable or outdated data.

**03 · Readings become clearer** — A local record brings together the value, channel status and reading time.

### How is the project used?

1. Configure the sensors and connect the controller to a computer to run the firmware and follow its output.

2. Collect environmental readings and receive the optical signal through the contact sensor according to the system setup.

3. Review values, channel status and data freshness, then complete calibration and validation before field use.

### Explore the monitoring dashboard

An interactive dashboard with illustrative data: change the reading state and adjust movement and sound to see the displayed signals respond.

A simulation explaining the idea, not a device connection or readings from a child.

[↗ Explore the monitoring dashboard](https://yahyaalali.com/en/academic-projects/baby-monitor/#baby-monitor-section-3)

## 04 · Sensors and device architecture

Generated illustrations explaining the sensors and how they work.

### Where does an optical reading begin?

![Generated illustration of an optical sensor and two explanatory light paths, without a person or clinical readings](assets/optical.webp)

The sensor emits red and infrared light and receives the returning signal. The algorithm processes its changes into pulse and oxygen-saturation estimates; contact position, movement and signal quality affect the measurement.

### Three views of the surroundings

![Generated illustration of a blue temperature and humidity sensor, a movement-sensor dome and a microphone](assets/environment.webp)

Air temperature, humidity, movement and sound add context to the optical readings. Each sensor offers a different view; together they make changes around the child easier to follow.

### Signal assignments at the controller

This map follows the assignments in the current source. Port names are logical connections, not physical pin positions on a particular board.

![Signal assignments at the controller](assets/signals-en.svg)

- **DHT11 · D3** — Ambient temperature and humidity input.

- **MAX30102 · D2 · SDA / D1 · SCL** — Shared-bus connections to the optical sensor.

- **HC-SR501 · D4** — Digital movement input.

- **MAX9814 · A0** — Analogue microphone sample input.

A signal map, not electrical approval. Supply, voltage levels, A0 and boot pins require review before physical wiring.

## 05 · Technology and development

Three clear responsibilities: device programming, sensor integration, and behavioral testing and documentation. Separating them makes each part easier to develop and review.

### Firmware

**C++ · Arduino · ESP8266**
Independent reading and scheduling logic, bounded configuration and builds for three languages.

### Sensor integration

**I²C · DHT · SparkFun MAX3010x**
Sensor reading, optical sample transport and an algorithm estimating pulse and saturation.

### Verification and documentation

**Logic and integration tests · Trilingual documentation**
Fault, sample-loss, stale-data and recovery coverage, separating test success from hardware accuracy.

### Towards a complete device

The development vision separates an environmental unit from a skin-contact optical head, with an appropriate skin-temperature channel and considered thermal isolation. Each path can then be developed and configured separately, towards a more integrated experience after validation and calibration.

The original documentation includes an Arduino IoT Cloud presentation. The development vision explores connecting the readings to a communication and application experience that makes observation easier.

### Software verification and what it establishes

- The preserved software review passed 99 distinct scenarios and 197 executions including language repetition.

- Three real firmware builds passed for the ESP8266 target, establishing buildability under the recorded configuration.

- Wiring, calibration, timing, power, sensor accuracy and real measurement trials remain separate stages. These results establish neither a child trial nor medical approval.

The current firmware presents readings locally through a computer. Hardware verification, calibration and measurement accuracy remain to be established; this is not an authorized medical monitor. DHT11 measures surrounding air; body temperature requires a separate sensing channel.

The final source is held in a private repository. The owner grants access to approved collaborators; this public documentation requires no account.

[العربية](ar.md) · [English](en.md) · [Türkçe](tr.md) · [Baby Sensor Monitor](https://yahyaalali.com/en/academic-projects/baby-monitor/)

## Technical references

- [MAX30102 · Analog Devices](https://www.analog.com/en/products/MAX30102.html)
- [DHT11 · Aosong](https://cdn-shop.adafruit.com/datasheets/DHT11-chinese.pdf)
- [ESP8266 Arduino Core](https://arduino-esp8266.readthedocs.io/en/latest/)
- [SparkFun MAX3010x](https://github.com/sparkfun/SparkFun_MAX3010x_Sensor_Library)
