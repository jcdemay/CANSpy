# CANSpy

**CANSpy** is a low-latency, inline CAN bus auditing platform designed for security testing, penetration testing, protocol analysis, and reverse engineering of CAN-based devices.

CANSpy was developed by **Arnaud Lebrun** and **Jonathan-Christofer Demay** and publicly presented in Las Vegas in August 2016 at both **Black Hat USA 2016** and **DEF CON 24** : *CANSPY: a Framework for Auditing CAN Devices*.

At the time of the research, both authors were affiliated with **Airbus Defence and Space**.

CANSpy provides security auditors with capabilities similar in spirit to an interception proxy: rather than simply listening to or transmitting CAN frames, it can be inserted **inline between two CAN networks or between a CAN device and its bus** in order to intercept traffic and decide whether frames should be forwarded, blocked, modified, captured, replayed, or replaced.

---

## Overview

Most conventional CAN interfaces provide a way to send and receive CAN frames.

CANSpy was designed to go further.

By providing **two independent CAN interfaces**, the platform can be physically inserted between communicating CAN devices and perform man-in-the-middle operations with low latency.

CANSpy can operate:

- **autonomously**, using locally configured filtering rules;
- **interactively**, through Ethernet and packet manipulation tools such as Scapy;
- **standalone**, using a Micro SD card for capture, logging, and replay;
- through an **interactive UART shell**;
- remotely using its Ethernet command service.

A simplified setup looks like this:

```text
        CAN network A
             |
             |
          +------+
          | CAN1 |
          |      |
          |CANSpy|------ Ethernet ------ Auditor workstation
          |      |                         Scapy / Wireshark
          | CAN2 |
          +------+
             |
             |
        CAN network B
```

CANSpy can therefore be used as an inline auditing platform:

```text
ECU / Device
     |
     |
   CAN1
     |
+----------+
|          |
|  CANSpy  | -------- Ethernet -------- Host computer
|          |
+----------+
     |
   CAN2
     |
     |
CAN network
```

---

## Features

CANSpy provides:

- Two independent CAN interfaces
- Inline CAN man-in-the-middle operation
- Low-latency CAN frame processing
- CAN frame monitoring
- Frame forwarding
- Frame dropping
- Rule-based filtering
- Real-time frame alteration
- CAN frame injection
- Ethernet wiretapping
- Bidirectional CAN/Ethernet bridging
- Remote command execution over Ethernet
- SocketCAN encapsulation
- Wireshark integration
- Scapy integration
- PCAP traffic capture
- PCAP replay
- Micro SD logging
- Standalone operation
- Interactive UART shell
- Configurable CAN bus speeds
- Independent configuration of both CAN interfaces
- Support for standard and extended CAN frames
- Support for RTR and data frames

The platform was specifically designed to handle **two CAN buses simultaneously** while keeping processing latency as low as possible.

---

## Hardware

The original CANSpy hardware is built around three main components.

### STM32F4DISCOVERY

CANSpy uses an **STMicroelectronics STM32F4DISCOVERY** board based on the:

```text
STM32F407VGT6
ARM Cortex-M4
```

The STM32F407 provides the two CAN controllers required for inline operation.

### STM32F4DIS-BB

The STM32F4DISCOVERY board is combined with an **STM32F4DIS-BB expansion board**.

The expansion board provides connectivity used by CANSpy for:

- 10/100 Ethernet
- Micro SD
- UART / RS-232

### CANSpy DUALCAN Board

Because the STM32F4DIS-BB does not provide the CAN transceivers and connectors needed by the two CAN controllers, a dedicated expansion board was designed for CANSpy.

The **DUALCAN** board provides:

- CAN1 transceiver
- CAN2 transceiver
- Two CAN DB9 connectors
- CAN termination configuration
- CAN interconnection options
- CAN signal access
- Power configuration

The complete hardware design is included in this repository.

---

## Hardware Design Files

The `Hardware/` directory contains the design and production files for the CANSpy DUALCAN board.

```text
Hardware/
├── DUALCAN-v1_3-BoM.xlsx
├── DUALCAN-v1_3-Schematics1.pdf
├── DUALCAN-v1_3-Schematics2.pdf
├── DUALCAN-v1_3.PcbDoc
├── DUALCAN-v1_3.GBL
├── DUALCAN-v1_3.GBO
├── DUALCAN-v1_3.GBP
├── DUALCAN-v1_3.GBS
├── DUALCAN-v1_3.GD1
├── DUALCAN-v1_3.GG1
├── DUALCAN-v1_3.GKO
├── DUALCAN-v1_3.GM1
├── DUALCAN-v1_3.GTL
├── DUALCAN-v1_3.GTO
├── DUALCAN-v1_3.GTP
└── DUALCAN-v1_3.GTS
```

These files include:

- schematics;
- bill of materials;
- PCB source;
- Gerber/manufacturing files.

---

## CAN Termination

A CAN bus normally requires proper termination at both ends of the bus.

The DUALCAN board provides configurable CAN termination for the two interfaces.

When inserting CANSpy into an existing network, termination should be configured according to the topology of the test setup.

Incorrect termination can cause communication errors or prevent the CAN network from operating correctly.

---

## Repository Structure

The repository is organized as follows:

```text
CANSpy/
├── Application/
│   ├── CANSPY/
│   │   ├── Inc/
│   │   └── Src/
│   ├── HAL/
│   └── LIB/
│
├── Drivers/
│
├── Hardware/
│   ├── DUALCAN-v1_3-BoM.xlsx
│   ├── DUALCAN-v1_3-Schematics1.pdf
│   ├── DUALCAN-v1_3-Schematics2.pdf
│   ├── DUALCAN-v1_3.PcbDoc
│   └── Gerber / manufacturing files
│
├── MDK-ARM/
│   ├── CANSPY.uvprojx
│   ├── CANSPY.uvoptx
│   ├── CANSPY.uvguix.pentest
│   └── startup_stm32f407xx.lst
│
└── Software/
    ├── Scapy/
    │   ├── can.py
    │   └── diagsim.py
    │
    └── Wireshark/
        └── socketcan.lua
```

---

## Firmware Architecture

CANSpy firmware is organized around **devices**, **services**, and a lightweight scheduling architecture.

The platform has the following main device types:

```text
CAN1
CAN2
Ethernet
SDCARD
UART
```

The two CAN devices can operate independently and can be configured for different bus speeds.

The firmware was designed to prioritize CAN-related operations while allowing lower-priority tasks such as debugging and configuration to execute asynchronously.

---

## CAN Services

CANSpy registers a number of services on each CAN interface.

### `inject`

Injects frames onto a CAN interface.

This service allows frames generated by another CANSpy service or by an external host to be transmitted onto the bus.

### `filter`

Processes CAN traffic using locally stored filtering rules.

A rule can:

```text
Forward a frame
Drop a frame
Alter a frame and forward it
```

The filtering engine allows CANSpy to operate autonomously without requiring every CAN frame to be sent to a host computer.

### `forward`

Forwards CAN traffic directly to the other CAN interface.

This service bypasses the filtering engine and provides straightforward CAN-to-CAN forwarding.

---

## Ethernet Services

Ethernet is an important part of CANSpy's architecture because it provides significantly more bandwidth than the UART interfaces commonly found on inexpensive CAN adapters.

It also allows CANSpy to interact with existing packet analysis and packet manipulation tools.

### `wiretap`

The `wiretap` service sends CAN traffic to the host computer.

CAN frames are encapsulated using the Linux **SocketCAN** frame format.

The default experimental EtherType used for CAN traffic is:

```text
0x88b5
```

### `bridge`

The `bridge` service provides bidirectional communication between the host computer and CAN buses.

It combines:

- CAN traffic monitoring;
- CAN frame injection from the host.

This allows a workstation to receive a frame, process or modify it, and decide whether a corresponding frame should be transmitted back onto a CAN bus.

For example:

```text
CAN1
  |
  v
CANSpy
  |
  v
Ethernet
  |
  v
Scapy
  |
Inspect / modify / filter
  |
  v
Ethernet
  |
  v
CANSpy
  |
  v
CAN2
```

### `command`

The `command` service allows CANSpy shell commands to be executed remotely over Ethernet.

The default experimental EtherType for command traffic is:

```text
0x88b6
```

Command traffic intentionally uses a different EtherType from CAN frame traffic.

---

## Micro SD Services

CANSpy can use a Micro SD card installed on the STM32F4DIS-BB board.

This allows the platform to perform useful operations without a permanently connected host computer.

### `capture`

Captures CAN traffic directly into a **PCAP** file.

Configuration options include:

- capture filename prefix;
- capture of injected frames;
- capture behavior based on filtering rules.

### `logging`

Writes CANSpy events and debugging information to log files.

### `replay`

Generates CAN traffic from a previously recorded PCAP file.

Replay can be configured to:

- select the PCAP file;
- select the CAN interface;
- replay traffic repeatedly.

This makes it possible to use CANSpy as a standalone CAN traffic replay platform.

---

## Standalone Operation

One of CANSpy's design objectives is the ability to operate without a host computer.

With:

- external power;
- configured services;
- filtering rules;
- and a Micro SD card;

CANSpy can autonomously:

- monitor CAN traffic;
- capture traffic;
- filter frames;
- alter frames;
- inject frames;
- replay traffic;
- log events.

---

## Interactive Shell

CANSpy provides an interactive shell through UART.

The original firmware exposes commands including:

```text
help
stats
device
service
option
filter
inject
ls
rm
mv
cd
pwd
cat
xxd
pcap
mkdir
rmdir
```

### `help`

Displays command help.

### `stats`

Displays information about the CANSpy platform.

### `device`

Displays or modifies device status.

### `service`

Displays or modifies service status.

### `option`

Displays or modifies device and service options.

### `filter`

Displays or modifies filtering rules.

### `inject`

Injects CAN frames.

### File system commands

The shell also provides several commands for interacting with files stored on the Micro SD card:

```text
ls
rm
mv
cd
pwd
cat
xxd
pcap
mkdir
rmdir
```

---

## CAN Filtering Engine

CANSpy supports two approaches to CAN traffic filtering.

### Host-based Filtering

CANSpy can forward traffic to a host computer over Ethernet.

The host can then use a packet manipulation framework such as Scapy to:

1. receive a frame;
2. inspect it;
3. modify it if necessary;
4. decide whether to forward it;
5. inject the resulting frame back through CANSpy.

This approach is particularly useful for complex or higher-layer protocol processing.

### Embedded Filtering

CANSpy also provides a local filtering engine running directly on the STM32.

This minimizes dependency on the host computer and reduces latency for simple filtering operations.

A filtering rule follows the general structure:

```text
IF:     [CAN1|CAN2]
ID:     [=|>|<|!][UINT]
TYPE:   [RTR|DATA]
SIZE:   [=|>|<|!][UINT]
DATA:   [BEG|END|CON|EQU|REG]:[C-LIKE ESCAPE SEQUENCE|REGULAR EXPRESSION]
ACTION: [DROP|FWRD|ALTR]
CHANGE: [C-LIKE ESCAPE SEQUENCE]
```

The keyword:

```text
ANY
```

can be used when a particular field should not be considered during matching.

---

## Payload Matching

CANSpy supports several payload matching operations.

### `BEG`

Payload begins with the specified byte sequence.

### `END`

Payload ends with the specified byte sequence.

### `CON`

Payload contains the specified byte sequence.

### `EQU`

Payload exactly equals the specified byte sequence.

### `REG`

Payload matches a regular expression.

---

## Filtering Actions

Three main actions are available.

### `FWRD`

Forward the matching CAN frame.

### `DROP`

Drop the matching CAN frame.

### `ALTR`

Modify the matching CAN frame and then forward it.

---

## Filtering Examples

Drop all RTR frames:

```text
Filter add ANY ANY RTR ANY ANY DROP
```

Forward CAN1 frames with an identifier greater than `130` when their payload ends with bytes `44 45`, replacing those bytes with `42`:

```text
Filter add CAN1 >130 DATA ANY END:"\x44\x45" ALTR "\x42"
```

A regular expression can also be used:

```text
Filter add ANY ANY DATA ANY REG:"^(\x44).*(\x45)$" ALTR "\x34" "\x35"
```

Because regular-expression execution time is less predictable than simpler matching operations, the original CANSpy design recommends using the simpler operators whenever possible in timing-sensitive configurations.

---

## SocketCAN

CANSpy uses the Linux **SocketCAN** frame structure when transporting CAN frames over Ethernet.

This makes it possible to reuse existing networking and security tools instead of introducing a completely proprietary CAN representation.

The default CAN encapsulation EtherType is:

```text
0x88b5
```

The default command EtherType is:

```text
0x88b6
```

These values are from the local experimental EtherType range.

---

## Wireshark Integration

Wireshark supports SocketCAN dissection.

The repository provides:

```text
Software/Wireshark/socketcan.lua
```

The Lua script associates CANSpy Ethernet traffic with Wireshark's SocketCAN dissector.

This allows CAN traffic captured through CANSpy to be inspected directly in Wireshark.

Typical architecture:

```text
CAN bus
   |
CANSpy
   |
Ethernet
   |
Wireshark
   |
SocketCAN dissector
```

---

## Scapy Integration

CANSpy was designed to work with packet manipulation frameworks such as **Scapy**.

The repository contains:

```text
Software/Scapy/can.py
Software/Scapy/diagsim.py
```

These files contain the CAN/SocketCAN support and diagnostic simulation code associated with the original research.

Scapy can be used to:

- dissect CAN frames;
- inspect protocol fields;
- create CAN frames;
- modify captured traffic;
- generate responses;
- prototype higher-layer protocols;
- emulate CAN devices.

Conceptually:

```text
CAN device
    |
  CAN1
    |
 CANSpy
    |
 Ethernet
    |
  Scapy
    |
 Analysis / manipulation
    |
 Ethernet
    |
 CANSpy
    |
  CAN2
    |
CAN network
```

---

## Building the Firmware

The repository includes the original **Keil MDK-ARM / µVision** project.

The project file is:

```text
MDK-ARM/CANSPY.uvprojx
```

Clone the repository:

```bash
git clone https://github.com/jcdemay/CANSpy.git
cd CANSpy
```

Open:

```text
MDK-ARM/CANSPY.uvprojx
```

with Keil MDK-ARM / µVision.

The firmware targets the STM32F407 used by the STM32F4DISCOVERY board.

Build the project and flash the firmware through the STM32F4DISCOVERY's ST-LINK interface.

---

## Typical Use Cases

CANSpy was designed for authorized security research and CAN device assessment.

Typical use cases include:

- ECU penetration testing
- CAN protocol reverse engineering
- CAN traffic analysis
- CAN gateway testing
- Inline traffic manipulation
- Frame filtering experiments
- CAN protocol fuzzing
- Diagnostic device testing
- OBD-II research
- ECU simulation
- Test bench development
- Embedded system security auditing

---

## OBD-II Research

One of the examples presented in the original research places CANSpy between a vehicle and an ELM327-based OBD-II interface.

The setup makes it possible to observe traffic between the diagnostic interface and the vehicle:

```text
Vehicle
   |
 OBD-II
   |
 CANSpy
   |
 ELM327
   |
Diagnostic application
```

With the `forward` and `wiretap` services enabled, traffic can continue to flow while simultaneously being captured and inspected.

Wireshark can then decode the SocketCAN traffic received from CANSpy.

---

## ECU Simulation

The original research also demonstrated another use of the platform: instead of testing an ECU through an OBD-II diagnostic tool, CANSpy and Scapy can be used to **partially emulate vehicle ECUs**.

This provides a test environment for examining the behavior of diagnostic devices and software connected to an OBD-II interface.

---

## Conferences

### Black Hat USA 2016

CANSpy was presented at **Black Hat USA 2016** in Las Vegas on August 3, 2016.

#### CANSPY: A Platform for Auditing CAN Devices

**Authors / Speakers**

- Jonathan-Christofer Demay
- Arnaud Lebrun

**Black Hat White Paper**

[CANSPY: a Platform for Auditing CAN Devices](https://www.blackhat.com/docs/us-16/materials/us-16-Demay-CANSPY-A-Platorm-For-Auditing-CAN-Devices-wp.pdf)

**Black Hat session**

[Black Hat USA 2016 — Briefings](https://www.blackhat.com/us-16/briefings.html)

The paper describes:

- CAN architecture;
- CAN security auditing methodology;
- CANSpy hardware;
- firmware architecture;
- scheduling;
- CAN services;
- Ethernet services;
- Micro SD services;
- filtering rules;
- SocketCAN encapsulation;
- Wireshark integration;
- Scapy integration;
- OBD-II testing;
- ECU simulation.

### DEF CON 24

CANSpy was also presented at **DEF CON 24** in Las Vegas in August 2016.

#### CANSPY: a Framework for Auditing CAN Devices

**Speakers**

- Jonathan-Christofer Demay
- Arnaud Lebrun

**DEF CON 24 recording**

[DEF CON 24 — CANSPY](https://www.youtube.com/watch?v=vTsdxNGS_xc)

The DEF CON presentation covers the motivation behind CANSpy, its architecture, inline CAN interception, filtering, Ethernet integration, and its use as an auditing platform.

---

## Authors

CANSpy was created by:

**Arnaud Lebrun**

**Jonathan-Christofer Demay**

At the time CANSpy was presented at Black Hat USA 2016 and DEF CON 24, both authors were affiliated with:

**Airbus Defence and Space**

---

## Safety and Responsible Use

CANSpy can intercept, block, alter, replay, and inject CAN communications.

These capabilities can affect the behavior of connected systems.

Use CANSpy only:

- on systems you own;
- on systems you are explicitly authorized to test;
- in controlled laboratory or test-bench environments;
- with appropriate electrical and operational safety precautions.

Do not experiment with safety-critical CAN systems while vehicles or machinery are operating in conditions where unexpected behavior could cause injury or damage.

CANSpy is intended for legitimate security research, penetration testing, protocol analysis, and educational purposes.

---

## License

CANSpy is distributed under the **BSD 3-Clause License**.

```text
Copyright (c) 2016 Arnaud Lebrun and Jonathan-Christofer Demay

Redistribution and use in source and binary forms, with or without modification,
are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice,
   this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its contributors
   may be used to endorse or promote products derived from this software
   without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

SPDX identifier:

```text
BSD-3-Clause
```

---

## References

- [CANSpy GitHub repository](https://github.com/jcdemay/CANSpy)
- [Black Hat USA 2016 — CANSPY White Paper](https://www.blackhat.com/docs/us-16/materials/us-16-Demay-CANSPY-A-Platorm-For-Auditing-CAN-Devices-wp.pdf)
- [Black Hat USA 2016 — Briefings](https://www.blackhat.com/us-16/briefings.html)
- [DEF CON 24 — CANSPY presentation](https://www.youtube.com/watch?v=vTsdxNGS_xc)
- [SocketCAN — Linux CAN subsystem](https://www.kernel.org/doc/html/latest/networking/can.html)
- [Scapy](https://scapy.net/)
- [Wireshark](https://www.wireshark.org/)
- [STM32F407](https://www.st.com/en/microcontrollers-microprocessors/stm32f407-417.html)

---

## Citation

If you use CANSpy for research work, please reference the original 2016 publication:

```text
Arnaud Lebrun and Jonathan-Christofer Demay,
"CANSPY: a Platform for Auditing CAN Devices,"
Black Hat USA, Las Vegas, 2016.
```
