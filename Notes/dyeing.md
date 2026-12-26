# Dyeing the keycaps

Notes written 2026-12-25.

## What is being dyed

The white PBT KLP Lamé caps from Typeractive
(https://typeractive.xyz/products/klp-lame-sculpted-keycaps).
PBT is polyester, so the dye line is **Jacquard iDye Poly** (disperse dye, near-boiling bath).
Acid dye does not take on PBT.

## What was bought before

The only record is a plan note from 2026-09-12, so treat this as partly uncertain.

| Item | Status in the record | Certainty |
|---|---|---|
| Jacquard Acid Dye + white vinegar | Bought | Purchase recorded; colours were never recorded. Useless on PBT. |
| Jacquard iDye Poly 449 Red (powder + intensifier) | Ordered, awaiting delivery | No record that it arrived or was used. |
| Jacquard iDye Poly 451 Blue (powder + intensifier) | Ordered, awaiting delivery | No record that it arrived or was used. |

## Brand colour targets (Doro Mind)

From `core/design/tokens/src/tokens.css` in the doro repo. The tokens are OKLCH; the hex
values are conversions.

| Swatch | Token | OKLCH | Hex | Role | Chosen |
|---|---|---|---|---|---|
| ![ochre-600 swatch](swatches/ochre-600.svg) | `--ochre-600` | `oklch(0.670 0.145 55)` | `#d87a2e` | Orange (highlight) | |
| ![ochre-500 swatch](swatches/ochre-500.svg) | `--ochre-500` | `oklch(0.740 0.150 65)` | `#ea942f` | Lighter orange | **Yes, first attempt** |
| ![forest-800 swatch](swatches/forest-800.svg) | `--forest-800` | `oklch(0.325 0.070 165)` | `#003f2b` | Green (primary) | |
| ![forest-600 swatch](swatches/forest-600.svg) | `--forest-600` | `oklch(0.500 0.110 165)` | `#007653` | Mid green (success) | **Yes, first attempt** |

The swatches show the brand target colour, not the dyed result. The dyed caps will differ
until the mixes are tested.

There is no token named "orange"; ochre is the brand warm colour.

## Decision (2026-12-25)

Try the lighter orange (`--ochre-500`, `#ea942f`) and the mid green (`--forest-600`,
`#007653`) first. The other two targets stay in these notes as later options.

## Mix table (Jacquard iDye Poly)

No single shade matches either main colour. Ratios are by powder weight.

| Target | Mix | Notes |
|---|---|---|
| `--ochre-600` `#d87a2e` | 4 parts 448 Orange : 1 part 453 Brown | Brown mutes the orange toward ochre. Start at 5:1 if unsure; brown cannot be taken back out. |
| `--forest-800` `#003f2b` | 4 parts 452 Green : 1 part 454 Black | Dye long for depth. If it reads too yellow-green, add a pinch of 451 Blue. |
| **`--ochre-500` `#ea942f` (chosen)** | 2 parts 448 Orange : 1 part 455 Golden Yellow | Chosen for the first attempt. |
| **`--forest-600` `#007653` (chosen)** | 452 Green alone, pulled at medium depth | Chosen for the first attempt. Add a pinch of 451 Blue if it looks too warm. |

## Shopping list

One 14 g (0.49 oz) packet each, the size that includes the Color Intensifier.
About a quarter packet goes into one mug bath, so one packet of each should be enough.

### Buy for this attempt

Only what the two chosen colours need.

1. 448 Orange
2. 455 Golden Yellow
3. 452 Green

The optional pinch of 451 Blue comes from the packet already ordered, if it arrived.

### Full list (all four targets)

1. 448 Orange
2. 453 Brown
3. 452 Green
4. 454 Black
5. 455 Golden Yellow (optional, only for the lighter orange)

## Verified versus estimated

Verified against Jacquard's iDye Poly product page on 2026-12-25:

- Shade names and numbers: 448 Orange, 449 Red, 451 Blue, 452 Green, 453 Brown, 454 Black,
  455 Golden Yellow.
- The 14 g (0.49 oz) packet is the size listed as including the Color Intensifier.
- The line is listed as suitable for polyester and plastics.

Estimates, not verified:

- Every mix ratio. Jacquard publishes no hex values for these dyes and no swatch data was
  found, so the ratios come from general colour-mixing reasoning.
- How each shade lands on PBT, which shifts with bath time and temperature.
- The two forest hex values, which are sRGB-clipped (the OKLCH colours sit slightly outside sRGB).
- Prices and stock were not checked.

## Test first

Test each mix on a spare cap before committing a batch. Pull it at 10, 20 and 30 minutes
to see the depth. Wet caps look darker than dry ones, so stop one shade light.

## Sources

- Jacquard iDye Poly product page: https://www.jacquardproducts.com/idye-poly
- Dharma Trading iDye listing: https://www.dharmatrading.com/products/jacquard-idye
