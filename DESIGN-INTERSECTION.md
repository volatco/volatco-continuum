```
                 VPB01 / TB002
        high-current power + measurement
                    |
                    | J1 power input
                    v
+------------------------------------------------+
| VOL00 / Volatco                                |
|                                                |
|  dual GA144A12-class chips                     |
|  2 MB SRAM                                     |
|  32 MB SPI flash                               |
|                                                |
|  J2/J3 = shunt/current measurement points      |
|  J4    = manual/external reset                 |
|  J5    = dev / production watchdog mode        |
|  J7    = polyFORTH terminal + watchdog pulse   |
|  J8    = IDE serial + reset                    |
|  J9-J13 = exposed chip I/O                     |
+------------------------------------------------+
                    |
                    |
        +-----------+-----------+
        |                       |
        v                       v
   VOL07 FeRAM             VOL08 Multichip
   persistent state        SerDes / expansion fabric
```

# VPB01 Integration with Existing Volatco Hardware

## Overview

VPB01 extends the existing Volatco hardware ecosystem by providing centralized power conversion, protection, measurement, and distribution.

The design respects a key Volatco principle:

> Compute boards perform computation.
>
> Power boards provide power.

This preserves the low-power characteristics of existing Volatco boards while enabling larger multi-board systems.

---

## Existing Volatco Platform

Current Volatco hardware provides:

* Dual GA144A12-class processors
* 2 MB SRAM
* 32 MB SPI Flash
* Exposed processor I/O
* Current measurement points
* Serial development interface
* Watchdog support
* External power input

Notably:

> Volatco boards intentionally avoid onboard voltage regulation to minimize quiescent power consumption.

---

## Proposed System Architecture

```text
                 VPB01 / TB002
       Power Distribution and Monitoring
                        |
                        |
                        v

+------------------------------------------------+
| VOL00                                          |
|                                                |
|  Dual GA144A12                                |
|  SRAM                                          |
|  SPI Flash                                     |
|                                                |
|  J1  Power Input                               |
|  J2  Current Measurement                       |
|  J3  Current Measurement                       |
|  J4  Reset                                     |
|  J5  Development / Watchdog                    |
|  J7  Terminal / Watchdog                       |
|  J8  IDE Serial                                |
|  J9+ General I/O                               |
|                                                |
+------------------------------------------------+
             |                      |
             |                      |
             v                      v

        VOL07 FeRAM           VOL08 Expansion
       Persistent State       Compute Fabric
```

---

## Module Responsibilities

### VOL00

Primary compute module.

Responsibilities:

* Execute computation
* Run polyFORTH
* Interface with SRAM
* Interface with SPI Flash
* Expose processor I/O

### VOL07

Persistent memory module.

Responsibilities:

* FeRAM storage
* Checkpointing
* Persistent dictionaries
* Message queues
* Routing state

### VOL08

Expansion and interconnect module.

Responsibilities:

* Multi-board communication
* SerDes experimentation
* Compute fabric scaling
* Island-to-island communication

### VPB01 / TB002

Power infrastructure module.

Responsibilities:

* Power conversion
* Power protection
* Rail monitoring
* Current measurement
* Reset distribution
* Power-good distribution

---

## Power Architecture

### Input

Recommended:

```text
12 V DC
```

Input sources:

* Bench supply
* External adapter
* Battery systems
* Future solar systems

### Distribution

```text
12 V Input
     |
 Protection
     |
 Power Conversion
     |
 Monitoring
     |
 Terminal Blocks
     |
 VOL00 / VOL07 / VOL08
```

### Generated Rails

| Rail         | Purpose               |
| ------------ | --------------------- |
| 5 V          | Auxiliary peripherals |
| 3.3 V        | Flash, FeRAM, I/O     |
| 1.8 V        | Compute nodes         |
| Future rails | SerDes and expansion  |

---

## Current Measurement Strategy

Volatco already exposes current-measurement jumpers.

VPB01 extends this capability by adding:

* Per-board current sensing
* Per-rail current sensing
* Startup current analysis
* POPS-per-watt measurement

This supports energy-focused system development.

---

## Voltage Margin Requirements

Special care must be taken when measuring current.

Large shunt resistors can reduce the processor supply voltage.

Target:

```text
Vcore > 1.62 V
```

under all operating conditions.

Current measurement circuitry should therefore be designed to minimize voltage drop.

---

## Design Philosophy

Traditional systems:

```text
Power
  +
Compute
  +
Memory

all mixed together
```

Volatco approach:

```text
Compute Board
    =
Computation

Power Board
    =
Infrastructure

Expansion Boards
    =
Capabilities
```

This allows each subsystem to evolve independently.

---

## Future Fabric Vision

```text
         VPB01
            |
    -----------------
    |       |       |
    |       |       |
  VOL00   VOL00   VOL00
    |       |       |
  VOL07   VOL07   VOL07
    |       |       |
    ----- VOL08 -----
```

Each compute island owns:

* Local computation
* Local persistent state
* Local communication resources

The resulting machine becomes a distributed persistent computing fabric rather than a conventional shared-memory computer.

---

## Guiding Principle

> Keep VOL00 simple.
>
> Move power conversion, protection, monitoring, and distribution into VPB01.
>
> Add persistence through VOL07.
>
> Add scaling through VOL08.
>
> Build a fabric of persistent compute islands.
