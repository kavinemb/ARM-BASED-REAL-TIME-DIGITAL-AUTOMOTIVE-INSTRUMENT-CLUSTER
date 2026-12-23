TX_NODE – Transmitter Node

Overview

TX_NODE is the transmitter section of the ARM-Based Real-Time Digital Automotive Instrument Cluster project. It uses the LPC2129 ARM7 microcontroller to collect vehicle sensor data and switch inputs, process them, and transmit the information to the receiver node through the CAN protocol.

Features

- Reads vehicle speed using a potentiometer.
- Measures temperature using an LM35 sensor.
- Monitors fuel level using an ultrasonic sensor.
- Reads headlight, indicator, and central locking switch inputs.
- Transmits sensor and switch data through CAN communication.

Drivers Used

- CAN Driver
- ADC Driver
- UART0 Driver
- Delay Driver
- External Interrupt Driver

Hardware Used

- LPC2129 ARM7 Microcontroller
- Potentiometer
- LM35 Temperature Sensor
- Ultrasonic Sensor
- Switches
- CAN Transceiver

Communication

The transmitter node collects and processes input data and sends it to RX_NODE using CAN communication.

Files

Contains the main application code, peripheral drivers, sensor interface code, and header files.

Technologies

- Embedded C
- ARM7 (LPC2129)
- CAN Protocol
- ADC
- UART
- GPIO
- External Interrupts
