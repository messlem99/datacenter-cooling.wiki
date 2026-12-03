# Experiment protocol

Run the conventional and predictive controllers against the same 2,400 s scenario, starting at 30 °C. Hold the load and ambient values constant within each 5 s interval. Introduce workload telemetry loss over [815, 855) s and temperature telemetry loss over [1810, 1840) s in the fault case. The reduced-airflow case changes only the plant fan conductance. Use the nominal case to compare response without a simultaneous fault.

Cooling energy integrates the fan power over the 480 command intervals. Combined power is heat input plus fan power under the assumption that the simulated workload converts its electrical input to heat. Take both peak values from the interval samples. Temperature standard deviation uses all 481 plant states, including the terminal state. The exposure metrics accumulate time above 38 °C and the positive temperature difference above that target over the command intervals. Count any state at or above 44 °C as a limit violation.

Measure the workload response from the change at 750 s, when heat input rises from 20 W to 49 W. The response is the first duty at least 10 percentage points above its 745 s value before the load changes again. A response of 0 s means the controller acts at the sample that reports the step. Fault recovery is evaluated against the telemetry timestamps and the recorded control mode.

<a href="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/08-nominal-response.pdf"><img src="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/08-nominal-response.svg" width="100%" alt="Nominal workload and temperature trajectories"></a>

**Figure 1.** Baseline workload profile and temperature trajectories.

For the [operating envelope][envelope], retain the nominal workload and vary the ambient offset and fan conductance independently. Carry the original predictor coefficients into each run. Report signed margins and sampled limit crossings for both control policies alongside the full-duty equilibrium margin.

[envelope]: https://github.com/messlem99/datacenter-cooling/wiki/Operating-Envelope
