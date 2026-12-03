# Commissioning

From the repository root, use Python 3.12 to generate a fresh set of traces.

```sh
python3 -m cooling --output /tmp/cooling-commissioning
python3 -m cooling.envelope --output /tmp/cooling-commissioning/envelope.csv
```

The first command writes six traces and a paired summary. The second writes 50 operating points. Compare the summary and envelope with the [reference data][results] before comparing a modified controller. The [control sequence][algorithm] describes the command applied at each 5 s update.

<a href="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/05-fault-recovery.pdf"><img src="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/05-fault-recovery.svg" width="100%" alt="Fan duty during the two telemetry interruptions"></a>

**Figure 1.** Reference fan duty and recovery timing.

For a functional check, inspect the predictive telemetry-loss trace. The first fault enters conventional fallback at 815 s. The second fault commands full duty at 1810 s. Predictive operation resumes at 885 s and 1870 s.

[results]: https://github.com/messlem99/datacenter-cooling/tree/main/results
[algorithm]: https://github.com/messlem99/datacenter-cooling/wiki/Control-Algorithm

Run `python3 -m unittest discover -s tests -v` for local verification. The [GitHub Actions workflow](https://github.com/messlem99/datacenter-cooling/actions/workflows/checks.yml) runs the suite and all experiment commands on Ubuntu and Windows with Python 3.11 and 3.12. Run the [virtual commissioning sequence](https://github.com/messlem99/datacenter-cooling/wiki/Virtual-commissioning) for the rack-level model and Modbus interface.
