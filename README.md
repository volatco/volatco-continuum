# Volatco Persistent Compute Fabric

Volatco Continuum is not a Beowulf cluster. It is a persistent compute fabric composed of asynchronous compute islands with local non-volatile state and serial interconnects.

_Tagline_

> A persistent computing fabric built from asynchronous compute islands.

## Overview

Volatco [explores](HARDWARE.md) a distributed computing architecture built from many low-power asynchronous compute nodes, persistent memory, and serial interconnects. The [design](/DESIGN-INTERSECTION.md) goal is not maximum FLOPS. The [goal](/COST.md) is [persistent](/SALES.md) computation: systems that continue operating, retain state, and recover instantly from interruption.

## Organization

![image](/image.png)

```
volatco-continuum/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── vol07.md
│   ├── vol08.md
│   ├── vpb01.md
│   └── pops.md
├── hardware/
├── firmware/
├── forth/
└── simulations/
```
## Core Idea

Traditional computing systems separate:

* Computation
* Communication
* Persistence

Volatco integrates all three:

```text
Compute + Communicate + Remember
```

Each compute island contains:

* GA144A12 processors
* Local FeRAM
* Local Flash
* High-speed serial links

State is distributed throughout the machine rather than centralized.

## Architecture

```text
      +----------------+
      | Compute Island |
      +----------------+
              |
            SerDes
              |
      +----------------+
      | Compute Island |
      +----------------+
              |
            SerDes
              |
      +----------------+
      | Compute Island |
      +----------------+
```

Each island:

```text
+----------------------+
|  GA144A12 Cluster    |
+----------------------+
           |
    +-------------+
    | QSPI FeRAM  |
    +-------------+
           |
    +-------------+
    | SPI Flash   |
    +-------------+
           |
         SerDes
```

## Why FeRAM

FeRAM is used as persistent local state rather than bulk storage.

Benefits:

* Non-volatile
* Extremely high endurance
* Low write energy
* Fast writes
* Instant recovery after power loss

Potential uses:

* Persistent Forth dictionaries
* Message queues
* Checkpointing
* Routing tables
* Event logs
* Distributed state machines

## Primitive Operations, Not FLOPS

Volatco focuses on primitive operations rather than floating-point throughput.

**FLOPS**

* Measure floating-point arithmetic.

**POPS (Primitive Operations Per Second)**

* Measure fundamental computational work.

A Volatco system is designed to maximize useful work per watt and per node rather than arithmetic throughput alone.

## Compute Islands

A compute island consists of a small cluster of processors with local persistent memory.

```text
16-64 Processors
        +
    Local FeRAM
        +
      SerDes
```

Advantages:

* Locality
* Fault isolation
* Scalability
* Persistence
* Low energy operation

## Interconnect

Possible interconnect options:

* PCB differential pairs
* Twinax
* Micro-coax
* Backplane links

Micro-coax is particularly attractive because it enables modular compute bricks connected over short or medium distances while maintaining signal integrity.

## Example BOM

| Qty | Component                |
| --- | ------------------------ |
| 1-4 | GA144A12                 |
| 1   | 16 Mbit QSPI FeRAM       |
| 1   | 32 MB QSPI Flash         |
| 1   | Power regulation         |
| 1   | Reset supervisor         |
| 1   | Debug/programming header |
| N   | SerDes connectors        |

## Long-Term Vision

A Volatco machine behaves less like a conventional computer and more like a persistent computational fabric.

Properties:

* Distributed
* Asynchronous
* Low power
* Fault tolerant
* Persistent by design

Instead of rebooting and restoring state:

```text
Compute
Persist
Resume
```

Persistence becomes a hardware capability rather than a software service.
