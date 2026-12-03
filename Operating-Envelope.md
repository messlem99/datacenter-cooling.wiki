# Operating envelope

A controller can only command the cooling capacity available to it. Warm ambient air and lower fan conductance can leave too little capacity to hold the temperature limit, even with the fan at full duty.

<a href="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/06-envelope.pdf"><img src="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/06-envelope.svg" width="100%" alt="Heat maps of minimum margin to the 44 °C limit for both controllers"></a>

**Figure 1.** Signed margin to 44 °C. The reference fan conductance is 3.0 W/K.

The ambient and airflow experiment repeats the nominal workload at five offsets from 0 to +8 °C and five fan conductances from 100% to 60% of nominal. The predictor retains its original coefficients. Each cell reports 44 °C minus the highest sampled plant temperature during that run. Both controllers stayed below the limit in 9 of 25 conditions.

The tested controllers cross the limit at full nominal conductance when the ambient offset reaches +6 °C. At 60% conductance, both cross the limit even at the reference ambient profile. These results identify where a control policy that can only increase fan duty runs out of authority for the stated workload.

The dataset also reports a steady-state margin at full duty with the highest workload and ambient temperature applied together. At +4 °C and nominal conductance, the predictive transient run retains 1.59 °C of margin while the conservative steady-state estimate is −0.07 °C. The transient run has finite workload plateaus. The equilibrium estimate describes a sustained coincident load and ambient maximum.

Repeat the envelope with the same starting temperature, load trace, and coefficient settings before comparing a modified controller. The grid defines the reported coverage. Endpoint margins do not establish the margin between tested grid points.
