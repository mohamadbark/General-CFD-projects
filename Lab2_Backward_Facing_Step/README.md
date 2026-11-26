# Lab 2 – Laminar flow over a backward-facing step

Laminar water flow over a backward-facing step at Re = 230 (based on the step height), solved four times to see how the mesh and the convection scheme affect the result. The inlet has a parabolic velocity profile set with a UDF (U<sub>mean</sub> = 0.023 m/s, U<sub>max</sub> = 0.0345 m/s).

Lab instructions (CCFD): [Lab 2 manual](https://ccfd.github.io/courses/momp_lab02_EN.html)

Report: [Lab2_Backward_Facing_Step_Report.pdf](Lab2_Backward_Facing_Step_Report.pdf)

## Cases

| Case | Mesh | Momentum scheme | Iterations | Reattachment x<sub>r</sub> [m] | Error vs experiment | Δp<sub>total</sub> [Pa] |
|---|---|---|---|---|---|---|
| A | coarse (2,111 cells) | First Order Upwind | 250 | 0.0625 | −36.2 % | 0.2632 |
| B | coarse | Second Order Upwind | 584 | 0.0826 | −15.6 % | 0.2437 |
| C | fine (8,444 cells) | First Order Upwind | 430 | 0.0922 | −5.8 % | 0.2554 |
| D | fine | Second Order Upwind | 3,768 | 0.1132 | +15.6 % | 0.2446 |

Experimental reattachment point: 0.0979 m (Re = 229.4). Case D needed High Order Term Relaxation to get the continuity residual below 10⁻⁵.

## Data

| File | Content |
|---|---|
| `data/caseA_wall_shear.xy` … `caseD_wall_shear.xy` | x-wall shear stress along the lower wall (used for the reattachment point) |
| `data/caseD_velocity_x0.xy`, `caseD_velocity_x0.06.xy` | x-velocity profiles of Case D at x = 0 and x = 0.06 m |

`figures/fig01.png` … `fig34.png` are the figures of the report in the same order.
