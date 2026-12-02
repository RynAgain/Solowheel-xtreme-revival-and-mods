# Control board

No clear public photos of the Xtreme's control board exist. As of 2026 the only glimpse is a blurry corner of one photo in [forum 13393](https://forum.electricunicycle.org/topic/13393-how-to-remove-pedalscranks-access-motor-on-solowheel-xtreme/): a green shrink-wrapped pack, a likely inline fuse on the red lead, and a board below it.

The Xtreme has no FCC filing with internal photos. Only the later Glide 2 and Glide 3 are filed (grantee code 2ALPV), which suggests the Xtreme used a pre-certified Bluetooth module.

## To document (TODO)

- [ ] Both sides of the board, straight on, with a ruler in frame
- [ ] MOSFET part numbers (current headroom)
- [ ] Bulk capacitor voltage rating (should be ≥63V)
- [ ] MCU and Bluetooth module markings
- [ ] BMS model, wiring and current rating
- [ ] Fuse rating
- [ ] Every connector, photographed before unplugging
- [ ] Any heat damage near the charge input

## Notes

- **Don't make the pack much "stiffer"** (lower internal resistance, for example by going from 2P to 3P). A stiffer pack lets current spike past what the MOSFETs were sized for. A moderator raised this in [forum 28917](https://forum.electricunicycle.org/topic/28917-solowheel-xtreme-battery-upgrade/). A 14S2P pack of P28A cells has about the stock pack's stiffness.
- **The vibration alarm is protection,** not a fault to bypass.
- **No firmware mods.** Replacing the balance firmware on a unicycle is a safety risk, and no one has ported open firmware to this board.
