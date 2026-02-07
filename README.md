
# Diode Applications Assignment

## Course Information
**Course:** Electronics Engineering / Semiconductor Devices  
**Assignment:** Diode Applications Analysis  
**Student Name(s):** Leslie Foncham Mbunda 
**Student ID(s):** s2403695@edu.savonia.fi 
**Date:**7/02/2026]

## Tools Used
- Circuit simulation software (LTSpice/Proteus/EveryCircuit)
- Python with NumPy/SciPy for calculations
- GitHub for version control and submission
- LaTeX/Markdown for documentation

## Assignment Overview
This assignment explores practical applications of diodes including:
1. Rectifier circuits (half-wave and full-wave)
2. Clipper and clamper circuits
3. Voltage regulator design
4. Diode modeling and analysis

## Repository Contents
- `/Calculations`: Detailed mathematical derivations
- `/Code`: Simulation scripts and analysis programs
- `/Reflection`: Learning insights and challenges

## How to Use This Repository
1. Clone the repository
2. Review calculations in `/Calculations`
3. Run simulation scripts in `/Code`
4. View reflection for learning outcomes

## Key Equations Used
- Shockley diode equation: $I = I_s(e^{V_D/nV_T} - 1)$
- Load line analysis
- Rectifier efficiency calculations
- Ripple voltage in capacitors
- # Learning Reflection

## What I Learned
1. **Practical Diode Behavior**: Real diodes have forward voltage drops that significantly affect circuit performance, unlike ideal models.

2. **Rectifier Design Trade-offs**: Half-wave rectifiers are simple but inefficient, while full-wave rectifiers provide better performance at the cost of complexity.

3. **Filtering Importance**: Capacitor sizing critically affects ripple voltage in power supply designs.

4. **Load Line Analysis**: Graphical method for determining operating points proved invaluable for nonlinear devices.

## Main Difficulties
1. **Transient Analysis**: Simulating startup behavior of capacitor-filtered rectifiers required careful time-step selection.

2. **Temperature Effects**: Incorporating temperature dependencies in diode equations added complexity to calculations.

3. **Component Non-idealities**: Accounting for transformer losses and diode reverse recovery time in practical designs.

4. **Simulation Convergence**: Some circuits required parameter tuning to achieve convergent solutions in SPICE simulations.

## Key Insights
- The 0.7V silicon diode drop becomes significant in low-voltage applications
- Ripple voltage calculations must consider both discharge time constant and input frequency
- Zener diodes require current limiting resistors to prevent thermal runaway
- Bridge rectifiers eliminate transformer center-tap requirement but introduce two diode drops

## Skills Developed
1. Circuit simulation and verification
2. Mathematical modeling of semiconductor devices
3. Technical documentation using LaTeX/Markdown
4. Version control with GitHub for collaborative engineering projects
