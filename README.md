# Airfoil Aerodynamic Optimization

Comparison of four NACA airfoils (0009, 0012, 2412, 4412) using XFOIL for 2D analysis, a Python script to automate the sweep and pick the best airfoil, and a SimScale CFD simulation of the winner (NACA 4412).

## Workflow
1. **XFOIL + Python:** `optimizer.py` runs XFOIL for each airfoil, parses the polars, and compares lift
2. **Selection:** NACA 4412 gave the best performance
3. **CAD:** 3D model of NACA 4412 (`.step`)
4. **CFD:** SimScale simulation of the 3D wing (forces and pressure distribution)

## How the Optimizer Works
For each airfoil, `optimizer.py`:
1. Writes an XFOIL command file and runs XFOIL silently via `subprocess`
2. Repanels the airfoil and runs a viscous analysis at **Re = 1,000,000**
3. Sweeps angle of attack from **0° to 10° in 2° steps**
4. Saves each polar to `polar_<airfoil>.txt`
5. Parses Cl, finds the max Cl and its angle, prints the best airfoil, and saves a Cl vs. alpha plot

## Tools
- Python 3, matplotlib
- [XFOIL](https://web.mit.edu/drela/Public/web/xfoil/) (must be installed and on your PATH as `xfoil`)
- SimScale (CFD)
- CAD (`.step` model)

## Project Structure
| Folder | Contents |
|---|---|
| `Script/` | `optimizer.py` |
| `data/` | Airfoil coordinates (`.dat`) and XFOIL polars (`.txt`) |
| `CAD/` | 3D design of NACA 4412 |
| `results/` | XFOIL plot and SimScale CFD results |

## How to Run
```bash
pip install -r requirements.txt
cd data
python ../Script/optimizer.py
```
Run from the folder containing the `.dat` files, since the script loads them by filename.

## Results

### XFOIL (2D, Re = 1,000,000)
| Airfoil | Max Cl | At Alpha | Max L/D | At Alpha |
|---|---|---|---|---|
| NACA 0009 | 1.064 | 10° | 74.8 | 8° |
| NACA 0012 | 1.081 | 10° | 75.4 | 8° |
| NACA 2412 | 1.270 | 10° | 100.6 | 4° |
| NACA 4412 | 1.432 | 10° | 127.7 | 6° |

**Best airfoil: NACA 4412** (highest Cl and highest L/D). Cambered airfoils (2412, 4412) clearly outperform symmetric ones (0009, 0012).

[![Cl vs Alpha](results/airfoil_optimization_results.png)](results/airfoil_optimization_results.png)

### CFD (SimScale, NACA 4412 wing)
Flow conditions: [TBD: velocity, angle of attack, solver type]

- **Force convergence:** forces stabilize after about 200 to 300 s and stay flat through 1000 s
- **Total force (converged):** Y ≈ 0.10 N (lift direction), X ≈ 0.022 N (drag direction), Z ≈ 0
- **Drag split:** pressure force ≈ 0.014 N, viscous force ≈ 0.007 N
- **Pressure range:** about -40.8 Pa to 51.2 Pa
- **Top surface:** mostly negative pressure (suction), strongest toward the leading edge
- **Bottom surface:** mostly higher pressure (green/cyan)
- This pressure difference between the surfaces produces lift, consistent with the XFOIL results

![Force convergence](results/cfd_force_convergence.png)
![Top surface pressure](results/cfd_pressure_top.png)
[![Bottom surface pressure](results/cfd_pressure_bottom.png)](results/cfd_pressure_bottom.png)

## Limitations
- Max Cl for every airfoil occurs at 10° (end of the sweep), so stall is not captured
- XFOIL did not converge at some angles (NACA 2412 at 0°; NACA 4412 at 2° and 4°)
- The optimizer ranks by max Cl only; L/D values were computed from the polar files
- XFOIL is 2D; the CFD is a 3D wing, so values are not directly comparable

## Future Work
- Add Cd and L/D to the optimizer
- Extend the alpha sweep to capture stall
- Run CFD for the other airfoils and compare
- Test other Reynolds numbers

## Author
[gersam-1](https://github.com/gersam-1)
