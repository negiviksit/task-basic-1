# Smart Lights: Internet-Controlled Lighting with ESP32 and MQTT

A smart lighting system where LEDs are switched ON and OFF remotely over the Internet using the MQTT protocol. Built and tested in the Wokwi simulator with an ESP32.

## Components

| Component | Quantity |
|---|---|
| ESP32 DevKit (built-in Wi-Fi) | 1 |
| LED (red, blue) | 2 |
| 220 Ω resistor | 2 |
| HiveMQ public MQTT broker (software) | - |

## Circuit Connections

| ESP32 pin | Connected to |
|---|---|
| GPIO 26 | 220 Ω resistor → LED 1 anode |
| GPIO 27 | 220 Ω resistor → LED 2 anode |
| GND | LED 1 and LED 2 cathodes |

![Circuit diagram](diagram.png)

## How It Works

1. The ESP32 connects to Wi-Fi, then to the public broker `broker.hivemq.com`.
2. It subscribes to the topic `viksitnegi/smartlights/light1/cmd`.
3. When a message `ON` or `OFF` is published to that topic from any MQTT client, the ESP32 switches both LEDs accordingly.
4. The ESP32 then reports the new state on `viksitnegi/smartlights/light1/status`.

## How to Run

1. Open [wokwi.com](https://wokwi.com), create an ESP32 project, and build the circuit above.
2. Add `PubSubClient` to `libraries.txt` and paste `smart_lights.ino` into the sketch.
3. Click Play and wait for "connected" in the serial monitor.
4. Open the HiveMQ web client and click Connect.
5. Publish `ON` or `OFF` to `viksitnegi/smartlights/light1/cmd`.

## Testing and Results

| Test | Action | Expected | Result |
|---|---|---|---|
| Wi-Fi connection | Run simulation | "WiFi connected" in serial monitor | Pass |
| MQTT connection | Run simulation | "connected" in serial monitor | Pass |
| Turn lights ON | Publish `ON` to cmd topic | Both LEDs light up | Pass |
| Turn lights OFF | Publish `OFF` to cmd topic | Both LEDs turn off | Pass |
| Repeated switching | Publish ON/OFF several times | LEDs follow each command | Pass |

![Serial monitor](screenshots/serial.png)
![Lights ON](screenshots/led_on.png)
![Lights OFF](screenshots/led_off.png)
![HiveMQ client](screenshots/hivemq.png)

**Demo video:** [paste your video link here, or write "demo.mp4 in this repository"]

## Notes

- An ESP32 in the Wokwi simulator was used as the Wi-Fi-enabled controller in place of a Raspberry Pi and separate Wi-Fi module.
- A public broker is used for testing, so topic names include a unique prefix.

## Real-World Use

Remote control of home lighting, and energy savings by switching lights off from anywhere.