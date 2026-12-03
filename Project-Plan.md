# Project plan

| Work package | Output | Exit condition |
| --- | --- | --- |
| Model definition | Plant, workload, ambient profile, and fan power | Model units and update sequence documented |
| Control | Conventional curve, workload forecast, candidate search, mode supervisor | Commands remain bounded and fault transitions are repeatable |
| Scenario comparison | Matched nominal, telemetry-loss, and reduced-airflow runs | Six traces and six summary rows generated |
| Experiment review | Performance trends, fault traces, and operating envelope | Paired results and operating limits recorded |
| Reuse | Calibration library and notebook | Known calibration is reproduced and walkthrough executes |

Any change to plant coefficients, workload, or control policy starts a new comparison revision. Regenerate the full scenario set for both controllers before drawing a conclusion from a revision.
