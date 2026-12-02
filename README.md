# Solowheel Xtreme: Revival & Mods

Keeping the 2015 Inventist **Solowheel Xtreme** electric unicycle alive: battery rebuild, a USB-C charging conversion to replace the magnetic charge port, 3D-printed replacement pads and handle, and the first documented look at the control board.

## Background

I own a Solowheel Xtreme, and right now it's in rough shape: the handle is gone, the pads are broken, the magnetic charge port has melted (it took two chargers with it), and the battery is flat.

I loved riding this thing back in the day. I want to use the skills I've picked up over the years in electronics, CAD and 3D printing to bring it back to life, and to add some mods along the way, starting with a USB-C charge port to replace the one that melted.

## Why a repo

The Xtreme is long out of production, and the system isn't well documented beyond a few forum posts here and there. My goal is to compile that information in one place, with a source for every claim, and to document what I learn about the system as I go.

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
