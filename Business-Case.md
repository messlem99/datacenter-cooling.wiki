# Business case

Fan control changes both the electricity used for cooling and the temperature reached during load changes. The decision is whether a controller that uses workload telemetry can improve the thermal response enough to justify its energy and peak demand tradeoffs.

Evaluate the two controllers on identical load traces. A controller qualifies for further evaluation if it holds the specified temperature limit, completes the fault recovery sequence, and reports energy and demand separately. Select it for energy reduction only if it reduces cooling watt-hours under the workload that represents the intended operating policy. The nominal case supplies a first comparison, while telemetry loss and reduced airflow show how the decision changes under disturbances.

For a run with cooling energies (E_c) and (E_p) in watt-hours, the modeled energy cost difference is ((E_c - E_p)r/1000), where (r) is the tariff per kilowatt-hour. Compare peak demand separately using the tariff's averaging interval. The 5 s experiment peak describes controller behavior and cannot be substituted directly for billing demand.
