# AC Charging Station Retrofit with OCPP and Schedule Optimization

This project retrofits the hardware and control software of an existing AC electric vehicle (EV) charging station. A charging station management system (CSMS) calculates a schedule and sends it to the station over the Open Charge Point Protocol (OCPP). The station sets the current limit for each time slot. Operators can control charging remotely, monitor its progress, and debug the software alongside the hardware.

**Python · OCPP 2.0.1 · WebSocket · asyncio · Flask · SciPy · Raspberry Pi · Modbus RTU · PyQt5**

The team developed the system as an Advanced Design Project (ADP) at TU Darmstadt’s Institute for Mechatronic Systems (IMS) in Germany.

[Project repository](https://github.com/Jf-JIN/ADP_Ladesaeule_OCPP) · [Project report (PDF)](https://github.com/Jf-JIN/ADP_Ladesaeule_OCPP/blob/main/paper/main.pdf)

<p align="center">
  <img src="image/Testing.jpg" width="48%" alt="Vehicle charging test in the laboratory">
  <img src="image/ChargeStationHardware.jpg" width="48%" alt="Hardware inside the retrofitted charging station">
</p>
<p align="center"><em>A laboratory charging test with an EV (left) and the hardware inside the retrofitted station (right).</em></p>

## Contents

- [Project goals and features](#project-goals-and-features)
- [System architecture](#system-architecture)
- [Charging management and web interfaces](#charging-management-and-web-interfaces)
- [OCPP messaging and the asyncio boundary](#ocpp-messaging-and-the-asyncio-boundary)
- [Charging schedule optimization](#charging-schedule-optimization)
- [Schedule execution and revision](#schedule-execution-and-revision)
- [Hardware control and data acquisition](#hardware-control-and-data-acquisition)
- [Software simulation and lab validation](#software-simulation-and-lab-validation)
- [Engineering challenges and limitations](#engineering-challenges-and-limitations)
- [Technology stack and repository layout](#technology-stack-and-repository-layout)
- [Project resources and team](#project-resources-and-team)

## Project goals and features

The original station used physical buttons to start and stop charging at a fixed rate. The retrofit keeps those controls and adds scheduled charging. A user specifies how much energy they need and when they plan to leave. The CSMS computes a schedule, the station executes it, and meter readings provide feedback for later adjustments.

| Feature | How it works |
| :--- | :--- |
| Local control | Physical Start and Stop buttons control fixed-rate charging. Indicator lights show the station’s status. |
| Smart charging | The optimizer uses the energy target, departure time, electricity prices, household load, and available supply capacity to calculate a schedule. |
| Manual schedules | Users can upload a CSV schedule for the station to execute locally. |
| Remote communication | The station and CSMS use OCPP over WebSocket to exchange charging needs, profiles, and responses. |
| Monitoring | The web interface displays charging status, the schedule, metered energy, power, and logs. |
| Schedule revision | The station can request an updated schedule based on the energy already delivered and the time remaining. |
| Development with simulated hardware | Simulated electric vehicle supply equipment (EVSE), metering, and general-purpose I/O (GPIO) let developers test the control software. |

## System architecture

Two independent Python applications share the work. The charging station application runs on the station and controls the equipment. The CSMS runs the optimizer and sends the resulting schedule to the station.

<p align="center"><img src="image/system_architecture.png" width="95%" alt="Logical architecture of the charging station and CSMS"></p>

| Layer | Components and responsibilities |
| :--- | :--- |
| User interfaces | The station provides user and administration views. The CSMS interface exposes optimizer settings and results. |
| Application logic | `Client` coordinates user actions, communication, and device control. `Server` handles protocol exchanges and calls the optimizer. |
| Communication | OCPP client and server adapters, general-purpose WebSocket endpoints, and local signals. |
| Optimization | `DataGene` builds the time slots and their constraints. `Optimizer` calculates the charging schedule. |
| Execution | `GPIOManager` and `ChargeUnit` manage charging units, schedule execution, and feedback. |
| Hardware | EVSE controller, Shelly three-phase meter, buttons, indicator lights, and connector lock. |

The protocol exchange defines the boundary between optimization and device control. The station sends its charging needs to the CSMS and retains responsibility for applying the returned profile to the EVSE.

## Charging management and web interfaces

Both applications serve their web interfaces with Flask and use Flask-SocketIO to push operating data to the browser.

### Charging station interface

- Set the energy target, departure time, and optimization strategy.
- View the schedule, cumulative energy delivered, and charging status.
- Upload a manual schedule and start or stop charging.
- Inspect device data and logs to administer the station and diagnose problems.

<p align="center"><img src="image/light_GUI.png" width="90%" alt="Charging station web interface"></p>
<p align="center"><em>The charging station web interface.</em></p>

### CSMS optimizer interface

The CSMS displays optimizer status and parameters alongside the household load and the resulting charging schedule. Operators can use the plots to compare power demand before and after optimization.

<p align="center"><img src="image/web_opt.png" width="90%" alt="CSMS web interface for optimizer settings and results"></p>
<p align="center"><em>The CSMS web interface.</em></p>

## OCPP messaging and the asyncio boundary

### Smart charging message exchange

The station sends an OCPP 2.0.1 `NotifyEVChargingNeeds` request with the energy target, departure time, and electrical parameters. The CSMS computes a schedule and sends it back in a `SetChargingProfile` request. The station translates the profile into tasks for its local scheduler.

<p align="center"><img src="image/ocpp_charging_sequence.png" width="95%" alt="Sequence of OCPP smart charging messages between the station and the CSMS"></p>

The project includes message wrappers and protocol adapters for OCPP 1.6 and 2.0.1. Message generators build requests and responses from the protocol data models, so application code can reuse them when constructing nested payloads. Some optimization modes and messages used to visualize results are project-specific extensions.

A successful protocol response acknowledges receipt of the profile. The station validates the schedule and starts physical charging in separate steps.

### Synchronous application logic and asynchronous networking

The OCPP library uses asyncio, while the web services, device polling, and parts of the application use threads or synchronous functions. The communication adapters let those components submit outgoing messages without managing WebSocket coroutines themselves.

<p align="center"><img src="image/async_boundary.png" width="90%" alt="Boundary between synchronous application callbacks and asynchronous network communication"></p>

- `ManagerCoroutines` coordinates the asynchronous communication tasks.
- The OCPP ports queue outgoing requests and use an asyncio event to wake the sender.
- `XSignal` dispatches requests, responses, and status updates through synchronous and asynchronous callbacks.
- The adapters track message IDs, send times, responses, and timeouts so application code can handle the outcome and retry selected requests.

This interface separates networking from application logic. Thread safety across that boundary depends on how each operation is synchronized. A general-purpose WebSocket endpoint also provides a way to connect other local components.

## Charging schedule optimization

### Time slots and optimization model

Charging needs and household demand vary over time. The optimizer divides the period from the current time to the requested departure into slots of 15 minutes by default. For each slot it determines the electricity price, household load, and power available for charging.

<p align="center"><img src="image/optimizer_flow.png" width="86%" alt="Steps used to optimize a charging schedule"></p>

The decision variable $P_i$ is the charging power in slot $i$. With a fixed time step $\Delta t$ in hours, the model calculates total energy $E$ (kWh) and estimated cost $C$ using the electricity price $c_i$ in each slot.

$$
E = \sum_i P_i \Delta t,\qquad C = \sum_i P_i c_i \Delta t
$$

The objective balances the time to reach the energy target against the cost of charging, subject to the energy requirement and the power bounds for each slot.

$$
\min_{P} \quad w_t T(P) + w_c \widetilde C(P)
$$

Here $T(P)$ is the index of the first slot in which cumulative energy reaches the target, and $\widetilde C(P)$ is the cost term normalized by electricity price. The implementation uses NumPy and SciPy to solve the problem numerically and converts the resulting power values into a charging schedule. The experimental configuration can generate household load and price data locally without a live tariff feed.

### Three optimization strategies

| Strategy | Time weight | Cost weight | Objective |
| :--- | ---: | ---: | :--- |
| Dynamic adjustment (mode 0) | 0.5 | 0.5 | Balance charging time and cost. |
| Shortest charging time (mode 1) | 1 | 0 | Reach the energy target as early as possible. |
| Minimum charging cost (mode 2) | 0 | 1 | Minimize the estimated charging cost. |

The report calls mode 0 “Dynamic adjustment.” The current implementation keeps both weights fixed at 0.5. The call that would adjust them automatically is disabled. Schedule updates based on metered energy use a separate mechanism.

<p align="center"><img src="image/modcomparison.png" width="85%" alt="Comparison of the three charging strategies"></p>
<p align="center"><em>Comparison of the three optimization strategies from the project report.</em></p>

<p align="center">
  <img src="image/mod_0.png" width="32%" alt="Load and charging power with equal time and cost weights">
  <img src="image/mod_1.png" width="32%" alt="Load and charging power when minimizing time to target">
  <img src="image/mod_2.png" width="32%" alt="Load and charging power when minimizing cost">
</p>
<p align="center"><em>Household load and charging power for the balanced, shortest-time, and lowest-cost strategies, from left to right.</em></p>

These plots show results from the project experiments. Cost savings and peak-demand reductions in production remain unquantified. The model approximates minimum charging power, partial slots at the start and end of the schedule, and available grid capacity. A computed schedule can therefore exceed the grid limit in some cases, and the solver offers no guarantee of a global optimum.

## Schedule execution and revision

### Charging modes and execution

`ChargeUnit` connects the charging schedule to the device controls. It supports fixed-rate charging independently of the optimizer and can also execute a manually uploaded CSV schedule or a schedule from the CSMS.

<p align="center"><img src="image/charging_execution.png" width="82%" alt="Charging execution and measurement feedback"></p>

Each unit tracks its pending schedule, the current charging action, and completed schedules. It times each action using the absolute schedule start time and a relative offset. Connection status, meter readings, and stop requests determine how execution proceeds.

<p align="center"><img src="image/manual_charge_plan.png" width="85%" alt="Plot showing execution of a manually uploaded charging schedule"></p>
<p align="center"><em>Execution of a charging schedule uploaded as a CSV file.</em></p>

### Time alignment and feedback

Network and device startup delays can leave part of a schedule in the past by the time the station is ready to act on it. The station trims the elapsed portion and aligns the remaining intervals with its current position in the schedule.

<p align="center"><img src="image/schedule_alignment.png" width="90%" alt="Trimming elapsed intervals and aligning the remaining charging schedule"></p>

During smart charging, the station reads the energy already delivered and calculates how much the vehicle still needs. When the conditions for a schedule revision are met, the station sends the updated charging needs to the CSMS. The CSMS recalculates the remaining schedule to account for any deviation from the original plan. This automatic revision applies only to smart charging.

<p align="center"><img src="image/optimizer_charge_plan.png" width="88%" alt="Charging schedule from the optimizer alongside measured charging data"></p>
<p align="center"><em>An optimizer-generated schedule and the measurements recorded during execution.</em></p>

## Hardware control and data acquisition

The station runs on a Raspberry Pi. Separate hardware interfaces handle current settings, energy metering, and local user controls.

<p align="center"><img src="image/hardware_abstraction.png" width="90%" alt="Hardware abstraction layer and its interfaces to physical devices"></p>

| Component | Interface | Role |
| :--- | :--- | :--- |
| Raspberry Pi | Linux / Python | Runs the station controller, communications, and web service. |
| EVSE controller | RS-485 / Modbus RTU | Controls charging, reports device status, and accepts current settings. |
| Shelly Pro 3EM | HTTP | Measures voltage, current, power, and cumulative energy. |
| Buttons and LEDs | GPIO | Provide local controls and indicate station status. |
| Connector lock | GPIO | Locks and releases the connector as the charging state requires. |

### Access to the shared bus

EVSE status polling and control commands can originate from different threads and compete for the same Modbus serial port. `ModbusIO` provides a single shared access point. A thread lock serializes reads and writes, and a context manager scopes the lock to each operation. Device polling, status handling, and application commands can therefore share the port.

The data collection and CSV logging modules make Shelly measurements available to the web interface and the schedule revision logic. Independent real-time electrical protection remains outside the scope of this measurement and feedback path.

## Software simulation and lab validation

### Hardware simulator

The station software can run against simulated EVSE, GPIO, and Shelly interfaces during development. A JSON state file, a mock Modbus interface, and a simulated Shelly HTTP service supply the data the station expects from its devices. A PyQt5 interface lets developers inspect and change the simulated state.

<p align="center"><img src="image/simulation_architecture.png" width="90%" alt="How the simulated interfaces correspond to the physical devices"></p>

<p align="center"><img src="image/Simulator.png" width="92%" alt="PyQt5 interface for the hardware simulator"></p>
<p align="center"><em>The EVSE and Shelly simulator.</em></p>

### Laboratory tests

The project report traces validation from software simulation to charging an EV in the lab. It documents fixed-rate and scheduled charging, message exchange, data visualization, and the physical retrofit.

During commissioning, the team addressed three issues. The station needed a clearer indication that it was ready after startup, several threads competed for the serial port, and some device states observed during testing differed from their documented behavior.

## Engineering challenges and limitations

| Engineering challenge | Current implementation | Further work |
| :--- | :--- | :--- |
| Coordinating synchronous and asynchronous components | Communication adapters, message queues, and signal callbacks. | Define thread-safety guarantees and move time-consuming optimization work off the communication path. |
| Sharing hardware resources | A singleton access point, a lock, and a context manager for serial I/O. | Improve connection management and error recovery for multiple devices. |
| Differences between scheduled and delivered energy | Align schedules in time, execute them in segments, and optimize again for the remaining energy target. | Improve the model for partial time slots and refine the feedback strategy. |
| Electricity prices and load limits | Discrete time slots, per-slot power bounds, and three weighting strategies. | Handle slots with little or no power available for charging, model pauses explicitly, and support dynamic weights. |
| Cost of hardware validation | Simulated device interfaces, a graphical simulator, and lab tests. | Automate fault injection and extend integration test coverage. |
| Scale and reliability | Prototype communications and charging unit management. | Add multi-station scheduling, dynamic device registration, persistent storage, and production-grade security. |

The system is a research prototype. Independent real-time current protection, full OCPP conformance certification, and production-grade authentication and communications security remain outstanding. Long-term operation and large-scale deployment also await validation.

## Technology stack and repository layout

| Area | Technologies |
| :--- | :--- |
| Core runtime | Python 3.11, threading, asyncio |
| Networking | Python OCPP library, websockets, HTTP |
| Web services | Flask, Flask-SocketIO |
| Numerical computing | NumPy, SciPy |
| Hardware communication | pymodbus, GPIO, requests |
| Simulation and visualization | PyQt5, Matplotlib, CSV |
| Engineering documentation | PlantUML, LaTeX |

```text
ADP_Ladesaeule_OCPP/
├── python_script/
│   ├── main_Client.py                 # Charging station entry point
│   ├── main_Server.py                 # CSMS entry point
│   ├── server/                        # Application logic for the station and CSMS
│   ├── const/                         # System and device parameters
│   ├── sys_basis/
│   │   ├── Ports/                     # WebSocket, OCPP, and web interfaces
│   │   ├── Charge_Point/              # OCPP protocol adapters
│   │   ├── Generator_Ocpp_Std/        # Protocol message generation
│   │   ├── Optimize/                  # Charging strategies and schedule optimization
│   │   ├── GPIO/                      # Device abstractions, execution, polling, and data collection
│   │   ├── CSV_Loader.py
│   │   ├── Manager_Coroutine.py
│   │   └── XSignal.py
│   ├── tools/                         # Data generation, logging, and utilities
│   ├── test/                          # Simulators and interface tests
│   └── requirements.txt
├── dev/                               # Design and test documentation
├── paper/                             # Project report and LaTeX source
├── ppt/                               # Project presentations
├── image/                             # Images used in this README
└── plantuml/                          # Source files for the supplementary diagrams
```

## Project resources and team

- [Project report (PDF) — *ADP – Charging Station Upgrade to OCPP Communication for Smart Charging*](https://github.com/Jf-JIN/ADP_Ladesaeule_OCPP/blob/main/paper/main.pdf)
- [LaTeX source for the report](https://github.com/Jf-JIN/ADP_Ladesaeule_OCPP/blob/main/paper/main.tex)
- [Design and development documents](https://github.com/Jf-JIN/ADP_Ladesaeule_OCPP/tree/main/dev)
- [Official OCPP resources](https://openchargealliance.org/)

**Project team** — Junfan Jin, Can Zeng, Yunan Jiang, and Huang Chen

**Supervisor** — [**Dr.-Ing. Thomas Franzelin**](https://www.ims.tu-darmstadt.de/institut/team_ims/thomas_franzelin__m__sc__/index.de.jsp)

**Reviewer** — [**Prof. Dr.-Ing. Stephan Rinderknecht**](https://www.ims.tu-darmstadt.de/institut/team_ims/stephan_rinderknecht/index.de.jsp)

TU Darmstadt · Institute for Mechatronic Systems (IMS)
