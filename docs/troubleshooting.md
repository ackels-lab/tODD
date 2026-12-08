# Maintenance and troubleshooting

Follow the hardware release's cleaning instructions for parts in the odour path. Keep a record of the reservoirs, tubing and odorants used. Recheck channel flows and the reference pulse after replacing tubing, changing the outlet geometry or servicing a valve.

| Observation | Checks |
| --- | --- |
| Valve command without a PID response | Verify the physical channel map, valve actuation, reservoir routing, carrier flow and PID settings. |
| Residual PID signal between pulses | Measure a blank pulse, then check for carry-over in the reservoir or tubing and compare the decay with a longer inter-pulse interval. |
| Outlet flow changes at valve transitions | Verify complementary commands and measure flows from the paired channels separately. Check the carrier setting and fittings. |
| Unexpected timing or jitter | Record the physical command edges, trigger and PID trace together. Check the configured output path and downstream geometry before modifying the stimulus. |
| Example Trial Bank cannot be loaded | Check its PulseBoy version, dependencies and channel assignments against the installed release. |

**Release check.** Add approved cleaning agents, component-specific procedures and the conditions requiring reservoir, tubing or valve replacement.
