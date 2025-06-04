## 📡 Open-Source Project: Telemetry and Motherboard for Vending Machines
Welcome to the official Wiki of the open-source project for developing a telemetry system and embedded motherboard for vending machines, focused on interoperability, low cost, and support for the industry's standard protocols.

## 🧩 Overview
This project proposes an integrated micro motherboard with connectivity and embedded intelligence, enabling automation, telemetry, and control of vending machines. The architecture is based on an ESP32 microcontroller and communication with peripherals using standard industry protocols:

✅ MDB (Multi Drop Bus)

✅ EVA/DTS (EVA/DEX)

✅ DDCMP (Digital Data Communications Message Protocol)

## 🔌 Supported Protocols
📗 MDB — Multi Drop Bus
Standard from NAMA (National Automatic Merchandising Association).

Used for communication between peripherals: payment controllers, coin acceptors, bill validators, and product interfaces.

Topology: master-slave bus (controller = master).

Signals:

* 9-bit, half-duplex communication.

* Logic level: 5V nominal.

In this project:

* Implemented via UART with 9th bit simulated through software (parity or custom flags).

* Level shifter with noise protection.

## 📘 EVA/DEX — Data Exchange Standard
European standard for exporting vending data for sales and maintenance.

Based on ASCII-delimited format, exported via serial, Bluetooth, or GPRS.

Typical data:

* Machine ID

* Sales per product

* Errors and failures

In this project:

* Automatic periodic export via BLE or MQTT.

* Embedded EVA/DEX parser ready for integration with ERPs or web platforms.

## 📙 DDCMP — Digital Data Communications Message Protocol
Developed by Digital Equipment Corporation.

A reliable data link protocol over serial communication.

Features:

* Framing with header, checksum, retransmission.

* Resilient to noise and data loss.

In this project:

* Reliable telemetry channel between the mainboard and a remote communication module (Wi-Fi, GPRS, LoRa).

* Ideal for field communication with poor signal quality.

## 🛠️ Motherboard Architecture
MCU: ESP32 (Dual-core, BLE/Wi-Fi)

Connectors:

* MDB IN/OUT

* Sensor interface (I2C/SPI)

* Power connector (12V–24V)

* UART debug port

Expansion Options:

* LoRa module

* External GPS

* Power relay control

Firmware: built with [ESP-IDF](https://github.com/espressif/esp-idf)