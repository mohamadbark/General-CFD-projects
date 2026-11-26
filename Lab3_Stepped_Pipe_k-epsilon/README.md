# Lab 3 – Turbulent flow through a stepped pipe (k-ε model)

Turbulent water flow through a sudden pipe expansion (D<sub>inlet</sub> = 0.0788 m → D = 0.1524 m, Re<sub>D</sub> ≈ 200 000), solved as 2D axisymmetric with the standard k-ε model and compared with experimental data.

Lab instructions (CCFD): [Lab 3 manual](https://ccfd.github.io/courses/momp_lab03_EN.html)

Report: [Lab3_Stepped_Pipe_k-epsilon_Report.pdf](Lab3_Stepped_Pipe_k-epsilon_Report.pdf)

## Cases

| Case | Mesh / wall treatment | Inlet k and ε | Converged (1st / 2nd order) | Reattachment [m] |
|---|---|---|---|---|
| 1 | coarse, 3,430 cells / standard wall functions | profile file | 171 / 280 | 0.311 |
| 2 | coarse / standard wall functions | Fluent defaults k = ε = 1 | 241 / 1,022 | 0.202 |
| 3 | coarse / standard wall functions | intensity 4 %, hydraulic diameter 0.0788 m | 166 / 868 | 0.307 |
| 4 | fine, refined at the large pipe wall to 13,040 cells / enhanced wall treatment | profile file | 2,921 / 3,927 | 0.326 |

Experimental reattachment: about 0.31 m. Case 4 resolves the near-wall velocity and the near-wall peak of k, but changes the recirculation zone only slightly, at about 50 times the computing cost.

## Data

| File | Content |
|---|---|
| `data/C1_long.xy`, `C2_long.xy`, `C3_long.xy`, `C4_long.xy` | U/U<sub>max</sub> along r = 0.07271 m (through the recirculation zone) |
| `data/C1_cross_u.xy`, `C4_cross_u.xy` | U/U<sub>max</sub> across the inlet pipe at x = −0.0381 m |
| `data/C1_cross_k.xy`, `C4_cross_k.xy` | k/U<sub>mean</sub>² across the inlet pipe at x = −0.0381 m |
| `data/C1_yplus.xy` | wall y+ of Case 1 |

Normalisation constants (inlet of Case 1): U<sub>x,max</sub> = 5.663 m/s, U<sub>mean</sub> = 4.978 m/s.
