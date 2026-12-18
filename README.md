AI generated:
# Double Pendulum Simulation (In Progress) 🎯

A **double pendulum** simulation written in Python, using
**Hamiltonian mechanics** and **matplotlib's animation** framework.

The simulation renders a live pendulum alongside a plot of the system's total
energy, demonstrating the chaotic nature of the double pendulum while showing
that total mechanical energy is conserved (up to numerical integration error).

---

## ✨ Features

- **Hamiltonian formulation** — evolves angles and momenta in time
- **Live animation** of the double pendulum
- **Trailing trace** of the tip (optional), visualising the chaotic path
- **Real-time energy plot** to verify conservation
- **Elapsed time & energy readout** on the canvas
- Configurable initial conditions (`theta1`, `theta2`, `dt`)

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- `numpy`
- `matplotlib`

Install dependencies:

```bash
pip install numpy matplotlib
