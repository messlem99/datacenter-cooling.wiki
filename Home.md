# Data center cooling digital twin

A workload increase raises heat input before the equipment temperature rises. A fan controller can use workload telemetry to respond earlier, but the effect on cooling electricity depends on how its commands change airflow and the load on shared cooling equipment.

The digital twin represents a row of racks connected to a common air supply. Each rack stores heat, transfers it to the air, and returns part of its exhaust to its own inlet. A shared cooling coil removes heat from the combined return air. Rack differences, fan slew, recirculation, and a cooling capacity limit create conditions that a single thermal mass cannot represent.

<a href="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/12-digital-twin.pdf"><img src="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/12-digital-twin.svg" width="100%" alt="Rack equipment, cooling capacity, and virtual control interfaces"></a>

**Figure 1.** Rack-level control and shared cooling equipment.

## Design and experiments

| Area | Scope |
| --- | --- |
| [Digital twin][twin] | Thermal states, airflow, uneven rack conditions, and cooling capacity |
| [Forecasting and identification][data] | Azure workload prediction and parameter estimates from laboratory temperatures |
| [Controller comparison][report] | Workload-feedforward PID and three predictive forecast policies |
| [Virtual commissioning][commission] | Register map, command watchdog, and injected failures |
| [Economic analysis][economics] | Two-hour replay and an annual electricity-cost scenario |

The [single-rack reference][reference] isolates the nonlinear predictive controller and its recovery behavior before introducing shared cooling equipment.

[twin]: https://github.com/messlem99/datacenter-cooling/wiki/Digital-twin
[data]: https://github.com/messlem99/datacenter-cooling/wiki/Forecasting-and-identification
[report]: https://github.com/messlem99/datacenter-cooling/wiki/Report
[commission]: https://github.com/messlem99/datacenter-cooling/wiki/Virtual-commissioning
[economics]: https://github.com/messlem99/datacenter-cooling/wiki/Economic-analysis
[reference]: https://github.com/messlem99/datacenter-cooling/wiki/Single-rack-report
