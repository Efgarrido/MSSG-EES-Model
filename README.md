<h1 align="center">
EES Models of a Conventional and a Modified Molten Salt Steam Generator (MSSG) for Solar Tower Plants: Design and Part-Load Operation
</h1>

## Overview

This repository contains the **Engineering Equation Solver (EES)** models used for the numerical analyses of the manuscript:

**Optimized Configuration of Molten Salt Steam Generator for Achieving Advanced Steam Conditions in Solar Tower Plants: Design, Cost and Part-Load Trade-offs**

The models are provided as supplementary material to support transparency and reproducibility. Each file is plain EES code that can be pasted into a blank EES Equations window and solved; no external data files are required.

## Repository Structure

| File | Description |
|------|-------------|
| **APPENDIX A1** | Case A (conventional MSSG: SH and RH in parallel, EV, PH; RH attemperation). Design point of the complete 100 MWe regenerative reheat Rankine cycle and sizing (UA) of each exchanger by the effectiveness–NTU method. |
| **APPENDIX A2** | Case B (modified MSSG with primary superheater SH1 placed after the RH in the RH salt branch, and secondary superheater SH2). Design point of the same cycle and sizing of each exchanger. |
| **APPENDIX A3** | Case A at part load (constant pressure). Fixed UA from A1 corrected with the flow; control of main steam temperature with the salt split and of reheat temperature with spray attemperation. |
| **APPENDIX A4** | Case B at part load (constant pressure). Fixed UA from A2 corrected with the flow; control of reheat temperature with the salt split and of main steam temperature with a salt bypass of the SH1 (returned to the EV inlet). |

Each file contains a header with the configuration, design criteria, method, instructions (HOW TO REPRODUCE) and a block of EXPECTED RESULTS for verification.

## Software Requirements

- Engineering Equation Solver (EES), SI unit system (K, Pa, kJ, kg)
- Water and steam properties: `Steam_IAPWS` (EES built-in)
- Solar salt properties: `Salt(60NaNO3_40KNO3)` (EES built-in)

## How to Run

1. Open EES and a blank Equations window.
2. Paste the content of the selected file and run **Calculate > Solve**.
3. Compare the Solution window with the EXPECTED RESULTS block at the end of the file.
4. Part-load files (APPENDIX A3 and APPENDIX A4): after solving the design point (X_load = 1), use **Calculate > Update Guesses**, put the line `X_load = 1` between braces and sweep `X_load` in a Parametric Table (Solve Table with "Update guess values" checked). APPENDIX A4 requires a two-step start-up described in its header (`Modo_cal = 1`, then `Modo_cal = 0`).

## Design Conditions

| Parameter | Value |
|-----------|------:|
| Net electrical output | 100 MW |
| Main steam | 16.7 MPa / 538 °C |
| Reheat | 2.5 MPa / 538 °C |
| Hot salt temperature | 565.55 °C |
| Cold salt temperature (both cases) | 296.1 °C |
| Heat transfer fluid | Solar salt (60 wt.% NaNO₃ / 40 wt.% KNO₃) |

## Methods

- Complete mass and energy balances of the regenerative reheat Rankine cycle (closed HP, LP2 and LP1 heaters, deaerator, flash tank, drain cooler).
- Drum evaporator with forced circulation and PH recirculation (water to the PH ≥ 245 °C); pump works included in the balance.
- Design: effectiveness–NTU method in counterflow with mean salt properties per exchanger; EV with isothermal water side.
- Part load: constant pressure with throttling at the turbine control valves, linear Stodola, constant turbine efficiency, UA corrected with the flow (h ∝ ṁ^0.8), Q = UA·LMTD.
- Results: thermal efficiency, heat rate, salt mass flow, UA per exchanger, approach temperatures (EV pinch) and minimum load.

## Citation

If these models contribute to your research, please cite:

Garrido-Fayad, E. A., Rodrigo, P. M., Salgado-Tránsito, I. *Optimized Configuration of Molten Salt Steam Generator for Achieving Advanced Steam Conditions in Solar Tower Plants: Design, Cost and Part-Load Trade-offs*. Submitted to **Sustainable Energy Technologies and Assessments**.

## Authors

**Enrique A. Garrido-Fayad** (corresponding author), Faculty of Engineering, Universidad Autónoma de Aguascalientes, Aguascalientes, Ags., Mexico
P. M. Rodrigo
I. Salgado-Tránsito

## License

This repository is distributed under the BSD 3-Clause License (see `LICENSE`).
