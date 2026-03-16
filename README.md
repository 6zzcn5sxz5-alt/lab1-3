# IoT Communication Pipeline (Lab 1–3)

## Overview

This project implements a simple IoT communication pipeline using Python.  
The system simulates a temperature sensor sending data to an edge device, which then forwards the data to a cloud server using MQTT.

The project is divided into three parts:

- **Lab 1:** Sensor to Edge communication using sockets  
- **Lab 2:** Edge to Cloud communication using MQTT  
- **Lab 3:** Integration of the full IoT pipeline

---

# System Architecture

Sensor (Laptop 1)  
↓ Socket Communication  
Edge Device (Laptop 2)  
↓ MQTT Publish  
MQTT Broker (broker.emqx.io)  
↓ MQTT Subscribe  
Cloud Server (Laptop 1)

---

# Technologies Used

- Python
- Socket Programming
- MQTT Protocol
- paho-mqtt library
- Public MQTT Broker: **broker.emqx.io**

---

# MQTT Topic

---

# Lab 1 — Sensor to Edge Communication

## Objective

The goal of Lab 1 is to implement communication between a sensor device and an edge device using Python socket programming.

The sensor generates random temperature values and sends them to the edge device through a TCP connection.

---

## Workflow

1. The edge device runs a **socket server**.
2. The sensor connects to the server using a **socket client**.
3. The sensor generates random temperature values.
4. The sensor sends the values to the edge device.
5. The edge device receives and displays the data.

---

## Example Output

Sensor (Client)

---

# Lab 2 — Edge to Cloud Communication (MQTT)

## Objective

The goal of Lab 2 is to send sensor data from the edge device to a cloud subscriber using the MQTT messaging protocol.

---

## Workflow

1. The edge device acts as an **MQTT publisher**.
2. The cloud server acts as an **MQTT subscriber**.
3. Data is sent through a public MQTT broker.

Data flow:

---

# Lab 3 — Full IoT Pipeline Integration

## Objective

The goal of Lab 3 is to combine socket communication and MQTT messaging into a complete IoT pipeline.

---

## Workflow

1. The sensor generates temperature values.
2. The values are sent to the edge device using sockets.
3. The edge device receives the data.
4. The edge device publishes the data to an MQTT broker.
5. The cloud subscriber receives the data in real time.

Data flow:
