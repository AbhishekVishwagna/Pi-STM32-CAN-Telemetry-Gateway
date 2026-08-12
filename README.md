# Pi–STM32 CAN Telemetry Gateway

A Raspberry Pi + STM32-based automotive telemetry gateway that demonstrates CAN bus communication, embedded C (HAL), and a Python IoT pipeline on Linux. STM32 nodes emulate vehicle ECUs over CAN; the Pi acts as a gateway that ingests telemetry, publishes to MQTT, stores in InfluxDB, and visualizes it on a Grafana dashboard.

This project is designed to be built with minimal extra hardware: initially using UART to transport CAN frames between STM32 and Pi, with an optional upgrade path to a physical CAN bus using an MCP2515 module on the Pi and MCP2551 transceivers on the STM32 side.

---

## Features

- STM32 CAN nodes (HAL/CubeMX) emulating vehicle ECUs (e.g., Engine, Chassis) at 500 kbps  
- Framed CAN-over-UART transport to Raspberry Pi (no extra hardware required to start)  
- Python gateway on Pi: serial reader, frame parser, MQTT publisher, InfluxDB writer  
- Node-RED flow: MQTT → InfluxDB  
- Grafana dashboard: live RPM, speed, temperature with basic alerts  
- Optional upgrade: real CAN bus via MCP2515 (SocketCAN) + `python-can`

---

## Architecture

```text
[STM32 Node 1] ----\
                    \
[STM32 Node 2] -----+-- CAN bus (500 kbps) -- [MCP2551] -- (optional) -- [MCP2515] -- Raspberry Pi 4 B
                    /                                                      |
[STM32 + UART] ----/                                                       |
                                                                           v
                                                                  Python CAN Gateway
                                                                  (pyserial / python-can)
                                                                           |
                                                                           v
                                                                   MQTT (Mosquitto)
                                                                           |
                                                                           v
                                                           Node-RED → InfluxDB → Grafana
```

Initially, the CAN bus is simulated between STM32 boards and transported over UART to the Pi.

---

## Hardware

**Required (to start):**
- Raspberry Pi 4 B (Raspberry Pi OS, 64-bit recommended)
- STM32 Nucleo board(s) (e.g., NUCLEO-F401RE, F446RE, or similar with CAN)
- USB cables, jumper wires
- Wi‑Fi / Ethernet for Pi
---

## Software Stack

- **STM32:** STM32CubeMX + HAL (C)  
- **Raspberry Pi OS:** Bookworm / Bullseye  
- **Pi services:** Mosquitto (MQTT), InfluxDB, Node-RED, Grafana (Docker or native)  
- **Python (Pi):** `pyserial`, `paho-mqtt`, `influxdb-client`, (optionally `python-can`)

---

## Repository Structure

```text
.
├── README.md
├── docs/
│   ├── architecture.md
│   ├── can_frame_format.md
│   └── uart_framing_protocol.md
├── stm32/
│   ├── ecu_engine/
│   │   ├── CubeMX project & HAL code (CAN + UART)
│   └── ecu_chassis/
│       └── ...
├── pi_gateway/
│   ├── gateway.py          # Main Python gateway service
│   ├── parser.py           # UART frame parser
│   ├── mqtt_publisher.py   # MQTT publish logic
│   ├── influx_writer.py    # InfluxDB writer (optional)
│   ├── config.yaml         # Configuration (ports, topics, DB)
│   └── requirements.txt    # Python dependencies
├── infra/
│   ├── docker-compose.yml  # Mosquitto, InfluxDB, Node-RED, Grafana
│   └── node-red/
│       └── flow.json       # Node-RED flow (MQTT → InfluxDB)
├── scripts/
│   ├── setup_pi.sh         # Pi setup script (optional)
│   └── can_test_tx.py      # Simple CAN frame generator (test)
└── assets/
    └── diagrams/           # Architecture & wiring diagrams
```

---

---

## Development Workflow

- Firmware changes: edit STM32 projects in `stm32/`, commit with clear messages (e.g., `feat(can): add engine ECU telemetry frame`).  
- Gateway changes: modify Python code in `pi_gateway/`, test locally, then deploy to Pi.  
- Infrastructure: update `infra/docker-compose.yml` and Node-RED flows as needed.

---

## Testing

- Unit tests for Python parser and data models (optional, using `pytest`).  
- Integration test: run `scripts/can_test_tx.py` to simulate CAN frames and verify gateway + dashboard behavior.

---

## Roadmap

- [x] Initial project scaffolding and README  
- [ ] STM32 CAN + UART firmware (Engine ECU, Chassis ECU)  
- [ ] Python gateway (UART reader, parser, MQTT, InfluxDB)  
- [ ] Node-RED + InfluxDB + Grafana dashboard  
- [ ] Optional: MCP2515 SocketCAN integration and physical CAN bus wiring guide  
- [ ] Demo video and final documentation


---

## Acknowledgments

- STM32 CAN examples and HAL documentation  
- Raspberry Pi SocketCAN and `python-can` community resources  
- Node-RED, InfluxDB, and Grafana open-source communities
