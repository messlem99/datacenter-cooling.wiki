# Virtual commissioning

The controller and virtual PLC exchange holding registers over a loopback TCP connection. The plant reads duties accepted by the PLC. It returns fresh telemetry before the next controller update. The commissioning harness advances both sides on a shared clock so fault timing remains reproducible.

## Register map

Addresses are zero-based. The endpoint uses Modbus unit 1, function 03 to read holding registers, and function 16 to write a complete command frame. Values are unsigned 16-bit integers. Temperatures and workload use two decimal places. Duty is stored as integer percent.

| Address | Access | Meaning |
| --- | --- | --- |
| 0 | Read | Current sample sequence |
| 1 + 4i | Read | Rack core temperature in 0.01 °C, with 65535 for unavailable |
| 2 + 4i | Read | Rack exhaust temperature in 0.01 °C |
| 3 + 4i | Read | Reported workload in equivalent 0.01 W |
| 4 + 4i | Read | Applied fan duty in percent |
| 64 | Write | Echoed sample sequence |
| 65 + i | Write | Fan duty in percent |

The rack index $i$ starts at zero. The PLC accepts a command only when its sequence advances, the sample age is less than two intervals, and each command is between 25% and 100%. The watchdog requests full duty after two intervals without a fresh accepted command. The plant still enforces the fan slew limit and any injected actuator cap. Independent virtual heat isolation acts on the plant core temperature at 46 °C.

## Fault sequence

| Event | Interval | Response |
| --- | --- | --- |
| Missing core temperature at rack 2 | 80–110 s | Seven protective updates, followed by six conventional recovery updates |
| Three-update command delay | 175–215 s | Freshness checks reject delayed commands. The PLC watchdog acts from 180 through 215 s |
| Rack 1 actuator restriction | 265–320 s | The applied fan duty remains at or below 38% and airflow falls to 70% of its commanded-duty value |

The commissioning run delivered all requested workload, reached a peak temperature of 39.81 °C, and recorded no samples at or above 44 °C. These outcomes use the defined fault sequence and rack configuration. With the coil undersized for nine racks, the independent trip acted and compute service was interrupted.

The default accelerated schedule uses a 50 ms host period for each 5 s plant interval. A separate loopback timing run completed seven updates over 35 seconds at the actual 5 s cadence with zero deadline misses. Host timing covers this execution and does not establish a deterministic bound for a different host or network.

[Commissioning event data](https://github.com/messlem99/datacenter-cooling/blob/main/results/digital-twin/commissioning.csv) · [Verification workflow](https://github.com/messlem99/datacenter-cooling/actions/workflows/checks.yml)

## Independent-process fault test

The PLC process owns the plant clock and Modbus server. A separate controller process polls the register map over TCP and writes a command for each new sample. The commissioning supervisor observes PLC telemetry over a local pipe and injects faults. It never writes a fan command for the controller.

The five-second run terminated the controller process abruptly while the PLC stayed active. Two updates after the last accepted command, the watchdog requested 100% duty. The actuator reached 49% on the first watchdog update because the slew limit still applied. A replacement controller restored control. The supervisor then instructed that process to close its TCP socket and hold it closed. The watchdog acted again after two updates, and fresh commands cleared it after reconnection.

Run `python3 -m cooling.resilience --period 5` for the real-cadence demonstration. The automated test repeats the same failure and recovery sequence with a shorter period.

[Independent-process observations](https://github.com/messlem99/datacenter-cooling/blob/main/results/digital-twin/resilience.csv)
