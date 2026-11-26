# General CFD projects

Laboratory exercises from the Computational Fluid Dynamics course at the Warsaw University of Technology (Faculty of Power and Aeronautical Engineering), solved in **Ansys Workbench / Fluent 2026 R1**.

| Lab | Topic | Instructions | Main result |
|---|---|---|---|
| [Lab 2](Lab2_Backward_Facing_Step) | Laminar flow over a backward-facing step (Re = 230): 2 meshes × 2 convection schemes | [CCFD manual](https://ccfd.github.io/courses/momp_lab02_EN.html) | Reattachment length ranges from 0.063 m to 0.113 m depending on the numerics (experiment 0.098 m) |
| [Lab 3](Lab3_Stepped_Pipe_k-epsilon) | Turbulent flow through a sudden pipe expansion with the k-ε model (Re = 200 000) | [CCFD manual](https://ccfd.github.io/courses/momp_lab03_EN.html) | The inlet turbulence matters more than the wall resolution: Fluent's default k and ε shorten the recirculation zone by about a third |
| [Lab 5](Lab5_Converging_Diverging_Nozzle) | Compressible flow in a converging–diverging nozzle: density- vs pressure-based solver, dynamic mesh adaptation | [CCFD manual](https://ccfd.github.io/courses/momp_lab05_EN.html) | Choked nozzle (ṁ ∝ p₀), normal shock at x ≈ 0.053–0.06 m, sharpest on the adapted mesh |

Each folder contains:

- the **report** (PDF);
- `figures/` – the Fluent pictures and plots used in the report;
- `data/` – the exported Fluent XY data (`.xy` files) used for the comparisons.

The lab instructions, the meshes and the experimental reference data come from the CCFD course pages: https://ccfd.github.io/courses/ (they are not copied here).
