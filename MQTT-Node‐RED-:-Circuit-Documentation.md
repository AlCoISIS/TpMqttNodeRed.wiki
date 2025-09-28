## Summary

This circuit involves a combination of a pushbutton, a resistor, an LED, a temperature-humidity sensor module, and multiple FireBeetle ESP32 microcontrollers. The circuit is designed to interact with the environment by reading temperature and humidity data, and it includes a simple LED indicator that can be controlled via a pushbutton. The ESP32 microcontrollers serve as the central processing units, interfacing with the sensor and controlling the LED.

<img width="975" height="786" alt="image" src="https://github.com/user-attachments/assets/e2762ac4-fcfb-444b-9f18-27e64cef23b2" />
<img width="3000" height="2419" alt="circuit_imageHighRes" src="https://github.com/user-attachments/assets/cafaff99-c983-40bd-82fb-9e4815580b84" />

## Component List

- **Pushbutton**
  - **Description**: A simple pushbutton switch used to control the LED.
  - **Pins**:
    - Pin 1 (in)
    - Pin 2 (in)
    - Pin 3 (out)
    - Pin 4 (out)
- **Resistor**
  - **Description**: A 220 Ohm resistor used to limit current to the LED.
  - **Properties**:
    - Resistance: 220 Ohms
  - **Pins**:
    - pin1
    - pin2
- **LED: Two Pin (red) - Long Pins**
  - **Description**: A red LED used as an indicator.
  - **Pins**:
    - cathode
    - anode
- **FireBeetle ESP32**
  - **Description**: A microcontroller used for processing and control.
  - **Pins**: (Selected)
    - D2/IO25
    - GND
    - 3V3
    - VCC
- **DHT11 Temperature-Humidity Sensor Module**
  - **Description**: A sensor module used to measure temperature and humidity.
  - **Pins**:
    - VCC
    - GND
    - DOUT

## Wiring Details

### Pushbutton

- **Pin 2 (in)** is connected to **D2/IO25** of a FireBeetle ESP32.
- **Pin 3 (out)** is connected to **GND** of a FireBeetle ESP32.

### Resistor

- **pin1** is connected to **GND** of a FireBeetle ESP32.
- **pin2** is connected to the **anode** of the LED.

### LED: Two Pin (red) - Long Pins

- **cathode** is connected to **D2/IO25** of a FireBeetle ESP32.
- **anode** is connected to **pin2** of the Resistor.

### FireBeetle ESP32

- **D2/IO25** is connected to:
  - **Pin 2 (in)** of the Pushbutton
  - **cathode** of the LED
  - **VCC** of the KY-015 DHT11 Sensor
- **GND** is connected to:
  - **Pin 3 (out)** of the Pushbutton
  - **pin1** of the Resistor
  - **GND** of the KY-015 DHT11 Sensor
- **3V3** is connected to **DOUT** of the KY-015 DHT11 Sensor.

### DHT11 Temperature-Humidity Sensor Module

- **VCC** is connected to **3V3** of a FireBeetle ESP32.
- **GND** is connected to **GND** of a FireBeetle ESP32.
- **DOUT** is connected to **D2/IO25** of a FireBeetle ESP32.

<img width="859" height="416" alt="image" src="https://github.com/user-attachments/assets/d5c67ba9-1cc5-4cbf-83af-7cc49d8bcdf1" />

