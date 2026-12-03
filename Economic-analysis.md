# Economic scenario

The extended replay repeats the original token-total holdout to cover two modeled hours. Each policy serves the same workload. The comparison uses the same temperature-match bands as the [held-out comparison][report]. The fan and coil electricity are accounted for separately before aggregation.

| Controller | Cooling electricity over 2 h (kWh) | Annual scenario (kWh) | Annual scenario cost at USD 0.12/kWh |
| --- | ---: | ---: | ---: |
| PID with workload feedforward | 16.467 | 72,124 | 8,654.88 |
| Predictive control with ridge forecast | 16.207 | 70,988 | 8,518.53 |

This is an illustrative cost scenario. Annual energy is the replay's mean cooling power multiplied by 8,760 operating hours. The scenario assumes continuous repetition at the modeled load and ambient conditions, with a flat USD 0.12/kWh tariff. The resulting difference is approximately 1,136 kWh and USD 136 per year for the three-rack system. It excludes demand charges, seasonal conditions beyond the replay, maintenance, equipment cost, and downtime. The separate arrival-only comparison includes two later windows and shows why the replay savings cannot be used as an annual forecast.

[report]: https://github.com/messlem99/datacenter-cooling/wiki/Report

[Full economic results](https://github.com/messlem99/datacenter-cooling/blob/main/results/digital-twin/economics.csv)
