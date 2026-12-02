# Solowheel Xtreme: Revival & Mods

Keeping the 2015 Inventist **Solowheel Xtreme** electric unicycle alive: battery rebuild, a USB-C charging conversion to replace the magnetic charge port, 3D-printed replacement pads and handle, and the first documented look at the control board.

The Xtreme is long out of production. The only public information is scattered across forum posts from 2015 to 2019. This repo collects it in one place, with a source for every claim, and adds new work as it's done.

> ⚠️ **Safety:** this project involves a 14S lithium-ion pack (up to ~58V), high-current electronics, and a self-balancing vehicle that throws you if it cuts out. Faults can cause fire, injury or death. Everything here is provided as-is, with no warranty. You are responsible for your own build. See [docs/safety.md](docs/safety.md).

## Status

| Area | Status |
|---|---|
| [Specs](docs/specs.md) (sourced; verified vs. unverified marked) | ✅ First pass |
| [Teardown](docs/teardown.md) | 🟡 Top pad and side shells documented; compartments pending |
| [Control board](docs/control-board.md) | ⏳ No public photos exist yet |
| [Battery rebuild](docs/battery-rebuild.md), 14S2P Molicel P28A | 🟡 Spec written; not built |
| [USB-C PD charging](docs/usb-c-charging.md) | 🟡 Design drafted; not built |
| [CAD: top pad and handle, leg pads](cad/) | ⏳ Waiting on scans and measurements |

## Quick facts

| | |
|---|---|
| Battery | 160Wh, Sony VTC3 18650, 14S2P (series count verified, parallel count inferred) |
| Motor | 1,800W brushless hub |
| Wheel | 18", 45 psi |
| Top speed | ~10 mph (16 km/h) |
| Weight | 26 lb (12 kg) |
| Max rider | 250 lb (115 kg) |
| Charge port | Magnetic, under a rubber weather flap in the top pad |

Details and sources: [docs/specs.md](docs/specs.md).

## Contributing

Own an Xtreme? Photos of the control board, BMS, pack or charger label are the most useful thing you can add. Open an issue or a pull request. Only submit photos you took yourself.

## License

[CC BY-SA 4.0](LICENSE) for all docs, photos and CAD files. Forum material is linked and credited, not copied. See [docs/references.md](docs/references.md).

Not affiliated with Inventist or Solowheel.
