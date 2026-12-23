
RX_NODE – Receiver Node

Overview

RX_NODE is the receiver section of the ARM-Based Real-Time Digital Automotive Instrument Cluster project. It uses the LPC2129 ARM7 microcontroller to receive vehicle sensor data and switch information from TX_NODE through CAN communication and display the received values on a serial monitor using UART.

Features

- Receives vehicle speed, temperature, and fuel-level data.
- Receives headlight, indicator, and central locking status.
- Processes CAN messages using message identifiers.
- Displays received vehicle information on the serial monitor.
- Updates the received information in real time.

Drivers Used

- CAN Driver
- UART0 Driver
- Delay Driver

Hardware Used

- LPC2129 ARM7 Microcontroller
- CAN Transceiver
- Serial Monitor
- LED

Communication

The receiver node collects CAN messages transmitted by TX_NODE, processes the received data, and displays vehicle parameters through UART communication.

Technologies

- Embedded C
- ARM7 (LPC2129)
- CAN Protocol
- UART
- GPIO
- Timers
