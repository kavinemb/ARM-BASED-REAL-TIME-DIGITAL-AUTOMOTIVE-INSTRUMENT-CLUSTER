ARM-Based Real-Time Digital Automotive Instrument Cluster

Project Description

This project implements a real-time digital automotive instrument cluster using the ARM LPC2129 microcontroller. It monitors vehicle parameters using sensors and switches and communicates data between two nodes using the CAN protocol.

Features

- Real-time monitoring of vehicle parameters.
- CAN communication between two LPC2129 nodes.
- Sensor data acquisition using the built-in 10-bit ADC.
- Switch input monitoring.
- UART communication for debugging and data display.

Technologies Used

- Microcontroller: ARM LPC2129
- Programming Language: Embedded C
- Communication Protocol: CAN
- Peripherals: ADC, UART, GPIO
- Development Tools: Keil µVision, Proteus

Project Structure

- TX_NODE: Handles sensor readings, switch inputs, and CAN data transmission.
- RX_NODE: Receives CAN data and processes the received information.

Working Principle

The transmitter node collects data from sensors and switches, processes the values, and sends them through the CAN bus. The receiver node receives the transmitted data and processes it for displaying the vehicle parameters.

Objective

To develop a reliable real-time automotive monitoring system using embedded systems and CAN communication.
