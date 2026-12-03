# System requirements specification

| ID | Requirement | Observable behavior |
| --- | --- | --- |
| SR-01 | Update the controller every 5 s with fan duty between 25% and 100%. | All 480 commands in each of six runs lie within bounds. |
| SR-02 | Forecast workload from current and prior telemetry and select a sequence of duties over a 120 s horizon. | A bounded workload forecast drives a feasible 24-command plan with independently adjustable duties. |
| SR-03 | Use the conventional fan curve during workload dropout or a one-step prediction error above 0.9 °C. | The trace records fallback during dropout and a temperature residual above 0.9 °C produces the same transition. |
| SR-04 | Command full duty on thermal telemetry loss or violation of the 44 °C limit. | Every missing temperature sample commands full duty. A temperature at the limit gives the same command. |
| SR-05 | Resume predictive control after six healthy fallback samples. | Both telemetry faults recover on the seventh valid sample. |
| SR-06 | Stay below 44 °C across the defined comparison cases. | All six traces have zero sampled violations. |
| SR-07 | Report cooling energy, peak cooling and combined power, temperature variation, and step response. | Every controller and scenario pair has a summary row. |
| SR-08 | Fit a reusable affine calibration from paired input and reference values. | An affine dataset recovers its known gain and offset with zero residual to numerical tolerance. |
| SR-09 | Use full duty when predictive search has no thermally feasible candidate. | A near-limit state with high ambient temperature and load triggers protective mode. |

## Digital twin

| ID | Requirement | Verification |
| --- | --- | --- |
| DT-01 | Account for storage, airflow, and cooling-coil heat removal across heterogeneous racks. | Discrete energy-balance regression test and recorded rack capacity study |
| DT-02 | Compare PID with workload feedforward and MPC on matched workloads and publish thermal differences. | Chronological configuration selection and an independent holdout comparison |
| DT-03 | Assess workload forecasts at multiple leads and fit a thermal model to measured data. | Held-out forecast and identification errors |
| DT-04 | Reject stale fan commands and default to full-duty demand when commands expire. | Modbus TCP and watchdog regression tests |
| DT-05 | Limit the impact of equipment restriction with a virtual independent trip. | Verified isolation latch and nine-rack capacity experiment |
| DT-06 | Report energy costs under declared assumptions. | Two-hour replay with workload completion, thermal match, operating hours, and tariff recorded |
