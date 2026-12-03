# Report

The rack-level comparison asks whether predictive cooling reduces electricity use at comparable thermal performance. The conventional reference is a tuned proportional-integral-derivative (PID) controller with workload feedforward, saturation, and anti-windup. Each predictive run uses the same optimizer and changes only its forecast method.

## Matched control performance

The development period selected the lowest-energy settings subject to a 38 °C peak goal. The settings were then frozen. For a held-out energy comparison, the controllers had to deliver the entire workload, avoid the 44 °C limit, differ by at most 0.4 °C in peak temperature, and differ by at most 6 °C·min per hour in exposure above 38 °C.

<a href="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/15-control.pdf"><img src="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/15-control.svg" width="100%" alt="Held-out cooling energy and thermal exposure for four control policies"></a>

**Figure 1.** Cooling energy and integrated temperature exposure during the held-out 72-minute replay. MPC is model predictive control.

PID and the ridge-driven predictive policy met the match bands. Peak temperatures were 38.422 °C and 38.455 °C, respectively, and both missed the stricter development goal of 38 °C. Predictive control used 9.666 kWh of cooling electricity versus 9.826 kWh for PID, a reduction of 1.63% on this replay. Both delivered 34.710 kWh of compute energy. The [economic analysis][economic] extends the comparison under specified operating assumptions.

The trained forecast lowered held-out forecast error. In closed loop, the persistence-driven predictive policy used slightly less cooling electricity than the ridge policy. The ridge policy reduced exposure from 1.152 to 1.000 °C·min relative to persistence. The clipped-trend policy used the least electricity and incurred the highest exposure among the four runs. Forecast accuracy and control cost depend on different quantities, so both results guide forecast selection.

## Arrival-only workload transfer

On the 12 May holdout, arrival-only MPC saved 1.62% in cooling electricity relative to PID. Both policies delivered the entire modeled workload, and their peaks differed by 0.04 °C. Across all forecast leads, arrival-only ridge error was 4.723 equivalent W versus 6.021 for persistence.

On 14 and 16 May, the original token-to-heat mapping capped 99.9% and 97.3% of rack samples. Both policies then used nearly the same cooling electricity. Doubling the token-count threshold reduced censoring to 10.4% and 2.3%, respectively. Persistence forecast error remained lower than ridge error on both later windows. The lower MPC energy under that mapping came with enough additional temperature exposure to fail the thermal match on both days.

The savings in the original window therefore remain a result for that workload and heat assumption. The later windows test transfer within the same trace release, and the token-to-heat conversion remains uncalibrated. [Arrival-only results][arrival]

## Rack scaling

The three-rack configuration completed the workload with no thermal trips. At nine racks, the original 59 kW coil reached its limit. All nine rack heat sources eventually tripped, leaving 91.0 kWh of requested compute energy undelivered. With coil capacity scaled to 177 kW, all nine racks delivered the workload, peak temperature was 39.14 °C, and peak coil thermal demand was 98.30 kW. The capacity experiment identifies a bottleneck that controller changes alone cannot resolve.

## Commissioning and model accuracy

The [Modbus commissioning sequence][commission] exercises missing temperature telemetry, delayed commands, watchdog activation, and a restricted actuator. The [identification experiment][ident] separately estimates parameters from measured heater data and reports holdout error for both channels. The rack-level findings rely on the stated model, workload conversion, and cooling assumptions.

[economic]: https://github.com/messlem99/datacenter-cooling/wiki/Economic-analysis
[commission]: https://github.com/messlem99/datacenter-cooling/wiki/Virtual-commissioning
[ident]: https://github.com/messlem99/datacenter-cooling/wiki/Forecasting-and-identification

[Campaign results](https://github.com/messlem99/datacenter-cooling/tree/main/results/digital-twin)
