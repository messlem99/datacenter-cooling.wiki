# Control algorithm

The predictive controller updates every five seconds. It starts with the reported equipment temperature and the workload available at that sample, then estimates heat input over the next 120 seconds. It plans 24 individually adjustable fan commands and applies only the first one.

<a href="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/03-search.pdf"><img src="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/03-search.svg" width="100%" alt="How the optimizer improves a feasible sequence and applies the first command"></a>

**Figure 1.** Nonlinear receding-horizon control update.

The workload forecast extends the latest sample-to-sample change for up to four intervals and holds the extrapolated value thereafter. Each forecast value is bounded to 0–55 W. When only one valid report is available, the forecast holds that report. A sudden workload change first becomes visible in the sample that reports it.

The optimizer propagates each trial sequence through the exact thermal update. The objective combines fan power, squared temperature above the planning target, and squared changes in fan duty. An extra penalty on terminal temperature encourages the sequence to leave thermal margin at the end of the horizon. The planning target is 37.25 °C. The 38 °C reporting target measures exposure in the experiment.

The shifted prior sequence and constant minimum and maximum sequences provide starting points. The search starts from the lowest-cost feasible seed. It propagates objective derivatives backward through the predicted states, projects trial steps into the 25–100% duty range, and shortens the step when it raises cost or reaches the 44 °C predicted limit. The search budget is ten iterations with up to seven line-search trials per iteration. The controller keeps its best feasible iterate and shifts it for the next update.

This local search gives feasible modeled trajectories when it finds a feasible seed. Its iteration budget can stop before convergence, and failure to find a seed does not prove that the constrained problem has no solution. When no feasible seed is found, the supervisor commands full duty. The [operating envelope][envelope] shows how plant capacity and model error affect the observed temperature separately from predicted feasibility.

[envelope]: https://github.com/messlem99/datacenter-cooling/wiki/Operating-Envelope
