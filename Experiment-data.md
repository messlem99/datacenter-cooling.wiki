# Experiment data

The experiment runner writes the signals available to the controller alongside the plant values used to calculate results. This matters when comparing failures. A blank temperature report means the controller lost feedback while the plant still had a temperature.

## Time series

Each paired case has one conventional trace and one predictive trace. A row at time $t$ records the plant state and the controller command for the next five seconds.

| Field | Unit | Meaning |
| --- | --- | --- |
| `time_s` | s | Elapsed experiment time |
| `command_mode` | — | Conventional, predictive, fallback, protective, or endpoint |
| `heat_w` | W | Heat input applied to the plant |
| `ambient_c` | °C | Temperature at the ambient boundary |
| `temperature_c` | °C | Reference plant temperature |
| `measured_temperature_c` | °C | Reported temperature available to the controller |
| `reported_heat_w` | W | Reported workload available to the controller |
| `fan` | fraction | Commanded cooling duty from 0.25 to 1.00 |
| `cooling_w` | W | Fan electrical demand over the command interval |

Blank reported fields mark missing telemetry. The terminal row at 2,400 s includes the final temperature and has no command interval. Exclude it from energy and command-duration calculations.

## Summary and envelope

The [summary file][summary] contains one row per scenario and controller. Cooling energy is the integrated fan power in Wh. Peak combined power in W includes both compute and fan demand. Temperature spread uses population standard deviation in °C. Thermal exposure includes both time above target in seconds and the integrated amount above target in °C·min. The response time measures how long the fan takes to increase by 10 percentage points after the workload step at 750 s.

The [envelope file][envelope] adds the fan conductance fraction, ambient offset, and two margins in °C. The transient margin subtracts the highest sampled plant temperature from 44 °C. The steady margin subtracts the full-duty equilibrium for coincident peak heat and ambient temperature from 44 °C. Negative margins indicate a limit crossing in the trace or an equilibrium above the limit, respectively.

[summary]: https://github.com/messlem99/datacenter-cooling/blob/main/results/summary.csv
[envelope]: https://github.com/messlem99/datacenter-cooling/blob/main/results/envelope.csv

## Tuning sweep

The [tuning results][tuning] contain one row for every scenario, energy weight, and planning target. The file reuses the summary metrics and reports the two objective parameters as `energy_weight` and `tracking_target_c`. The reporting target remains 38 °C for every row.

[tuning]: https://github.com/messlem99/datacenter-cooling/blob/main/results/tuning.csv
