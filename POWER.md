# VPB01 — Volatco Power Board

## Overview

VPB01 is a dedicated power, protection, measurement, and distribution board for Volatco persistent compute fabrics.

Rather than placing significant power conversion circuitry on every compute island, VPB01 centralizes:

* Power input
* Voltage conversion
* Current measurement
* Rail sequencing
* Protection
* Reset distribution

This keeps compute islands compact, low-noise, and focused on computation.

## Design Goals

* Support multiple compute islands
* Provide stable low-noise rails
* Enable accurate power profiling
* Support future expansion
* Simplify debugging and validation
* Improve fault isolation

## System Architecture

```text
+----------------------+
| VPB01                |
|                      |
| Input Power          |
| Buck Converters      |
| Protection           |
| Monitoring           |
| Sequencing           |
+----------+-----------+
           |
           |
           +-------------------+
           |                   |
           |                   |
+----------v------+   +--------v---------+
| Compute Island  |   | Compute Island   |
|                 |   |                  |
| GA144A12        |   | GA144A12         |
| FeRAM           |   | FeRAM            |
| Flash           |   | Flash            |
| SerDes          |   | SerDes           |
+-----------------+   +------------------+
```

## Input Power

Supported input options:

| Input    | Notes                   |
| -------- | ----------------------- |
| 5 V DC   | Small systems           |
| 12 V DC  | Preferred               |
| USB-C PD | Optional future support |

Recommended prototype input:

```text
12 V @ 2–5 A
```

This provides sufficient margin for multiple compute islands and future expansion.

## Generated Rails

| Rail                   | Purpose                                |
| ---------------------- | -------------------------------------- |
| 5 V                    | Distribution and auxiliary peripherals |
| 3.3 V                  | FeRAM, Flash, Debug, I/O               |
| 1.8 V                  | Logic and compute nodes                |
| Optional 1.2 V         | Future high-speed logic                |
| Optional isolated rail | Experimental interfaces                |

## Power Topology

```text
12 V Input
     |
     +-------------------+
     | Protection        |
     +-------------------+
               |
       +---------------+
       | 5 V Buck      |
       +---------------+
               |
       +---------------+
       | 3.3 V Buck    |
       +---------------+
               |
       +---------------+
       | 1.8 V Rail    |
       +---------------+
               |
      Compute Islands
```

## Protection Features

Recommended:

* Reverse polarity protection
* Input fuse or eFuse
* Over-current protection
* Over-voltage protection
* Thermal protection
* Soft-start capability

## Monitoring Features

Per-rail monitoring:

* Voltage measurement
* Current measurement
* Power estimation

Per-island monitoring:

* Compute island current
* Compute island power
* Startup current profiling
* Sleep-state measurement

Useful for:

* Energy characterization
* POPS-per-watt studies
* Thermal analysis
* Reliability testing

## Sequencing and Reset

VPB01 should control:

* Rail startup order
* Rail shutdown order
* Brownout detection
* System-wide reset

Suggested startup sequence:

```text
3.3 V
  ↓
1.8 V
  ↓
Reset Release
  ↓
Boot
```

## Bulk Storage and Filtering

Recommended:

* 47–220 µF bulk capacitance per rail
* 100 nF local decoupling
* 1 µF local decoupling
* Ferrite beads on noisy domains

Goal:

* Stable rails
* Reduced switching noise
* Better SerDes integrity

## Mechanical Philosophy

Keep compute boards small.

```text
Compute Board:
  Compute
  Memory
  SerDes

Power Board:
  Conversion
  Protection
  Measurement
  Distribution
```

This separation allows compute boards to evolve independently of power infrastructure.

## Future Expansion

Potential VPB01 features:

* Battery support
* Solar input
* Supercapacitor backup
* Distributed power telemetry
* Hot-swappable compute islands
* Redundant power feeds

## Relationship to Volatco

```text
VOL01
  ↓
Single-board computing

TB001
  ↓
Higher-current experimental infrastructure

VPB01
  ↓
Persistent compute fabric power infrastructure
```

## Summary

VPB01 provides the electrical foundation for a Volatco persistent compute fabric.

It enables:

* Reliable power delivery
* Distributed compute islands
* Persistent FeRAM-backed state
* Power-aware experimentation
* Scalable system growth

### Guiding Principle

> Compute boards perform computation.
>
> VPB01 delivers, protects, measures, and distributes power.
