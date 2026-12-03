# Single-rack report

The comparison uses identical workload and ambient traces for conventional control and nonlinear model predictive control (MPC). The selected MPC policy prioritizes limiting thermal exposure. It has a lower peak in two cases and uses more cooling energy in all three.

<a href="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/09-performance.pdf"><img src="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/09-performance.svg" width="100%" alt="Cooling energy and step-response time for the three paired experiments"></a>

**Figure 1.** Cooling energy over 40 min and time to increase fan duty by 10 percentage points.

| Scenario | Peak (°C), conventional → MPC | Time above 38 °C (s), conventional → MPC | Exposure above 38 °C (°C·min), conventional → MPC |
| --- | ---: | ---: | ---: |
| Nominal | 39.750 → 38.844 | 800 → 575 | 9.899 → 2.846 |
| Telemetry loss | 39.750 → 39.502 | 760 → 545 | 9.216 → 4.517 |
| Reduced airflow | 42.013 → 42.014 | 835 → 625 | 16.079 → 12.149 |

In the nominal case, MPC responds in the same 5 s sample as the load change. The conventional curve takes 20 s to reach the specified duty increase. MPC cuts time above target by 28% and accumulated exposure by 71%, with 11.5% more cooling energy. The peak combined demand also rises from 57.471 W to 59.071 W.

Under reduced airflow, both policies reach approximately 42.01 °C. The affected plant can reject less heat at the same fan duty. The MPC policy spends less time above target at the expense of 6.3% more cooling energy. During temperature telemetry loss, both controllers command full duty and reach 61 W peak combined demand.


The [tuning sweep][tuning] shows energy-saving settings with greater exposure and establishes why the default is a thermal-priority choice. The [operating envelope][envelope] identifies the tested conditions where either controller crosses 44 °C. These results cover the defined model and workload profiles. [Current results][data]

[tuning]: https://github.com/messlem99/datacenter-cooling/wiki/Tuning
[envelope]: https://github.com/messlem99/datacenter-cooling/wiki/Operating-Envelope
[data]: https://github.com/messlem99/datacenter-cooling/blob/main/results/summary.csv
