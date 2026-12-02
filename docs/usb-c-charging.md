# USB-C PD charging (replaces the magnetic port)

**Why:** the stock magnetic pogo port melts under charge current (two failures on this wheel). USB-C contacts carry 5A at 20V without trouble.

> ⚠️ Never wire a USB-C jack straight to a 58V charger. 58V is above USB-C's 48V maximum and will destroy any phone or laptop cable plugged into it. USB-C stays at 20V on its side, and the boost module produces the pack voltage.

## Design

```
Sealed USB-C port ─► PD trigger (fixed 20V) ─► 3A fuse ─► CC/CV boost (58.4V, ~1.5A) ─► ideal diode ─► white 2-pin plug (C+/C−) ─► stock BMS/charge input
```

| Part | Requirement |
|---|---|
| USB-C port | Panel mount with an O-ring, or a gasketed pocket in the printed top pad |
| PD trigger | CH224K or IP2721, fixed at 20V |
| Boost module | CC/CV, output rated ≥80V, set to **58.4V** (just under 58.8V for margin), current ~1.5A (~90W) |
| Protection | Inline 3A fuse on the input; ideal diode or Schottky diode on the output to stop the pack draining back through the module |
| Thermal | Thermal cutoff on the boost module (~8W of heat inside a sealed shell) |
| Connector | Matches the stock white 2-pin plug, so the conversion is plug-in and reversible |
| Weather cover | TPU flap or tethered plug in the same spot as the original rubber flap |
| Charger | Any 100W USB-C PD charger plus a 5A cable |

Charge time: ~3.5h for a 282Wh pack at ~90W.

## TODO

- [ ] Confirm the stock charge voltage from a charger label
- [ ] Identify the 2-pin connector type and pin pitch
- [ ] Choose specific modules, write a BOM and draw a schematic
- [ ] Bench test: voltage accuracy, current limit and temperature over a full charge
