# Battery rebuild: 14S2P Molicel P28A

## Spec

| | Stock | Rebuild |
|---|---|---|
| Cells | 28 × Sony VTC3 (1,600mAh, ~30A) | 28 × **Molicel P28A** (2,800mAh, 35A) |
| Layout | 14S2P | **14S2P (unchanged)** |
| Energy | ~160Wh | **~282–290Wh (~1.75×)** |
| Stiffness | Baseline | About the same: safe for the stock board |

### Rules

- **Stay at 14S.** The controller and charger expect it.
- **Stay at 2P.** More parallel cells makes the pack stiffer, which risks the MOSFETs (see [control-board.md](control-board.md)).
- **Use high-drain cells only.** Energy cells (Samsung 35E, LG MJ1, Samsung 30Q, Sony VTC6) sag under load and cause cutouts.
- **21700 cells** (for example the P42A, ~423Wh) don't fit the stock compartment and would make the pack stiffer. They would only work with a redesigned compartment.

### Cells considered

| Cell | mAh | Continuous A | 14S2P Wh | Verdict |
|---|---|---|---|---|
| Sony VTC3 (stock) | 1,600 | ~30 | 161 | Baseline |
| **Molicel P28A** | 2,800 | 35 | 282 | **Chosen** |
| Molicel P30B | 3,000 | ~36 | 302 | Good, harder to find |
| Samsung 30T | 3,000 | 35 | 302 | Good, but fakes are common |
| Samsung 30Q / Sony VTC6 | 3,000 | 15 | 302 | ❌ Too low drain |

Wh = 14 × 3.6V × 2 × cell Ah. Check datasheets from your seller.

## Cost (late 2026, USD)

| Item | Cost |
|---|---|
| 28 × P28A (+2 spares) | ~$240 (18650BatteryStore, $7.99 each) |
| Nickel strip, fish paper, Kapton, foam, wire, wrap | ~$60–80 |
| BMS | $0 if reused, $40–90 if replaced (14S, ≥40A, balancing) |
| Shop labor (optional) | ~$100–200 |

## Shop spec sheet

- 14S2P, genuine Molicel P28A, cells matched by internal resistance
- Same shape, two-half layout and connectors as the original pack
- **Spot-welded** pure nickel strip, fish paper rings, padding so the cells can't rattle
- Reuse the BMS if it passes testing: it balances and cuts off charging at ~58.8V. Otherwise fit a new 14S BMS rated ≥40A.
- Capacity test after the build (expect ~5.6Ah)

## Tips

- Shipping dead cells is restricted. Send the builder the BMS, connectors and measurements, and recycle the old cells locally.
- Expect the wheel to feel punchier than an aged pack. It's behaving like it did when new.
