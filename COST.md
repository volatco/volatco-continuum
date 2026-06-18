# Estimated Cost Analysis for VOL07 and VOL08

## Overview

This document provides first-pass cost estimates for deploying VOL07 and VOL08 modules within a Volatco persistent compute fabric.

---

# VOL07 — FeRAM Expansion Module

## Purpose

VOL07 provides persistent local storage for a compute island.

Functions include:

* Persistent dictionaries
* Checkpointing
* Routing tables
* Message queues
* Distributed state machines
* Recoverable execution state

## Typical Components

| Component             | Suggested Part Number   | Approximate Cost |
| --------------------- | ----------------------- | ---------------: |
| QSPI FeRAM            | CY15B116QI / CY15V116QI |           €18–25 |
| SPI Flash             | W25Q256JVSSIQ           |             €3–7 |
| Board Connector       | Samtec TSW series       |             €2–8 |
| Expansion Connector   | Samtec QSH/QTH series   |            €5–15 |
| Decoupling Capacitors | Murata GRM188 series    |             €1–3 |
| Bulk Capacitors       | Panasonic FR series     |             €1–5 |
| Reset Supervisor      | TPS3839K33DBVR          |          €0.50–2 |
| PCB                   | 4-layer FR4             |            €5–20 |
| Assembly              | Standard SMT assembly   |           €10–40 |

## Estimated Cost

| Volume      |                  Cost |
| ----------- | --------------------: |
| Prototype   |               €45–120 |
| Small batch |                €25–70 |
| Production  | Potentially below €20 |

---

# VOL08 — Expansion and Fabric Module

## Purpose

VOL08 enables:

* Multi-board communication
* Compute fabric scaling
* SerDes experimentation
* Inter-island communication
* Future clustering infrastructure

## Typical Components

### Passive Fabric Version

| Component                  | Suggested Part Number    | Approximate Cost |
| -------------------------- | ------------------------ | ---------------: |
| High-Speed Board Connector | Samtec QTH/QSH series    |           €10–25 |
| Micro-Coax Connector       | Hirose U.FL / MHF series |            €3–10 |
| Twinax Connector           | Samtec FireFly           |           €10–40 |
| Level Translator           | SN74AXC4T245             |             €1–3 |
| Clock Generator            | SiT8008 oscillator       |             €1–5 |
| Termination Components     | Vishay resistor network  |             €1–5 |
| PCB                        | 4-layer or 6-layer FR4   |           €10–50 |
| Assembly                   | Standard SMT assembly    |           €20–80 |

### Active Fabric Version

| Component             | Suggested Part Number | Approximate Cost |
| --------------------- | --------------------- | ---------------: |
| GA144A12 Processor    | GreenArrays GA144A12  |         Variable |
| SRAM                  | CY62167EV30LL         |            €5–15 |
| SPI Flash             | W25Q256JVSSIQ         |             €3–7 |
| FeRAM (optional)      | CY15B116QI            |           €18–25 |
| High-Speed Connectors | Samtec QTH/QSH series |           €10–25 |
| PCB                   | 6-layer FR4 preferred |           €20–80 |
| Assembly              | Standard SMT assembly |          €30–120 |

## Estimated Cost

### Passive Fabric Version

| Volume      |    Cost |
| ----------- | ------: |
| Prototype   | €80–250 |
| Small batch | €40–120 |

### Active Fabric Version

| Volume      |                                   Cost |
| ----------- | -------------------------------------: |
| Prototype   |                              €150–700+ |
| Small batch | Highly dependent on processor sourcing |

---

# VPB01 — Power Infrastructure Board

## Typical Components

| Component                 | Suggested Part Number              |
| ------------------------- | ---------------------------------- |
| Input Terminal Block      | Phoenix Contact MSTB 2,5/2-ST-5.08 |
| Output Terminal Blocks    | Phoenix Contact MSTB 2,5 series    |
| Input Fuse                | Littelfuse 0451 series             |
| Reverse Protection MOSFET | AO4407A                            |
| 12V→5V Buck               | TPS54331DR                         |
| 5V→3.3V Buck              | TPS62162                           |
| 3.3V→1.8V LDO             | TPS7A02-18                         |
| Current Monitor           | INA219AIDCNR                       |
| Shunt Resistor            | Vishay WSL2512 series              |
| Reset Supervisor          | TPS3839K33DBVR                     |
| Bulk Capacitors           | Panasonic FR series                |
| Ferrite Beads             | Murata BLM21 series                |
| Status LEDs               | Lite-On LTST-C series              |
| Debug Header              | 2×3 2.54 mm                        |

---

# Example Four-Island Fabric

```text
            VPB01
               |
    -------------------------
    |     |      |      |
  VOL00 VOL00 VOL00 VOL00
    |     |      |      |
  VOL07 VOL07 VOL07 VOL07
    \      |      |     /
           VOL08
```

## Design Philosophy

### VOL07

> One per compute island.

Persistence should be ubiquitous.

### VOL08

> Deploy only where communication and scaling are required.

Expansion should remain optional.

### VPB01

> Centralize power conversion, protection, measurement, and distribution.

Keep compute boards simple.

---

# Recommended First Prototype

For a practical first persistent-computing prototype:

### VOL07

* CY15B116QI
* W25Q256JVSSIQ
* TPS3839K33DBVR

### VOL08

* Samtec QTH/QSH connectors
* Hirose U.FL micro-coax connectors
* SN74AXC4T245
* Optional CY62167EV30LL SRAM

### VPB01

* Phoenix Contact MSTB terminal blocks
* TPS54331DR
* TPS62162
* TPS7A02-18
* INA219AIDCNR

This configuration balances cost, availability, scalability, and power efficiency while remaining aligned with the Volatco persistent-computing architecture.
