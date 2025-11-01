# DecentralizedMesh IoT Mesh with Self-Healing Network

**Hardware:** STM32F103C8T6 + NRF24L01 + 2.8" ILI9341 TFT (SPI)

---

## 1. System Overview
This project implements a decentralized, fault-tolerant wireless network using STM32 microcontrollers and NRF24L01 transceivers.  
Each node can communicate directly with its neighbors, detect failures, and rebuild routes automatically.  
The master node includes a 2.8" TFT touchscreen that displays network status and allows basic user control (e.g., turn lights ON/OFF, request temperature).

---

## 2. Node Roles
| Node | Hardware | Function |
|------|-----------|-----------|
| **N1 – Master Node** | STM32F103 + NRF24L01 + ILI9341 TFT | Displays network map, sends global commands |
| **N2 – Light Node** | STM32F103 + NRF24L01 + LED | Responds to LIGHT_ON / LIGHT_OFF commands |
| **N3 – Sensor Node** | STM32F103 + NRF24L01 + DHT11 | Sends periodic temperature data |
| **N4 (future)** | STM32F103 + NRF24L01 | Expansion node (scalability test) |

---

## 3. Communication Protocol
All data is sent as a 34-byte structured packet:

```c
typedef struct {
    char src[6];     // Source node (e.g. "N1")
    char dest[6];    // Destination node (e.g. "N2" or "ALL")
    char type[8];    // "HELLO", "PING", "PONG", "CMD", "DATA", "FAIL"
    char data[16];   // Payload (command, value, etc.)
} Packet;
