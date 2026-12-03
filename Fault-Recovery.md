# Fault recovery

The controller needs temperature to judge whether cooling is adequate and workload telemetry to make a prediction. A missing workload still allows temperature-based control. A missing temperature calls for full duty until the signal returns.

<a href="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/04-supervisor.pdf"><img src="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/04-supervisor.svg" width="100%" alt="Mode transitions between predictive, conventional fallback, and protective full duty"></a>

**Figure 1.** Fault priority and return to predictive control.

Temperature availability takes priority over workload availability. Invalid temperature telemetry or an observation at or above 44 °C commands full duty. Loss of workload telemetry or an absolute one-step temperature residual above 0.9 °C transfers control to the conventional curve when temperature remains valid.

<a href="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/05-fault-recovery.pdf"><img src="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/05-fault-recovery.svg" width="100%" alt="Fan duty during workload dropout and temperature dropout with recovery intervals marked"></a>

**Figure 2.** Recorded recovery after workload and temperature telemetry interruptions.

Workload telemetry returns at 855 s. Temperature telemetry returns at 1840 s. The predictive policy uses six healthy conventional updates after each interruption, then resumes at 885 s and 1870 s. A new fault during the dwell resets the sequence.

The residual uses the previous temperature forecast and the current reported temperature. Gradual airflow loss can leave this one-step residual below the threshold while the plant accumulates heat. A full-duty command also cannot restore a margin that the available cooling capacity cannot support. [Operating envelope][envelope]

[envelope]: https://github.com/messlem99/datacenter-cooling/wiki/Operating-Envelope
