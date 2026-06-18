# Hardware

Power hardware is found [here](/POWER-HARDWARE.md).

## Compute Island Circuit

```text
Power In
  |
  +-- 3.3 V rail ----------------+
  |                              |
  |                         QSPI FeRAM
  |                         QSPI Flash
  |                         Level Shifters
  |
  +-- 1.8 V rail, if needed -----+
                                 |
                            GA144A12 cluster
                                 |
                            SerDes / links
```

## Memory Bus

```text
GA144A12 / control node
        |
        +-- SCLK
        +-- MOSI / IO0
        +-- MISO / IO1
        +-- IO2
        +-- IO3
        +-- CS_FRAM
        +-- CS_FLASH
        |
   +-----------+     +-----------+
   | QSPI FRAM |     | QSPI NOR  |
   +-----------+     +-----------+
```

Use FeRAM for persistent state.
Use NOR flash for firmware, boot images, and larger static data.

## Recommended BOM

| Block             | Part                                 | Purpose                           |
| ----------------- | ------------------------------------ | --------------------------------- |
| Compute           | GA144A12                             | Asynchronous primitive operations |
| Persistent memory | CY15B116QI / CY15V116QI              | 16 Mbit QSPI FeRAM                |
| Program storage   | W25Q256JV                            | 256 Mbit QSPI NOR flash           |
| 3.3 V rail        | TPS7A02-33                           | Low-power peripheral rail         |
| 1.8 V rail        | TPS7A02-18                           | Logic rail if required            |
| Level shifting    | TXU0304 / SN74AXC4T245               | Voltage-domain translation        |
| Reset             | TPS3839 / STM811                     | Clean startup/reset               |
| Debug             | 2x3 header / Tag-Connect             | Programming and serial debug      |
| Interconnect      | micro-coax / twinax / board-to-board | SerDes fabric                     |
| Decoupling        | 100 nF + 1 uF per IC                 | Local transient support           |
| Bulk capacitance  | 10–47 uF per rail                    | Island-level stability            |

## Power Requirements

Design each island around three modes:

| Mode          | Description                                    |
| ------------- | ---------------------------------------------- |
| Sleep         | FeRAM retains state; processors halted or idle |
| Active local  | GA144A12 cluster computes using local state    |
| Active fabric | Local compute plus SerDes communication        |

First-pass rails:

| Rail               | Use                                          |
| ------------------ | -------------------------------------------- |
| 3.3 V              | FeRAM, flash, connectors, debug              |
| 1.8 V              | GA144A12 or level-shifted logic, if required |
| Optional 5 V input | USB-C or external supply input               |

## Power Budget Template

```text
P_total =
  P_GA144_cluster
+ P_FRAM_active
+ P_FLASH_active
+ P_SERDES
+ P_LEVEL_SHIFTING
+ P_REGULATOR_LOSS
```

Use a conservative prototype budget:

| Block            |                                         Budget |
| ---------------- | ---------------------------------------------: |
| GA144A12 cluster |                                TBD by workload |
| QSPI FeRAM       |            low mW active, uW-class idle target |
| QSPI flash       | low mW active, uW-class deep power-down target |
| Level shifters   |                 uW–mW depending on toggle rate |
| Regulators       |                  sized for 100–200 mA per rail |
| SerDes links     |           TBD by link speed and physical layer |

## Layout Rules

* Use a 4-layer PCB.
* Put decoupling capacitors next to every power pin.
* Keep QSPI traces short and length-reasonable.
* Route SerDes as controlled-impedance links.
* Avoid long unterminated clock or reset traces.
* Give FeRAM and flash separate chip-selects.
* Add test points for rails, reset, clock, and QSPI.
* Keep persistent memory close to the controlling node.

## Architectural Rule

Do not centralize memory.

Preferred structure:

```text
[Compute Island] -- SerDes -- [Compute Island]
       |                           |
   Local FeRAM                 Local FeRAM
```

Each island owns its own state, queues, routing tables, and checkpoints.

## Design Goal

The hardware should make persistence cheap:

```text
Compute locally.
Commit important state to FeRAM.
Communicate only what must leave the island.
Resume instantly after interruption.
```
