# Forecasting and identification

## Workload forecasting

The workload comes from six hours of Microsoft's public Azure conversational inference trace. Requests are assigned in arrival order to three logical racks. Context and generated token counts are summed every five seconds, then mapped to a heat proxy using a training-period scale. The assigned heat ranges from 3 to 13 kW per rack. The replay treats each completed bin as reported telemetry. Token counts are workload proxies rather than measured rack electrical power.

The three forecast methods share chronological training, development, and test periods of 60%, 20%, and 20%. Persistence holds the last observation. The clipped trend follows the latest change for four intervals and then holds. The ridge model learns 24 horizon-specific outputs from lags, moving statistics, and the latest change. Regularization is selected on the development period, and all scaling parameters come from training.

<a href="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/13-forecast.pdf"><img src="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/13-forecast.svg" width="100%" alt="Forecast error across three leads in the held-out Azure period"></a>

**Figure 1.** Holdout mean absolute forecast error by lead. One equivalent watt corresponds to 250 W in the rack model.

Across all leads, the trained model reduced mean absolute error from 5.986 to 4.695 equivalent W relative to persistence, a 21.6% reduction. The held-out 120 s errors were 6.115 and 4.743 equivalent W, respectively. The [closed-loop results][report] show whether this translated to lower temperature or lower cooling demand.

## Arrival-only validation

This experiment uses three separate dates. The first six-hour window supplies the chronological fit, selection, and holdout. Two three-hour windows on later dates remain untouched until evaluation. Counts use context tokens available at request arrival. The forecast sees completed five-second bins, and neither its features nor its targets include generated tokens.

The workload proxy converts counts to equivalent heat using a scale fixed on the first training partition. The test also doubles the token count required to reach assumed full heat. Controller tuning and ridge fitting repeat on the primary development data for each scaling assumption. This comparison tests sensitivity to the conversion without calibrating on the later windows.

[Arrival-only forecast results](https://github.com/messlem99/datacenter-cooling/blob/main/results/digital-twin/arrival_forecast.csv) · [Arrival-only controller results](https://github.com/messlem99/datacenter-cooling/blob/main/results/digital-twin/arrival_control.csv)

## Thermal system identification

Two Temperature Control Lab records supply measured temperatures and heater commands. The first 420 one-second samples of the original record provide one fit window. A separate randomized excitation record adds 601 samples for the joint fit. Each experiment contributes equal weight to the objective. Both fits initialize the same 179-sample test window from its first measured state and then propagate using only recorded heater commands.

<a href="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/14-identification.pdf"><img src="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/14-identification.svg" width="100%" alt="Measured temperatures compared with the single-record and two-record fits"></a>

**Figure 2.** Free-run temperature predictions after the identification window.

| Fit | Sensor 1 MAE (°C) | Sensor 2 MAE (°C) | Maximum underprediction (°C) |
| --- | ---: | ---: | ---: |
| Single record | 0.37 | 3.62 | 0.81 |
| Two records | 0.50 | 1.69 | 1.44 |

The additional excitation improved the second channel and moved its loss rate away from the lower bound. The first channel error and maximum underprediction increased. This supports a better fit for sensor 2 within the laboratory experiment. Rack-level validation requires synchronized rack electrical power, inlet and exhaust temperatures, airflow or fan feedback, and cooling-coil load. Those measurements have not been compared against this twin.

[sources]: https://github.com/messlem99/datacenter-cooling/tree/main/datasets
[report]: https://github.com/messlem99/datacenter-cooling/wiki/Report

[Dataset register and source attribution][sources]
