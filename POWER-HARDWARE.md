# VPB01 Example BOM

## Assumption

VPB01 distributes power through PCB terminal blocks to one or more Volatco compute islands.

Prototype input target:

```text
12 V DC input
3.3 V output rail
1.8 V output rail
per-island terminal outputs
```

## Terminal Block Strategy

Use screw or push-in PCB terminal blocks for power input and island outputs.

Recommended pitch:

```text
5.08 mm
```

Phoenix Contact COMBICON-style terminal blocks are a good reference family; 5.08 mm pitch variants are commonly used for PCB power wiring, and some are rated around 12 A depending on model and conductor size.

## Example BOM

| Qty | Block                       | Example Part                               | Notes                                |
| --: | --------------------------- | ------------------------------------------ | ------------------------------------ |
|   1 | 12 V input terminal         | Phoenix Contact 2-pin 5.08 mm              | Main DC input                        |
| 2–8 | Island output terminals     | Phoenix Contact 2–4 pin 5.08 mm            | One output per compute island        |
|   1 | Input fuse / PPTC           | Littelfuse PolySwitch                      | Resettable over-current protection   |
|   1 | Reverse-polarity protection | P-channel MOSFET or ideal-diode controller | Protects against wiring mistakes     |
|   1 | 5 V buck regulator          | TPS54331                                   | 3 A buck from 12 V input             |
|   1 | 3.3 V buck regulator        | TPS54331 or smaller buck                   | FeRAM, Flash, I/O                    |
|   1 | 1.8 V regulator             | Buck or LDO                                | GA144A12 / logic rail if required    |
| 2–8 | Current monitors            | INA219                                     | Per-island voltage/current telemetry |
| 2–8 | Shunt resistors             | 0.05–0.1 ohm, 1%                           | Current measurement                  |
|   1 | Reset supervisor            | TPS3839 / STM811                           | Clean global reset                   |
|   1 | Power-good logic            | Comparator or supervisor IC                | Rail-valid indication                |
|   1 | Debug header                | 2x3 2.54 mm                                | Telemetry / programming              |
| 2–4 | Bulk capacitors             | 100–470 uF                                 | Input and rail storage               |
| 10+ | Ceramic capacitors          | 100 nF, 1 uF, 10 uF                        | Local decoupling                     |
| 2–8 | Ferrite beads               | Power filtering                            | Optional per-island filtering        |
| 2–8 | Status LEDs                 | LED + resistor                             | Rail / island indicators             |
|   1 | PCB                         | 2–4 layer                                  | 4-layer preferred                    |

The TPS54331 is a 3 A, 28 V-input step-down converter, making it a reasonable prototype buck regulator for 12 V-derived rails.

The INA219 is suitable for per-rail or per-island telemetry because it measures shunt voltage, bus voltage, current, and power over I2C/SMBus.

## Output Terminal Example

For each compute island:

```text
+----------------------+
| VPB01 Output Block   |
+----------------------+
| 3.3 V                |
| GND                  |
| 1.8 V                |
| GND                  |
+----------------------+
```

Optional expanded output:

```text
+----------------------+
| Island Power Output  |
+----------------------+
| 5 V                  |
| GND                  |
| 3.3 V                |
| GND                  |
| 1.8 V                |
| GND                  |
| RESET                |
| PGOOD                |
+----------------------+
```

## Power Path

```text
12 V terminal input
        |
     fuse / PPTC
        |
 reverse protection
        |
   bulk capacitor
        |
   buck regulators
        |
 current monitors
        |
 output terminal blocks
        |
 compute islands
```

## Per-Island Output Stage

```text
3.3 V rail ---- shunt ---- terminal block ---- compute island
                    |
                 INA219

1.8 V rail ---- shunt ---- terminal block ---- compute island
                    |
                 INA219
```

## Sizing Rule

For early prototypes, overbuild the power board:

```text
Input:        12 V @ 2–5 A
3.3 V rail:   1–3 A available
1.8 V rail:   1–3 A available
Per island:   250–500 mA design allocation
```

Actual current should be measured during workload tests.

## Notes

* Use terminal blocks for power, not high-speed SerDes.
* Keep high-speed links on micro-coax, twinax, FPC, or controlled-impedance connectors.
* Use wide pours for 3.3 V, 1.8 V, and ground.
* Place current shunts before each island output.
* Add test points before and after each shunt.
* Label terminal polarity clearly on silkscreen.
* Use keyed or separated terminals to reduce wiring mistakes.
