#  Automated 3-Phase Smart Grid Fault & Electricity Theft Detection

A Python-based distribution grid telemetry and diagnostic pipeline built to detect phase overloads, harmonic distortion, and non-technical losses (electricity theft) across a simulated **300-home, 3-phase, 4-wire Star distribution network (230V phase-to-neutral)**.

Built to bridge Electrical & Electronics Engineering power system principles with automated Python data analytics.

---

##  Engineering Problem & Objectives

Low-voltage distribution transformers rarely fail overnight—they degrade due to undetected phase imbalances, nonlinear harmonic pollution, and meter bypasses. This pipeline automates grid monitoring by:

1. **Simulating Smart Meter Telemetry:** Generating realistic 50 Hz RMS voltage, current, power, and Total Harmonic Distortion (THD) readings across 300 residential and commercial nodes (100 homes per phase).
2. **Detecting Voltage Sags (Overload):** Flagging phases dropping below the **220.0 V** nominal safety threshold due to heavy inductive loading.
3. **Tracing Harmonic Polluters (IEEE 519):** Identifying nonlinear loads pushing **THD above 8.0%** and ranking the top offending nodes.
4. **Isolating Electricity Theft (Kirchhoff's Current Law):** Comparing transformer feeder current against aggregated consumer smart-meter readings—accounting for a **3% copper ($I^2R$) technical loss allowance**—to pinpoint bypassed meters.

---

##  Tech Stack

* **Python 3**
* **NumPy:** Vectorized telemetry simulation and fault injection
* **Pandas:** CSV data ingestion, `groupby` phase-level aggregation, and automated anomaly filtering
* **Matplotlib:** 4-panel executive diagnostic dashboard (voltage profile, phase power load, 300-node THD scatter distribution, and KCL theft gap analysis)

---

##  Key Diagnostic Findings

| Phase | Monitored Homes | Fault Type | Key Metric & Threshold | Root Cause Identified |
| :--- | :---: | :--- | :--- | :--- |
| **Phase A** | 100 | **Overload & Voltage Sag** | Avg Voltage dropped below **220.0 V** floor | Heavy inductive AC loading |
| **Phase B** | 100 | **Electricity Theft (KCL)** | **350.0 A** unaccounted deficit (exceeds 3% loss limit) | Bypassed smart meter logging `0.5 A` |
| **Phase C** | 100 | **Harmonic Pollution** | Avg THD exceeded **8.0% IEEE 519** limit | Nonlinear commercial/inverter loads |

---

##  Repository Structure

```text
├── community_telemetry.csv                 # Generated 300-home smart meter telemetry dataset
├── smart_grid_fault_detection.ipynb        # Full simulation, KCL/THD diagnostic logic & 4-panel dashboard
└── README.md                               # Project documentation
```

---

##  How to Run Locally

1. **Clone this repository:**
   ```bash
   git clone [https://github.com/dcnexumco-web/3-phase-smart-grid-fault-detection.git](https://github.com/dcnexumco-web/3-phase-smart-grid-fault-detection.git)
   cd 3-phase-smart-grid-fault-detection
   ```

2. **Install the required Python libraries:**
   ```bash
   pip install numpy pandas matplotlib jupyter
   ```

3. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```
   Open the `.ipynb` file in your browser and select **Run All** to regenerate the 300-home telemetry dataset (`community_telemetry.csv`), execute the fault and KCL theft diagnostics, and render the 4-panel Matplotlib dashboard.

---

##  Author

**Chukwudi Divine**  
