# Battery-module-matlab-
---

## 2. Electrothermal Modeling & Cooling of Li-Ion Battery Packs (`li-ion-btms-simscape`)

```markdown
# Electrothermal Modeling & Cooling Optimization of Li-Ion Battery Packs

Multi-cell **MATLAB / Simscape Battery** electrothermal simulation comparing passive/forced air cooling against active liquid cooling under high-stress **3C discharge** profiles.

---

## Key Simulation Results

| Cooling Configuration | Peak Cell Temperature (3C Discharge) | Max Cell-to-Cell Gradient (`ΔT`) | Thermal Stability |
| :--- | :--- | :--- | :--- |
| **Air-Cooled Module** | **> 48.0 °C** | High uneven hotspot spread | Exceeds optimal operating window |
| **Active Liquid-Cooled Module** | **31.5 °C** | **< 2.0 °C** | Maintains uniform, safe Li-ion operating band |

---

## Technical Scope

- **Electrothermal Coupling:** Equivalent circuit electrical dynamics coupled with lumped thermal mass and convective/coolant heat transfer in **Simscape Battery**.
- **Stress Testing:** Evaluated continuous **3C discharge** rates representative of aggressive EV acceleration and fast-discharge duty cycles.
- **Thermal Uniformity Analysis:** Quantified cell-to-cell temperature spread (`ΔT`) to prevent accelerated localized aging and thermal runaway propagation.

---

## Repository Contents

```text
li-ion-btms-simscape/
├── models/            # Simulink / Simscape Battery (.slx) models
├── scripts/           # Parameter initialization & post-processing plots (.m)
├── results/           # Temperature vs. time & ΔT comparison scope outputs
└── README.md
