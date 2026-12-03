# Failure modes and effects analysis

| Failure mode | Effect | Detection | Control response | Remaining exposure |
| --- | --- | --- | --- | --- |
| Workload telemetry lost | Forecast lacks a current input | Report is missing or outside 0–55 W | Conventional fan curve and renewed recovery dwell | Temperature-driven response follows heat accumulation |
| Temperature telemetry lost | Controller loses temperature feedback | Observation is missing or implausible | Full duty while invalid | The reference plant temperature remains available for the experiment |
| Model error | Predicted temperature diverges from observations | Absolute one-step residual exceeds 0.9 °C | Conventional fan curve and renewed recovery dwell | Gradual model error can remain below the one-step threshold |
| Cooling capacity reduced | Temperature climbs at a given duty | Temperature approaches the limit or a residual becomes detectable | Recompute duty at each update and command full duty for an infeasible prediction | Full duty can be insufficient when equilibrium exceeds the limit |
| Workload step | Trend temporarily overestimates subsequent heat | Bounded forecast uses the newest pair of samples | Cap predicted heat and recalculate at the next update | Transient full duty can raise peak power |
| Temperature reaches limit | Thermal margin is exhausted | Measured temperature reaches 44 °C | Full duty and recovery dwell in predictive mode | The plant can still remain above the limit when cooling capacity is insufficient |
