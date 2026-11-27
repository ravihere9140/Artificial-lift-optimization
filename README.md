# Artificial-lift-optimization
Techno-Evaluation of Artificial Lift Systems
Methods: IPR–TPR modelling, nodal analysis, simplified multiphase sensitivity, equipment-capacity screening and weighted MCDM
Technologies: ESP, Gas Lift, Sucker Rod Pump (SRP), Progressive Cavity Pump (PCP)
Tools: Python, NumPy, Pandas, Matplotlib
Project objective
Build an educational decision-support framework to compare artificial-lift methods for a mature oil asset. The notebook combines a composite oil-well IPR, simplified tubing/outflow pressure model, nodal operating-point estimation, lift-system capacity screening and a phase-wise multi-criteria decision matrix.

The project demonstrates how lift selection may change as reservoir pressure and productivity decline and as water cut, GOR and viscosity change.
Scope warning: This is a screening prototype with illustrative synthetic inputs. It is not a commercial nodal-analysis simulator, validated multiphase flow model, vendor pump-design program, gas-lift valve design tool or field-validated production forecast. Do not use it as the sole basis for an operational decision.

Files
- Techno_Evaluation_of_Artificial_Lift_Systems.ipynb — complete Jupyter notebook.
- The notebook exports:
  - ipr_curve.csv
  - base_case_lift_comparison.csv
  - production_phase_nodal_results.csv
  - phasewise_mcdm_decisions.csv
  - multiphase_sensitivity.csv
  - technology_mcdm_input_scores.csv
Run locally
Install Python 3.10 or later, then:
python -m pip install numpy pandas matplotlib jupyter
jupyter notebook
Open the notebook and run cells from top to bottom.
Main equations
Linear IPR above bubble point
\[
q=PI(P_r-P_{wf})
\]
Composite Vogel IPR below bubble point
\[
q=PI(P_r-P_b)+\frac{PI P_b}{1.8}
\left[1-0.2(P_{wf}/P_b)-0.8(P_{wf}/P_b)^2\right]
\]
Nodal operating point
At the operating point, inflow and outflow balance:
\[
q_{IPR}(P_{wf})=q_{out}(P_{wf})
\]
The notebook scans flowing pressure to estimate the intersection. Oil rate is converted to liquid rate using q_liquid = q_oil / (1 - water_cut) for the simplified TPR calculation.
Modules
1. Composite oil IPR.
2. Simplified multiphase TPR with water-cut, GOR and viscosity modifiers.
3. Nodal operating-point estimation for natural flow, ESP, Gas Lift, SRP and PCP.
4. Equipment liquid-capacity and approximate power screening.
5. Early-, mid- and late-life reservoir scenarios.
6. Weighted MCDM using MTBF, gas handling, solids tolerance, power burden and liquid capacity.
7. Sensitivity analysis and CSV exports.
Assumptions and limitations
- TPR is a simplified calibrated pressure requirement, not Beggs–Brill, Hagedorn–Brown or another validated multiphase correlation.
- Gas and water effects are represented by simple modifiers; pressure-dependent PVT, phase holdup and solution-gas liberation are not rigorously calculated.
- Lift pressure support is an equivalent illustrative value, not an ESP pump curve, gas-lift valve model, SRP displacement or PCP torque-speed curve.
- Equipment capacities are illustrative limits, not vendor specifications.
- Pump power is approximate; gas-lift compressor power is only a proxy.
- MCDM ratings and weights are qualitative example inputs, not universal technology ratings or field-derived MTBF.
- Production-decline phases are synthetic scenarios, not a reservoir forecast.
- Pump setting depth, injection depth, valve spacing, rod loads, torque, gas handling and detailed equipment design are not calculated.
How to customize
Edit the input cell near the beginning of the notebook:
- Reservoir pressure, bubble point and PI
- TVD and wellhead pressure
- Water cut, GOR and oil viscosity
- Hydrostatic and friction calibration parameters
- Lift pressure-support assumptions and equipment capacity limits
- Technology ratings and MCDM weights
- Early-, mid- and late-life reservoir conditions
For a real study, use measured PVT, well-test and production data, actual tubing/completion geometry, vendor equipment curves, field failure history and actual power/gas costs.
Recommended upgrades
1. Implement a recognized multiphase tubing correlation with PVT and holdup.
2. Match ESP pump curves against IPR/TPR and calculate frequency, stages, intake pressure and motor load.
3. Optimize gas injection and add valve unloading/operating design.
4. Add SRP rod-string, polished-rod load, torque and stroke calculations.
5. Add PCP torque, speed, elastomer compatibility, temperature and solids constraints.
6. Use field MTBF, failure frequency, workover cost, energy cost and lifecycle economics in MCDM.
7. Validate against well tests, production history and a trusted commercial simulator.
Suggested resume bullet
Engineered an integrated techno-evaluation framework for ESP, Gas Lift, SRP and PCP by combining IPR–TPR nodal analysis, multiphase production sensitivities, equipment deliverability screening and a weighted MCDM matrix to compare artificial-lift options across reservoir-decline phases.
