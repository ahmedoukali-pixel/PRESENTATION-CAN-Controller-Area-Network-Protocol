# CAN Bus — Interactive Technical Encyclopedia

\<p align="center">
&#x20; \<strong>Understanding Controller Area Network Through Interactive Learning and Hardware\</strong>
&#x20; \<br>
&#x20; Arabic 🇩🇿 | English 🌍
\</p>

\<p align="center">
&#x20; \<a href="[https://ahmedoukali-pixel.github.io/PRESENTATION-CAN-Controller-Area-Network-Protocol/](https://ahmedoukali-pixel.github.io/PRESENTATION-CAN-Controller-Area-Network-Protocol/)">
&#x20;   🚀 LIVE INTERACTIVE PRESENTATION
&#x20; \</a>
\</p>

---

## 1. Project Overview

This project is an interactive technical learning resource dedicated to the **Controller Area Network (CAN Bus)** protocol.

It combines a 60-slide bilingual technical presentation with hardware-oriented documentation using Arduino UNO and an MCP2515-based CAN interface module.

The objective is to connect theoretical communication concepts with practical embedded systems implementation.

## 2. Hardware Components

### 2.1 Arduino UNO R3



The Arduino UNO R3 is a microcontroller development board based on the ATmega328P.

**Main specifications:**

| Parameter         | Specification  |
| ----------------- | -------------- |
| Microcontroller   | ATmega328P     |
| Clock frequency   | 16 MHz         |
| Operating voltage | 5V             |
| Digital I/O       | 14 pins        |
| PWM outputs       | 6              |
| Analog inputs     | 6              |
| Flash memory      | 32 KB          |
| Communication     | UART, SPI, I2C |

### 2.2 MCP2515 CAN Interface Module



The photographed board appears to be an MCP2515-based CAN interface module.

The MCP2515 is a standalone CAN controller communicating with the Arduino through SPI.

The CAN transceiver converts the controller's logic-level signals into the differential CAN bus signals.

**Visible module interfaces:**

| Pin  | Function         |
| ---- | ---------------- |
| VCC  | Module power     |
| GND  | Ground           |
| CS   | SPI Chip Select  |
| SO   | SPI MISO         |
| SI   | SPI MOSI         |
| SCK  | SPI Clock        |
| INT  | Interrupt output |
| CANH | CAN High         |
| CANL | CAN Low          |

The exact transceiver model should be confirmed from its IC marking.

## 3. Arduino UNO – MCP2515 Wiring

Typical SPI connections for Arduino UNO:

| MCP2515 Module | Arduino UNO  |
| -------------- | ------------ |
| VCC            | 5V\*         |
| GND            | GND          |
| CS             | D10          |
| SO             | D12 (MISO)   |
| SI             | D11 (MOSI)   |
| SCK            | D13 (SCK)    |
| INT            | D2           |
| CANH           | CAN Bus High |
| CANL           | CAN Bus Low  |

\*Verify the module's power requirements before connecting it.

**Important:** CANH and CANL connect to the CAN network, not directly to Arduino GPIO pins.

## 4. How CAN Communication Works

The communication architecture can be represented as:

```text
Arduino UNO
    |
    | SPI
    |
    v
MCP2515 CAN Controller
    |
    v
CAN Transceiver
    |
    | Differential Signaling
    |
    +-------- CANH
    |
    +-------- CANL
             |
             v
        CAN Network
             |
       Other CAN Nodes
```

### Main communication stages

1. The Arduino generates a CAN message.
2. The message is transferred to the MCP2515 through SPI.
3. The MCP2515 handles CAN protocol functions.
4. The transceiver converts the signals to the physical CAN bus.
5. Other nodes receive and process the transmitted message.

## 5. Understanding CAN Frames

A CAN frame contains several important fields:

- Start of Frame (SOF)
- Arbitration Field
- Control Field
- Data Field
- CRC Field
- Acknowledgment Field (ACK)
- End of Frame (EOF)

CAN supports priority-based arbitration, message identification, error detection, and multi-node communication.

## 6. Important Engineering Concepts

- CAN 2.0A Standard Frames
- CAN 2.0B Extended Frames
- Message Identifiers
- Bit Timing and Synchronization
- Arbitration
- Differential Signaling
- Bus Termination
- Error Detection
- SPI Communication
- Interrupt Handling

## 7. Applications

- Automotive Electronics
- Industrial Automation
- Robotics
- Embedded Control Systems
- Distributed Sensor Networks
- Agricultural Automation

## 8. Interactive Presentation

Explore the complete bilingual technical presentation:

[**Launch CAN Bus Interactive Encyclopedia**](https://ahmedoukali-pixel.github.io/PRESENTATION-CAN-Controller-Area-Network-Protocol/)

Features:

- 60 technical slides
- Arabic and English
- Interactive navigation
- Fullscreen presentation
- Keyboard and touch navigation

## 9. Technologies

| Technology    | Application               |
| ------------- | ------------------------- |
| HTML5         | Presentation structure    |
| CSS3          | Interface design          |
| JavaScript    | Interactive functionality |
| Arduino C/C++ | Embedded programming      |
| SPI           | Controller communication  |
| MCP2515       | CAN protocol controller   |
| CAN           | Distributed communication |

## 10. Author

**Ahmed Oukali**

Embedded Systems & Electronics Engineering

- GitHub: [https://github.com/ahmedoukali-pixel](https://github.com/ahmedoukali-pixel)
- LinkedIn: [https://www.linkedin.com/in/oukali-ahmed/](https://www.linkedin.com/in/oukali-ahmed/)
- Portfolio: [https://ahmedoukali-pixel.github.io/Portfolio1/](https://ahmedoukali-pixel.github.io/Portfolio1/)

---

\<p align="center">   \<strong>Learn • Understand • Build • Innovate\</strong>   \<br>   Embedded Systems & Electronics \</p>
