# BNEF Energy Storage Project Analysis

Analysis of a subset of the **Bloomberg New Energy Finance (BNEF)** energy storage project database, covering large-scale projects with financing events in **2021–2022**.

---

## Repository Contents

| File | Description |
|------|-------------|
| `cpi_energy_storage_analysis.ipynb` | Main analysis notebook (Tasks 1–3) |
| `bnef-storage-assets 1.csv` | Raw input dataset (25 projects, 43 columns) |
| `bnef_storage_restructured.csv` | Processed output — multi-owner projects split into individual rows |

---

## Analysis Overview

The notebook is structured around three tasks:

### Task 1 — Cost Estimation

The `Total value (USD)m` column is entirely empty in the raw dataset. Costs are estimated using two methods:

- **CNY to USD conversion** for projects with a reported local Chinese Yuan value (2022 average rate: `1 CNY = 0.1487 USD`)
- **Benchmark installed cost per kWh** for all other projects:

| Technology | Benchmark (USD/kWh) |
|------------|---------------------|
| Lithium-ion | 300 |
| CAES (Compressed Air) | 119 |
| Vanadium Redox Flow | 500 |

The output adds two columns — `Estimated Cost (USD m)` and `Cost Method` — and reports the **proportion of total estimated investment by technology**.

---

### Task 2 — Restructuring Multi-Owner Projects

Seven projects in the raw dataset list multiple owners separated by semicolons. The restructuring step:

1. Splits each owner into a **separate row**
2. Divides estimated cost, capacity, and power output **equally** among owners
3. Saves the result to `bnef_storage_restructured.csv`

> **Note:** Equal cost splits are a simplification — actual ownership stakes are not disclosed in this dataset.

---

### Task 3 — Key Findings: Energy Storage in 2021/22

This 25-project sample represents approximately 3% of the total BNEF financed-project database.

#### Geographic Distribution

- **China accounts for 76% of projects and ~78% of total capacity.** Most Chinese projects are co-located with solar or wind farms, driven by provincial mandates requiring storage alongside renewables.
- Other markets represented: United States, United Kingdom, Australia.

#### Technology Mix

- **Li-ion dominates**, making up ~76% of total capacity across 20 projects.
- **CAES (Compressed Air Energy Storage)** holds ~22% of capacity with just 4 projects — all in China, all large-scale (300–350 MW).
- A single **Vanadium Redox Flow** project appears (500 MW/500 MWh, Jilin Province).

#### Applications

- Majority are **system-level** applications: renewables integration and system capacity.
- A small number target market applications (price arbitrage, frequency regulation).

#### Storage Duration

- Typical projects run **2–4 hours** of storage duration.
- CAES projects are longer-duration outliers (up to ~5 hours).

#### Market Maturity

- Most projects were still **under construction** at the time of data collection, indicating a market in active build-out.
- Extrapolating from the 3% sample implies ~833 financed projects globally, ~600 GWh of capacity, and ~$150 billion USD in total investment.

---

## Requirements

```
python >= 3.8
pandas
numpy
```

Install dependencies:

```bash
pip install pandas numpy
```

Run the notebook:

```bash
jupyter notebook cpi_energy_storage_analysis.ipynb
```

---

## Data Source

Data sourced from the **Bloomberg New Energy Finance (BNEF)** energy storage asset database. This subset covers projects with financing events between 2021 and 2022.
