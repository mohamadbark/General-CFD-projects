# Lab 5 – Compressible flow in a converging–diverging nozzle

Axisymmetric turbulent (k-ω SST) air flow through a de Laval nozzle with an outlet pressure of 0.7369 atm. Two inlet total pressures, two solvers and dynamic mesh adaptation were compared. Converged when the inlet–outlet mass imbalance stays at about 10⁻⁶ kg/s.

Lab instructions (CCFD): [Lab 5 manual](https://ccfd.github.io/courses/momp_lab05_EN.html)

Report: [Lab5_Converging_Diverging_Nozzle_Report.pdf](Lab5_Converging_Diverging_Nozzle_Report.pdf)

## Cases

| Case | Solver | Inlet p₀ | Iterations | Final imbalance [kg/s] | Mass flow [kg/s] | Max Mach |
|---|---|---|---|---|---|---|
| 1 | density-based | 0.9 atm | 629 | 1.2 × 10⁻⁶ | 4.2133 | 1.05 |
| 2 | density-based | 1.1 atm | ≈ 590 | 1.1 × 10⁻⁶ | 5.1614 | 1.39 |
| 3 | pressure-based (Coupled) | 0.9 atm | ≈ 420 | −1.9 × 10⁻⁶ | 4.2051 | 0.96 |
| 4 | pressure-based (Coupled) | 1.1 atm | ≈ 945 | −5.9 × 10⁻⁷ | 5.2550 | 1.29 |
| 5 | density-based + mesh adaptation (48,702 cells) | 1.1 atm | 8,498 | 1.56 × 10⁻⁷ | 5.1852 | 1.31 |

- The nozzle is choked: the mass flow ratio between 1.1 and 0.9 atm is 1.225, equal to the pressure ratio 1.222.
- At 1.1 atm a normal shock stands in the diverging part. The density-based solver captures it sharply; the pressure-based solver smears it. On the adapted mesh it jumps 16.1 kPa within 0.8 mm at x ≈ 0.053 m.
- Shock-induced separation is visible behind the shock in all 1.1 atm cases.

## Data

| File | Content |
|---|---|
| `data/c1_axis.xy` … `c5_axis.xy` | static pressure [Pa] along the axis |
| `data/c1_throat.xy` … `c5_throat.xy` | static pressure [Pa] across the throat (x = 0) |
