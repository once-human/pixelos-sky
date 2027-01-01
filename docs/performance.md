# performance

benchmarks on a redmi 12 5g, newest build on top.

## overview

| build | geekbench 7 single | geekbench 7 multi | antutu 12 |
|---|---|---|---|
| pixelos 17, 2026-12 update | **760** | **2054** | **668,101** |
| pixelos 17, 2026-10 | **810** | **2093** | **685,217** |

## pixelos 17, 2026-12 update

build `17.0-20261231-2036`, linux 6.6.166

| antutu 12 | score | vs 2026-10 |
|---|---|---|
| cpu | 265,069 | -10% |
| gpu (lite) | 34,529 | +1% |
| mem | 200,114 | +17% |
| ux | 168,389 | -9% |
| **total** | **668,101** | **-2.5%** |

geekbench 7.1.0, antutu v12.0.5, on a fresh install. a second geekbench run gave 765 / 2088. battery stayed at 35 c or below. no numbers for the november and first december builds.

## pixelos 17, 2026-10

build `17.0-20260930-1940`

| antutu 12 | score |
|---|---|
| cpu | 294,915 |
| gpu | 34,183 |
| mem | 170,488 |
| ux | 185,631 |
| **total** | **685,217** |

geekbench 7.1.0, antutu v12.0.1. the antutu gpu test ran in its lite mode, so that number isn't comparable with full gpu runs.

<p align="center">
  <img src="../screenshots/17/7-geekbench.png" width="260">
  <img src="../screenshots/17/8-antutu.png" width="260">
</p>
