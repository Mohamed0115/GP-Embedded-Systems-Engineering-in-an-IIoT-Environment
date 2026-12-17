# Embedded Systems Engineering in an IIoT Environment

**Graduation Project (2025/2026)**  
**University:** Cairo University — Faculty of Engineering, Mechanical Design and Production Department  
**Supervisor:** Prof. Aly El-Shafei  
**Team:**
- Hassan Magdy Hassan Hussien
- Mohamed Ali Hamed Abdo

---

## Problem & Solution

### Problem
Unplanned equipment downtime is one of the largest operational costs in heavy industry (estimated at approximately USD 1.4 trillion annually among major global manufacturers, or nearly 11% of revenue). Traditional condition monitoring workflows rely on engineers physically visiting harsh or hazardous industrial sites with portable data loggers to collect vibration or process readings, then returning to an office to analyze them. This creates safety risks, delayed fault detection, and gaps between measurements.

Existing commercial solutions leave a gap for small and medium industrial facilities:
- **Traditional SCADA systems** are rigid, costly, and primarily built around PLCs and local HMIs.
- **Commercial predictive maintenance platforms** (e.g., Siemens Senseye, IBM Maximo, PTC ThingWorx, Schneider EcoStruxure) carry high licensing costs and vendor lock-in.
- **Standalone sensor devices** are affordable but lack centralized management, scalability, and multi-protocol integration.

### Solution
This project designs and implements an open, modular, Python-centric **Industrial Internet of Things (IIoT)** condition monitoring and predictive maintenance platform. It unifies:
- Multi-protocol industrial gateway communication (`TCP/IP`, `WebSocket`, `MQTT`, and `UDP`).
- A web-based platform built with **Streamlit** and custom HTML/CSS/JavaScript components for low-latency interaction.
- Hierarchical plant asset management (`Company → Plant → Zone → Machine → Point`) with interactive blueprint pin mapping.
- On-demand and scheduled vibration data acquisition with **Hanning-windowed FFT**, **RMS**, and acceleration-to-velocity (`g` ↔ `mm/s`) spectral conversion.
- Role-Based Access Control (RBAC) and user activity logging.

---

## System Architecture

The platform follows a five-layer IIoT architecture connecting field sensors to the web application and relational storage layer:

```mermaid
flowchart LR
    subgraph L1["1. Physical / Sensing Layer"]
        S1["Vibration Sensors<br/>(IEPE Accelerometers, e.g. AC115,<br/>Wireless CTC Sensors)"]
        S2["Temperature Sensors<br/>(RTD / Thermocouples)"]
        S3["Oil Quality Sensors<br/>(HiVor Online Sensor)"]
    end

    subgraph L2["2. Gateway / Data Acquisition Layer"]
        G1["Icon Research ITA-110 / ITA-120<br/>(24-bit ADC, 16 Channels)"]
        G2["CTC ConnectBridge<br/>(Bluetooth® to Ethernet)"]
        G3["DBRANE Gateway<br/>(Oil Telemetry Edge Hub)"]
    end

    subgraph L3["3. Network / Protocol Layer"]
        P1["TCP/IP Socket (Port 8020)<br/>ASCII Commands + Binary Stream"]
        P2["WebSocket (Port 5000)<br/>JSON Request/Response"]
        P3["MQTT (Port 1883)<br/>Mosquitto Pub/Sub"]
        P4["UDP<br/>(Prototyped)"]
    end

    subgraph L4["4. Server & Application Layer"]
        APP["Python Backend & Streamlit UI<br/>(function-based-iiot-app-v2)<br/>Async Drivers • Scheduler • FFT/RMS • RBAC"]
    end

    subgraph L5["5. Data Layer (Designed — Not Yet Connected in Repo)"]
        DB[("PostgreSQL Database<br/>Assets, Users, Gateways,<br/>Channels, Diagnosis, Faults")]
    end

    S1 --> G1
    S2 --> G1
    S1 --> G2
    S2 --> G2
    S3 --> G3

    G1 --> P1
    G2 --> P2
    G3 --> P3

    P1 --> APP
    P2 --> APP
    P3 -. "Tested externally" .-> APP
    P4 -. "Prototyped" .-> APP

    APP -. "Planned integration" .-> DB
```

---

## Hardware: Gateways & Sensors

### Sensors
- **Vibration:** Piezoelectric IEPE accelerometers (tested with **AC115**, `100 mV/g` sensitivity) and wireless Bluetooth® dynamic vibration sensors (CTC).
- **Temperature:** Industrial temperature probes (RTDs/thermocouples) and wireless sensor temperature channels.
- **Oil Quality:** **HiVor** online oil condition monitoring sensor measuring oil temperature, moisture content, and oil health (4–20 mA / mA channels via DBRANE).

### Industrial Gateways

| Gateway | Sensor Interface | Protocol & Port | Key Specs | Repo Status |
| :--- | :--- | :--- | :--- | :--- |
| **Icon Research ITA-110 / ITA-120** | 16 analog channels (plug-in screw terminals); IEPE (`24 VDC`, `3.6 mA`), AC, or DC jumper-selected coupling | **TCP/IP** (Port `8020`), ASCII commands + 32-bit big-endian binary stream | 24-bit ADC, 110 dB dynamic range, ±10 V input; ITA-110: 16 multiplexed ch (up to 102.4 kHz); ITA-120: 8 simultaneous dynamic ch (51.2 kHz/ch) + 8 DC ch | **Implemented** (`Gateways/ITA/` and `function-based-iiot-app-v2/`) |
| **CTC ACCESS360 ConnectBridge™** | Bluetooth® wireless sensors (vibration, temperature, battery) | **WebSocket** (Port `5000`), JSON API | PoE Ethernet controller with internal measurement buffering | **Partial / Planned** — standalone driver in `Gateways/CTC/` and legacy `CTC Connect` view exist; unified `Gateways` UI integration is marked **Coming soon** |
| **DBRANE Gateway** | Wired HiVor oil quality sensors (2-sensor and 5-sensor variants) | **MQTT** (Mosquitto broker, Port `1883`) | Publishes oil telemetry every 5 minutes | **Planned** — tested with Mosquitto and documented in the report; not in this repository |

---

## Communication Protocols

The project evaluated and worked with four industrial/network protocols:

- **TCP/IP:** Connection-oriented, ordered delivery. Used in the platform for the **ITA-110/120** gateway (`Gateways/ITA/CDSR.py`) using carriage-return-terminated (`\r`) ASCII commands (`CH`, `GA`, `SP`, `SR`, `TO`, `TL`, `AQ`, `BD?`, `FV?`, `DS?`) and a 16-byte header (`BD=` + 13-byte big-endian struct `>BBBBBIf`) followed by 32-bit signed big-endian samples (`>i`).
- **WebSocket:** Full-duplex real-time messaging over TCP. Used for the **CTC ConnectBridge** JSON API (`Gateways/CTC/functions.py`, `commands.py`) supporting authentication (`POST_LOGIN`), change subscriptions (`POST_SUB_CHANGES`), sensor discovery (`GET_DYN_CONNECTED`), and reading retrieval (`TAKE_DYN_READING`, `GET_DYN_READINGS`, `GET_DYN_TEMPS`, `GET_DYN_BATTS`).
- **MQTT:** Lightweight publish/subscribe messaging over TCP via a **Mosquitto** broker (port `1883`, authenticated with `allow_anonymous false`). Used during testing with the **DBRANE** gateway and HiVor oil sensor (documented in the report; standalone scripts are not in this repo).
- **UDP:** Lightweight, connectionless transport. Implemented and tested as client-server prototypes during the initial protocol exploration phase (documented in the report appendices; not in this repo).

---

## Platform Features (Implemented in `function-based-iiot-app-v2`)

The web application (`function-based-iiot-app-v2/app_clean.py`) is built with Streamlit and custom HTML/CSS/JS components (`streamlit.components.v1.declare_component`) to avoid native Streamlit table distortion and full-page rerun lag.

- **Authentication & Session Persistence (`views/login.py`, `core/state_manager.py`):**
  - Form-based login validated against an in-memory role dictionary (demo accounts exist for each role; credentials are intentionally omitted from this README).
  - Server-side session cache (`@st.cache_resource`) paired with a URL query token (`?t=<uuid>`) so browser refreshes do not log the user out.
  - Dark and Light UI theme toggle (`core/theme_engine.py`).

- **Role-Based Access Control (`app_clean.py`, `views/admin_panel_v2.py`):**
  - **Admin System:** Full access to `Dashboard`, `Gateways`, `ITA-110 Gateway`, `CTC Connect`, `Machines & Diagnosis`, `Diagnostics`, `New Diagnosis`, and `Admin Panel` (Tailwind-styled custom component table for user CRUD, search, and per-user cross-page activity logs).
  - **Vibration Engineer:** Access to `Dashboard`, `Gateways`, and `New Diagnosis`.
  - **Maintenance Engineer:** Access to `Dashboard` and `New Diagnosis` (view-only asset and telemetry inspection).

- **Assets & Diagnosis Hierarchy (`views/new_diagnosis.py`, `views/machines.py`, `views/diagnostics.py`):**
  - Custom interactive hierarchy canvas (`new_diagnosis_component`) organizing assets as **Company → Plant → Zone → Machine → Point**.
  - Supports uploading machine photos/blueprints, placing interactive measurement pins on machine images, assigning color-coded health status indicators, and opening dedicated point detail views.
  - Exposes configured measurement points to `views/gateways.py` so hardware channels bind directly to physical asset points.

  ![New Diagnosis interactive assets hierarchy](docs/images/assets-hierarchy.jpg)

- **Gateway Configuration (`views/gateways.py`, `views/ita_gateway.py`, `views/ctc_gateway.py`):**
  - Unified `Gateways` management UI (`gateways_component`) to register, edit, delete, and inspect **ITA-110** gateways in Table or Device view, inspect transaction logs, and open the embedded ITA-110 manual.
  - Per-channel configuration for all 16 ITA channels: measurement type (Acceleration, Velocity, Displacement, Temperature, Pressure), gain, sensitivity, `Fmax`, spectral lines, signal path (`SP`), optional high-pass/band-pass filters, measurement axis, and linked diagnosis point.
  - **CTC Connect** in the unified `Gateways` modal is currently marked **Coming soon (planned)**; a legacy `CTC Connect` page (`views/ctc_gateway.py`) and mock simulator (`Gateways_Sim/`) are included for testing.

- **Data Acquisition, Scheduling & Signal Processing (`views/gateways.py`, `core/utils.py`):**
  - **Manual readings:** On-demand acquisition displaying interactive Plotly time-domain waveforms and frequency-domain FFT spectra with live unit conversion between acceleration (`g`) and velocity (`mm/s`).
  - **Automated scheduling:** Group-based background acquisition running in Python `threading.Thread` workers (`_start_scheduler`) without blocking the UI.
  - **Signal processing (`core/utils.py`):** DC offset removal, **Hanning window** with amplitude correction, single-sided FFT (`numpy.fft.rfft`), **RMS** calculation, and frequency-domain integration/differentiation (`mm/s = g × 9806.65 / (2πf)`).
  - **CLI CSV export (`Gateways/ITA/main-3.py`):** Standalone script acquires 3 channels from the ITA gateway and saves raw samples to timestamped `ita_data_*.csv` files.

---

## Database Design (PostgreSQL)

> **Important Note:** The PostgreSQL database implementation is **not** included in this repository. The running Streamlit application currently stores state in memory (`st.session_state`). Commented-out `psycopg2` helper templates and SQL table drafts are provided in [`function-based-iiot-app-v2/core/db_gateway_helpers.py`](function-based-iiot-app-v2/core/db_gateway_helpers.py), and an earlier conceptual ER draft is in [`function-based-iiot-app-v2/database_schema.md`](function-based-iiot-app-v2/database_schema.md).

The target database architecture documented in the Graduation Project Report (Chapter 7, Figure 39) and Thesis Defense Presentation selects **PostgreSQL** over NoSQL and MySQL for full ACID compliance, strict relational integrity across plant assets and users, fine-grained role permissions, and native queryable `JSONB` storage for gateway channel configurations and reading payloads.

### Designed PostgreSQL Schema

```mermaid
erDiagram
    Company ||--o{ plant : contains
    plant ||--o{ Zone : contains
    Zone ||--o{ Machine_id : contains
    Machine_id ||--o{ Point : has

    Company ||--o{ Diagnosis : owns
    plant ||--o{ Diagnosis : locates
    Diagnosis ||--o{ diagnosis_points : maps
    Diagnosis ||--o{ reports : generates
    Diagnosis ||--o{ faults : records

    users ||--o{ reports : generated_by

    Point ||--o{ faults : linked_to
    Point ||--o{ gateway : monitored_by
    gateway ||--o{ gateway_channels : has

    Company {
        bigint Company_id PK
        text Location
        bigint Plant
    }

    plant {
        int plant_id PK
        int company_id FK
        text Plant
        text Location
    }

    Zone {
        int Zone_id PK
        int plant_id FK
        text Zone
    }

    Machine_id {
        int Machine_id PK
        int Zone_id FK
        text Location
        text Machine
    }

    Point {
        int Point_id PK
        int Machine_id FK
        int plant_id
        int Location
        bigint Results
    }

    Diagnosis {
        bigint Machine_id PK
        int Plant_id FK
        int Company_id FK
        text Location
        text Zone_Area_Name
        text Machine_Name
        bytea Machine_photo
        int Nominal_Speed
        enum VibrationCat_id
        enum Operational_Sig_id
        timestamptz Created_at
    }

    diagnosis_points {
        serial point_id PK
        int diagnosis_id FK
        double_precision x_position
        double_precision y_position
        varchar Z_position
        text description
    }

    users {
        serial id PK
        varchar username UK
        varchar full_name
        varchar email UK
        text password_hash
        enum role
        timestamptz created_at
        timestamptz last_login
        varchar Contact
    }

    reports {
        serial report_id PK
        int diagnosis_id FK
        int generated_by FK
        text pdf_path
        timestamp generated_at
    }

    faults {
        serial fault_id PK
        int diagnosis_id FK
        int point_id FK
        int severity
        varchar category
        text recommendation
    }

    gateway {
        serial gateway_id PK
        varchar gateway_name
        int gateway_version
        varchar serial_number UK
        int network_type
        varchar ip_address
        int port
        varchar status
        timestamp created_at
        text Location
        bigint point_id FK
    }

    gateway_channels {
        serial channel_id PK
        int gateway_id FK
        int channel_number "Unique with gateway_id"
        boolean enabled
        varchar sensor_type
        jsonb Channel_conf
        timestamptz last_reading
        jsonb Results
    }
```

---

## Development History

1. **Communication Protocol Testing:** Started by building and testing standalone Python client-server implementations for `TCP/IP`, `UDP`, `MQTT`, and `WebSocket` before adapting them to industrial gateway APIs.
2. **UI Prototyping (Figma):** Designed the platform screens, asset hierarchy flow, and gateway configuration layouts in Figma.
3. **Architecture Trials (Class-Based vs. Function-Based):** Built both class-based and function-based Streamlit prototypes to compare structure and maintainability; the **function-based** approach was selected.
4. **Iterative Platform Releases (`vm1` → `v2`):** Developed `vm1` using native Streamlit widgets, then evolved into `v2` (`function-based-iiot-app-v2`) by introducing custom HTML/CSS/JS Streamlit components for the Admin Panel, Gateways Registry, and New Diagnosis hierarchy canvas.

*Note: Not all early versions (protocol test scripts, Figma prototype files, the class-based trial, and `vm1`) are included in this repository.*

---

## Repository Structure

```text
.
├── LICENSE
├── README.md
├── docs/
│   └── images/                             # Platform & test-rig result screenshots
├── ita_data_*.csv                          # Sample raw ITA-110 CSV captures
├── Gateways/
│   ├── CTC/
│   │   ├── commands.py                     # CTC ConnectBridge WebSocket API commands
│   │   ├── functions.py                    # WebSocket connect/send/receive helpers
│   │   └── test.py                         # Standalone CTC WebSocket test script
│   └── ITA/
│       ├── CDSR.py                         # Async TCP/IP driver & binary unpacker (90 KB read buffer)
│       ├── commands_ip.py                  # IP validation & command execution wrappers
│       ├── parameters_con.py               # Interactive ITA parameter builder
│       ├── csv_des.py                      # CSV export & interactive prompt helpers
│       ├── main-3.py                       # Standalone 3-channel ITA acquisition CLI
│       ├── #1.py                           # Early ITA script
│       └── ita_data_*.csv                  # Sample ITA-110 channel captures
└── function-based-iiot-app-v2/
    ├── app_clean.py                        # Main Streamlit entry point & RBAC router
    ├── database_schema.md                  # Earlier conceptual PostgreSQL/TimescaleDB ER draft
    ├── test_import.py                      # Quick import verification script
    ├── core/
    │   ├── state_manager.py                # Session state, refresh-safe cache, unified activity logs
    │   ├── theme_engine.py                 # Dark/Light CSS theme injection
    │   ├── utils.py                        # Hanning-windowed FFT, RMS, g ↔ mm/s conversion
    │   └── db_gateway_helpers.py           # Commented-out PostgreSQL/psycopg2 integration template
    ├── hardware/
    │   └── gateway_bridge.py               # ITAWrapper & CTCWrapper (supports SIMULATION_MODE)
    ├── Gateways_Sim/                       # Mock ITA and CTC drivers for offline simulation
    ├── static/                             # Base64-encoded ITA-110 image & manual assets
    └── views/
        ├── login.py                        # Login form & role assignment
        ├── dashboard.py                    # Overview metrics, gateway connectivity, recent history
        ├── gateways.py                     # Unified gateway registry, channel config, scheduler
        ├── gateways_component/index.html   # Custom HTML/JS component for Gateways UI
        ├── new_diagnosis.py                # Asset hierarchy & point detail controller
        ├── new_diagnosis_component/index.html # Custom interactive hierarchy canvas
        ├── admin_panel_v2.py               # Admin user CRUD & activity log viewer
        ├── admin_component/index.html      # Custom Tailwind user registry table
        ├── admin_panel.py                  # Original native Streamlit admin panel (reference)
        ├── ita_gateway.py                  # Dedicated ITA-110 view (Admin menu)
        ├── ctc_gateway.py                  # Dedicated CTC Connect view (Admin menu)
        ├── machines.py                     # Legacy machine blueprint & sensor pin view
        └── diagnostics.py                  # Legacy tree-based diagnostics view
```

---

## How to Install & Run

### Prerequisites
- Python 3.10+ recommended

### 1. Install Dependencies
Install the packages imported by the web platform and gateway drivers:

```bash
pip install streamlit numpy pandas plotly pillow streamlit-image-coordinates websockets
```

*(Optional, for standalone MQTT testing or future PostgreSQL integration: `pip install paho-mqtt psycopg2-binary`.)*

### 2. Run the Web Platform (`function-based-iiot-app-v2`)

```bash
cd function-based-iiot-app-v2
python -m streamlit run app_clean.py
```

- **Offline / No-Hardware Mode:** To test the legacy `ITA-110 Gateway` and `CTC Connect` views without physical gateways connected, set `SIMULATION_MODE = True` in `function-based-iiot-app-v2/hardware/gateway_bridge.py` to use the mock drivers in `Gateways_Sim/`.
- **Login:** Sign in using one of the configured demo roles (`Admin System`, `Vibration Engineer`, or `Maintenance Engineer`) defined in `function-based-iiot-app-v2/views/login.py`.

### 3. Run Standalone Gateway Scripts (Optional)

**ITA-110 CLI Acquisition (TCP/IP port `8020`):**
```bash
cd Gateways/ITA
python main-3.py
```

**CTC ConnectBridge WebSocket Test (Port `5000`):**
> Before running, update the gateway IP and credentials in `Gateways/CTC/functions.py` and `Gateways/CTC/test.py` to match your local device.
```bash
cd Gateways/CTC
python test.py
```

---

## Results & Future Work

### Key Results
- **Test Rig Validation (ITA-110 vs. AZIMA DLI):** The platform was tested on a rotating machinery test rig using an **ITA-110** gateway and an **AC115** accelerometer (`Fmax = 1000 Hz`, `400` spectral lines, **Hanning** window, `100 mV/g` sensitivity, `Gain = 1`) across the X, Y (horizontal), and Z (vertical) axes. Time-domain waveforms and FFT spectra in both `g` and `mm/s` were cross-checked against a commercial **AZIMA DLI** vibration analyzer configured with identical parameters.
- **High-Throughput TCP Buffer Optimization:** During testing with long trace lengths (up to `32,768` samples, ~131 KB per binary packet), the initial `9,000`-byte `asyncio` read chunk caused `TimeoutError` failures due to fragmented reads. Increasing the read buffer in `Gateways/ITA/CDSR.py` to `90,000` bytes eliminated timeouts and achieved reliable acquisition.
- **Multi-Gateway Protocol Verification:** Verified live data acquisition from the ITA-110 (TCP/IP binary stream), CTC ConnectBridge (WebSocket JSON API), and DBRANE + HiVor oil sensor (Mosquitto MQTT broker publishing at 5-minute intervals).

#### Sample Test-Rig Reading (ITA-110, Z-Axis Vertical)

**Time Waveform (`g`):**
![Vertical Z-axis time waveform](docs/images/vertical-waveform.jpg)

**FFT Spectrum — Acceleration (`g`):**
![Vertical Z-axis FFT spectrum in g](docs/images/vertical-spectrum-g.jpg)

**FFT Spectrum — Velocity (`mm/s`):**
![Vertical Z-axis FFT spectrum in mm/s](docs/images/vertical-spectrum-mms.jpg)

### Future Work (Planned)
- **PostgreSQL Integration:** Connect the designed PostgreSQL schema (starting from `core/db_gateway_helpers.py`) to persist assets, users, gateway configurations, schedules, and historical readings.
- **Complete Multi-Gateway UI Support:** Finish integrating **CTC Connect** into the unified `Gateways` page (`views/gateways.py`) and integrate **DBRANE** (MQTT) into the web platform.
- **SCADA Integration:** Interface the platform with existing plant SCADA systems for unified OT/IT monitoring.
- **Machine Learning Diagnostics:** Add ML models for automated fault classification and Remaining Useful Life (RUL) prediction.
- **Alerts, Cloud & Scale:** Implement automated maintenance recommendations, real-time notifications, cloud-backed storage for remote monitoring, and support for additional industrial sensors and larger facilities.

---

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
