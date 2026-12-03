# Digital twin

The model represents equipment temperature, well-mixed rack exhaust air, and shared supply temperature as separate states. The three reference racks have different heat capacities, airflow ratings, recirculation fractions, and fan ratings. The nine-rack case keeps those differences and adds recirculation to the two added rack groups.

## Heat and power balances

For rack $i$, the equipment transfers heat to the exhaust air at rate $G_i(u_i)(T_i-T_{e,i})$. Fan duty $u_i$ changes both the equipment-to-air conductance $G_i$ and the air mass flow. Fresh air is total rack airflow multiplied by one minus the recirculated fraction. The fresh flow carries heat back to the shared plenum at rate $\dot m_{f,i} c_p(T_{e,i}-T_s)$. Fan electricity contributes heat to the exhaust. The coil subtracts heat from the shared air balance up to its capacity.

The plant integrates these balances with one-second substeps. With transfers evaluated at the same state, the change in total stored energy equals delivered compute heat plus fan heat minus coil removal. Cooling electricity includes rack fan power and coil thermal load divided by its modeled coefficient of performance. The power model limits coefficient of performance to 2.0–5.5 and varies it with the outdoor-to-supply temperature difference. Pumps, humidification, and distribution losses are outside the accounting boundary.

| Parameter | Reference |
| --- | --- |
| Rack equipment heat capacity | 103, 116, and 135 kJ/K |
| Full-duty air mass flow | 1.35, 1.22, and 1.45 kg/s |
| Exhaust recirculation | 8%, 12%, and 16% |
| Maximum fan electrical demand | 430, 465, and 490 W |
| Shared coil thermal capacity | 59 kW |
| Coil supply target | 19.5 °C |
| Fan duty and slew | 25–100%, at most 24 percentage points per 5 s update |
| Independent virtual heat isolation | 46 °C at a rack core, latched until restart |

## Prediction and control

Each rack controller receives the equipment temperature, exhaust temperature, reported load, and actual fan duty. Predictive control uses a reduced thermal model with measured exhaust temperature held over the forecast horizon. It optimizes 24 fan commands, with a bound on each command and on the change between consecutive commands. The twin advances the exhaust and supply states independently of that prediction.

The workload-feedforward PID estimates the fan effort required to balance reported heat at the target. Proportional, integral, and filtered derivative feedback correct the resulting duty. Back-calculation limits integral windup when saturation or slew prevents the requested move. The PID gain grid and both planning targets were selected using the development period.

The equipment model uses lumped temperatures and assumed rack and coil coefficients. The [heater identification experiment][identification] assesses estimation with measured temperatures in a different system. It cannot establish the rack coefficients or resolve airflow within cabinets.

[identification]: https://github.com/messlem99/datacenter-cooling/wiki/Forecasting-and-identification
