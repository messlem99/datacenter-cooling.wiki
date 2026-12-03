# Resource specification

| Item | Specification | Role |
| --- | --- | --- |
| Python | Python 3.12, standard library | Controller, experiments, and CSV export |
| Notebook runtime | Jupyter with a Python kernel and IPython | Interactive walkthrough |
| Workload input | Nine plateaus from 10 W to 51 W over 2,400 s | Heat source |
| Ambient input | Sinusoidal temperature with a 24 °C center and 1.7 °C amplitude | Boundary condition |
| Temperature telemetry | Plant state plus a deterministic sinusoid with 0.08 °C amplitude | Controller feedback |
| Fan power | 0.5 W intercept plus 9.5 W times cubed duty | Cooling energy and peak demand |
| Calibration pairs | Four synthetic readings with known affine bias | Calibration example |

The runtime consumes synthetic inputs from the scenario definitions. The notebook is optional for generating and reviewing the CSV results.
