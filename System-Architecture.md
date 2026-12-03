# Electrical and thermal architecture

The controller connects a thermal plant to a fan power model through the fan duty command. The thermal model describes where the heat goes. The electrical model describes how much power the workload and fan draw within the experiment boundary.

<a href="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/02-electrical.pdf"><img src="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/02-electrical.svg" width="100%" alt="Electrical accounting schematic and thermal RC equivalent circuit"></a>

**Figure 1.** Modeled electrical branches and equivalent thermal circuit.

The electrical branch model counts the compute load and fan load at a common supply boundary. With a common bus voltage, combined power equals voltage times total branch current. The experiment defines the branch powers directly in watts and treats the compute branch power as heat input. The electrical drawing therefore specifies the accounting boundary and signals. Supply voltage and branch current are unspecified model quantities.

The equivalent circuit represents the thermal balance at node $T$. Heat input $q$ acts as an injected current, thermal capacitance $C$ stores energy relative to a fixed datum, and conductance $G(u)$ carries heat from $T$ to the ambient temperature $T_a$. Connecting the capacitance to a fixed datum preserves the state equation when ambient temperature varies.

| Parameter | Thermal plant | Predictor |
| --- | ---: | ---: |
| Thermal capacitance (J/K) | 400 | 360 |
| Natural conductance (W/K) | 0.55 | 0.60 |
| Fan conductance at full duty (W/K) | 3.00 | 3.20 |
| Control interval (s) | 5 | 5 |

<a href="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/07-power-characteristic.pdf"><img src="https://raw.githubusercontent.com/wiki/messlem99/datacenter-cooling/figures/07-power-characteristic.svg" width="100%" alt="Fan power rises from 0.65 W near minimum duty to 10 W at full duty"></a>

**Figure 2.** Fan power characteristic over the allowed duty range.

The power model assigns 0.5 W to fixed draw and 9.5 W to the full-duty variable term. Since the variable term scales as cubed duty, a brief full-duty command can dominate the interval peak while contributing little to total energy. The [experiment protocol][protocol] therefore measures peak power and energy separately.

[protocol]: https://github.com/messlem99/datacenter-cooling/wiki/Verification-and-Validation-Plan
