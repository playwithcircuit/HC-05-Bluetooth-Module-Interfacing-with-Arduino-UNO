# HC-05 Bluetooth Module Interfacing with Arduino UNO

![HC-05 Bluetooth Module Interfacing with Arduino UNO](https://playwithcircuit.com/wp-content/uploads/2024/08/Interfacing-HC05-Bluetooth-Module-with-Arduino.webp)

This project demonstrates how to interface an HC-05 Bluetooth module with an Arduino UNO for wireless serial communication. It also explores how Bluetooth communication can be used to control a 12V DC fan using an Android application.

## Project Overview

The HC-05 is a Bluetooth transceiver module that enables wireless communication between microcontrollers and Bluetooth-enabled devices such as smartphones, computers, and other microcontrollers.

It operates using Bluetooth 2.0 technology and communicates with the Arduino through a UART serial interface. The module can work in Master or Slave mode, with Slave mode being the default configuration.

Bluetooth operates in the 2.4 GHz ISM band (2.402–2.480 GHz), making it suitable for short-range wireless applications.

## HC-05 Bluetooth Module Specifications

- Bluetooth Version: 2.0 + EDR
- Communication Range: Approximately 10 meters
- Operating Voltage: 3.6V–6V
- Transmit Power: Class 2, up to 4 dBm
- Sensitivity: -80 dBm (typical)
- Communication Interface: UART
- Supported Profile: Serial Port Profile (SPP)
- Default Data Mode Baud Rate: 9600 bps
- Default AT Command Mode Baud Rate: 38400 bps
- Operating Temperature: -20°C to 75°C
- Standby Current: Less than 2.5 mA
- Sleep Current: Less than 1 mA

## Modes of Operation

The HC-05 operates in two primary modes:

**1. Data Mode**

Data mode is used for wireless communication between connected devices. The default communication settings are 9600 baud, 8 data bits, 1 stop bit, and no parity.

**2. AT Command Mode**

AT Command Mode allows users to configure the Bluetooth module. Parameters such as device name, PIN code, baud rate, and Master/Slave configuration can be modified using AT commands.

The default baud rate in AT Command Mode is 38400 bps.

The module also supports two connection configurations:

- **Slave Mode:** Waits for another Bluetooth device, such as a smartphone, to initiate a connection.
- **Master Mode:** Initiates a connection with another Bluetooth device.

## HC-05 Pinout

![HC-05 Bluetooth Module Pinout](https://playwithcircuit.com/wp-content/uploads/2024/08/Bluetooth-Module-HC-05-Pinout.webp)

The HC-05 Bluetooth module generally has six pins:

- **STATE:** Indicates the Bluetooth connection status. HIGH indicates a paired connection, while LOW indicates no connection.
- **RXD:** Receives serial data from the external device.
- **TXD:** Transmits serial data to the external device.
- **GND:** Ground connection.
- **VCC:** Power supply input, typically connected to 5V on a breakout board.
- **EN:** Enables or disables the module. Pulling it LOW disables the module.

**Important:** The RXD pin of the HC-05 is not 5V tolerant. Use a voltage divider to reduce the Arduino's 5V TX signal to approximately 3.3V before connecting it to RXD.

## Hardware Requirements

For basic Bluetooth communication, the following components are required:

- Arduino UNO R3
- HC-05 Bluetooth module (6-pin version)
- 1kΩ resistor
- 2kΩ resistor
- Breadboard
- Jumper wires
- USB Type-A to Type-B cable

**Software Requirements:**

- Arduino IDE 2.1.1 or later
- SoftwareSerial library

## Circuit Connections: HC-05 with Arduino UNO

![Wiring a HC-05 Module to an Arduino](https://playwithcircuit.com/wp-content/uploads/2024/08/Wiring-Bluetooth-Module-HC-05-ZS-040-with-Arduino-UNO.webp)

The Arduino UNO has a hardware serial interface that is also used for programming and Serial Monitor communication. Therefore, SoftwareSerial is used to communicate with the HC-05 through digital pins 2 and 3.

Make the following connections:

| HC-05 Pin | Arduino UNO Connection |
|---|---|
| VCC | 5V |
| GND | GND |
| TXD | Digital Pin 2 (RX) |
| RXD | Digital Pin 3 (TX) through voltage divider |

### Voltage Divider for RXD

The HC-05 RXD pin requires a 3.3V logic signal.

Connect a 1kΩ and 2kΩ resistor in series:

1. Connect Arduino digital pin 3 to one end of the 1kΩ resistor.
2. Connect the other end of the 1kΩ resistor to the junction point.
3. Connect the junction point to the HC-05 RXD pin.
4. Connect a 2kΩ resistor between the junction point and GND.

This reduces the Arduino's 5V TX signal to approximately 3.3V.

## Connecting HC-05 to an Android Phone

To test wireless communication, install a Bluetooth terminal application on an Android smartphone. This project uses the **Serial Bluetooth Terminal** application.

Follow these steps:

1. Power up the HC-05 module.
2. Enable Bluetooth on your Android phone.
3. Search for available Bluetooth devices.
4. Select HC-05 from the available devices.
5. Enter the pairing PIN: `1234`. If it does not work, try `0000`.
6. Open the Serial Bluetooth Terminal application.
7. Navigate to the Devices menu and refresh the available devices.
8. Select the paired HC-05 module and establish a connection.
9. Send a message from the application and check the Arduino Serial Monitor.
10. Send a message from the Arduino Serial Monitor and verify that it appears in the Android application.

The messages should be transmitted in both directions through the HC-05 module.

## Application: Controlling a 12V DC Fan Using Bluetooth

The HC-05 can also be used in a wireless motor control application. In this example, an Arduino UNO receives commands from an Android application through Bluetooth and controls a 12V DC fan using an L293D motor driver IC.

### Additional Hardware Requirements

- Arduino UNO R3
- HC-05 Bluetooth module
- L293D motor driver IC
- 1kΩ and 2kΩ resistors
- 12V DC fan
- Breadboard
- Jumper wires
- Separate 12V power supplies for the Arduino and fan driver

### Circuit Connections

![Wiring a HC-05 Module to an Arduino and 12V Motor](https://playwithcircuit.com/wp-content/uploads/2024/08/Wiring-Bluetooth-Module-HC-05-ZS-040-with-Arduino-UNO.webp)

The HC-05 connections remain the same as in the previous circuit.

Connect the L293D motor driver as follows:

| L293D Pin | Connection |
|---|---|
| Pin 1 (Enable) | Arduino PWM Pin 6 |
| Input Pin 1 | Arduino Pin 9 |
| Input Pin 2 | Arduino Pin 8 |
| Pin 3 (Output 1) | DC Fan |
| Pin 6 (Output 2) | DC Fan |
| Pin 8 (Motor Supply) | External 12V Supply |
| Pin 14 (Logic Supply) | VCC |
| Pins 4 and 5 | GND |

The L293D controls the fan's direction through its input pins. Its enable pin is connected to Arduino PWM pin 6, allowing speed control using PWM.

**Power Supply Consideration:**

Use separate 12V power supplies for the Arduino and the fan driver. The fan can draw additional current as its speed increases, which may affect the Arduino and Bluetooth module if they share an inadequate power source.

Connect the grounds of both power supplies together to establish a common reference.

## Project Applications

The HC-05 Bluetooth module can be used in several embedded electronics applications:

- Wireless home automation
- Bluetooth-controlled robots
- DC motor and fan control
- Wireless sensor data transmission
- Smartphone-controlled electronics
- Arduino-based remote control systems

## Further Exploration

The HC-05 also supports AT commands for changing its configuration, including its Bluetooth name, pairing PIN, baud rate, and operating mode.

These features can be explored to establish wireless communication between two Arduino boards using separate HC-05 modules.

---

**For the complete tutorial and detailed explanation, visit **Play with Circuit**.
