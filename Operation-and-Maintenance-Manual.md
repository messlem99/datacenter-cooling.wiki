# Operation and maintenance manual

Use a distinct output directory when running a changed scenario. Each trace records workload, ambient temperature, reference and reported temperature, reported workload, fan duty, fan power, and mode. Blank reported fields designate telemetry loss. The final row records the terminal plant state with no command interval.

When predictive mode falls back, examine the reported workload and the previous temperature forecast before interpreting the energy result. Full duty during a temperature dropout is expected. For a sustained increase in protective samples, inspect load, ambient conditions, and thermal conductance against the defined scenario.

Keep coefficients, forecast horizon, target, and limit under version control. After a revision, run both controllers for all scenarios and update the engineering report from the resulting traces. Preserve prior results through Git history.
