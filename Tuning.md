# Tuning

Two parameters determine how much fan energy the optimizer is willing to spend to keep temperature below the reporting target. The energy weight prices additional fan power. The planning target determines when the temperature penalty begins. All runs report exposure against the same 38 °C threshold, regardless of the controller's planning target.

<a href="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/11-tuning.pdf"><img src="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/11-tuning.svg" width="100%" alt="Cooling energy versus temperature exposure for three planning targets in each of the paired experiments"></a>

**Figure 1.** Each curve varies the energy weight from 0.25 to 2.00 at a fixed planning target. Lower energy lies to the left. Lower exposure lies toward the bottom.

The sweep combines five energy weights with three planning targets for each workload scenario. The fan-move and terminal penalties remain fixed at 0.35 and 4.0. All cases retain the same 44 °C modeled constraint, forecast, plant, and recovery logic. This isolates tuning changes within the sequence controller.

The selected setting uses an energy weight of 0.70 and a planning target of 37.25 °C. In the nominal case it uses 2.3660 Wh and accumulates 2.846 °C·min above target. A 2.00 weight with a 37.00 °C target uses 2.0206 Wh, which is 4.8% below conventional control, and accumulates 11.667 °C·min above target, which is 17.9% above conventional control. The default makes the opposite trade. It spends more energy and limits exposure in all three paired scenarios.

The sweep uses the same three workload profiles as the paired comparison. It characterizes the tested settings and does not establish an optimum for unseen workloads. The [operating envelope][envelope] varies ambient temperature and airflow with the default held fixed.

[envelope]: https://github.com/messlem99/datacenter-cooling/wiki/Operating-Envelope
[full sweep]: https://github.com/messlem99/datacenter-cooling/blob/main/results/tuning.csv

[Download the full sweep][full sweep].
