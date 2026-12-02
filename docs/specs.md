# Specs

Each figure is marked **Verified** (a published source confirms it), **Inferred** (calculated from sources), or **Unverified** (needs a measurement from a real wheel).

| Spec | Value | Status | Source |
|---|---|---|---|
| Pack energy | 160Wh | Verified | Printed on the pedal ([forum 1442](https://forum.electricunicycle.org/topic/1442-airplane-travel-with-solowheel/)); [Alien Rides spec sheet](https://alienrides.com/products/solowheel-xtreme-electric-unicycle) |
| Cells | Sony VTC3 ("VC3") 18650, 1,600mAh | Verified | Alien Rides; [forum 665](https://forum.electricunicycle.org/topic/665-solowheel-classic-revision-history-and-specs/) |
| Series count | 14S | Verified | A dead pack read 20.45V at 1.46V per cell ([forum 13522](https://forum.electricunicycle.org/topic/13522-solowheel-xtreme-repaired/)) |
| Parallel count | 2P (28 cells) | Inferred | 160Wh ÷ ~50V ≈ 3.2Ah = 2 × 1,600mAh. Each half took 2,720mAh on recharge (13522). |
| Pack layout | Two halves wired in series | Inferred | 13522 ("the two halves"); likely one block per side compartment. Cells per half unconfirmed. |
| Nominal voltage | 50.4–51.8V | Inferred | 14 × 3.6–3.7V. Inventist rated its VC3 Classic pack at 51.8V (forum 665). |
| Charge voltage | ~58–58.8V | **Unverified** | The Solowheel Classic S300 with VC3 cells used a "58V 2A" charger (forum 665). Read the label on an Xtreme charger to confirm. |
| Charge time | ~2h | Verified | 2015 Inventist manual; Alien Rides |
| Charger current | ~1.5–2A | Inferred | 160Wh in ~2h. The "4A" on Alien Rides doesn't fit that. |
| BMS | Present, balancing | Inferred | The stock charger "balanced the pack" after a repair (13522) |
| Motor | 1,800W brushless DC, regenerative braking | Verified | Alien Rides |
| Top speed | ~10 mph (16 km/h) | Verified | Alien Rides |
| Tire | 18", Kenda, 45 psi | Verified | Manual; photos in [forum 13393](https://forum.electricunicycle.org/topic/13393-how-to-remove-pedalscranks-access-motor-on-solowheel-xtreme/) |
| Weight | 26 lb (12 kg) | Verified | Alien Rides |
| Max rider | 250 lb (115 kg) | Verified | Alien Rides |
| Battery display | 6 blue bars; taillight blinks and the wheel shakes at low battery | Verified | Manual |
| Charge port | Magnetic pogo connector under a rubber flap; C+/C− lead to a small white 2-pin plug | Verified | Owner; [forum 801](https://forum.electricunicycle.org/topic/801-solowheel-xtreme-partial-take-down-disassembly/) photo 4 |
| App | "Solowheel Xtreme" Android app v1.8 (battery and speed over Bluetooth) | Verified to exist | APK mirrors. Not tested. |

## Known failure modes

| Failure | Notes | Source |
|---|---|---|
| Magnetic charge port melts | Pogo contacts heat up under charge current. Two chargers melted on this project's wheel. | Owner |
| Pack over-discharged (bricked) | Recover per half on a hobby charger at low current, or re-cell | 13522 |
| Crank arm snaps at the axle | Cuts the motor cable that runs through it. No spare parts available. | 13393 |
| Vibration under load | Alarm for overheating, overcurrent or low voltage (often one weak cell) | [forum 5532](https://forum.electricunicycle.org/topic/5532-xtreme-vibrates-when-stressed/) |
| Full power right after reassembly | A connector pinched the control board. Reroute it, then recalibrate level. | 13522 |
