# Maintenance and troubleshooting

## Odour bottle use and changeover

Prepare each odour bottle using the validated recipe for its odorant. Record the liquid dilution, solvent, fill amount and preparation date; check the liquid level before a run and replace the preparation according to its approved use period. Do not top up an existing preparation with a different concentration.

Where possible, keep an odour bottle and fluid path assigned to each odorant or concentration range. Between experiments, flush the fluid paths with odour-free air; use a solvent control only when it is appropriate for the odorant and compatible with the wetted materials. Check the PID baseline and run the paired blank before loading a new odorant. If the signal remains above the clean-air baseline, continue the approved flush and inspect the odour bottle, screen and tubing before proceeding.

The supplied documents do not specify maximum odour-bottle fill volumes, replenishment intervals, cleaning agents or purge durations. Establish these values for each odorant and document them in the lab's validated preparation procedure.

## Recalibration and maintenance

Repeat channel flow calibration after changing the pressure or fluidic configuration, replacing a valve, odour bottle, screen or tubing, changing the outlet geometry, or when flow or PID output changes. Inspect tubing and fittings for damage, blockage or persistent odorant carry-over; replace compromised tubing and recheck flow after replacement. For a routine session check, use the fixed reference geometry and pulse described in [Calibrate and verify](calibration.md). If the detector cannot remain in that position, run the check before moving the outlet or detector so the trace remains comparable.

Extended or high-frequency valve operation can warm the valves. The public build materials do not establish a maximum run duration, duty cycle, temperature or cooling interval. Do not treat the single-pulse calibration as a continuous-duty rating; record the pattern and duration actually used and allow the valves to cool if they become warm.

## Troubleshooting

| Observation | Checks |
| --- | --- |
| Weak or absent PID response | Confirm the selected odour channel against the verified channel map, valve actuation, odour-bottle contents, carrier flow, outlet route and PID settings. Compare against the reference pulse using the same detector geometry. |
| Variable outlet flow | Check inlet pressure, fittings for leaks, regulator settings and flow-sensor placement. Repeat the measurement without changing carrier flow. |
| Residual PID signal or suspected contamination | Run the paired blank and clean-air flush. Check the odour bottle, screen and tubing; do not load a new odorant until the PID baseline is stable. |
| Slow onset or recovery | Compare outlet tubing length and inner diameter, detector position and aspiration with the reference setup. Check for carry-over and confirm carrier flow. |
| Valve does not actuate | Check the command at the output, physical channel map and valve connection. Switch off the 24 V supply before inspecting or reconnecting wiring. |
| Unstable PID baseline | Check the clean-air baseline, carrier stability, detector position and aspiration. Compare with the saved reference trace. |
| Outlet flow changes during switching | Verify complementary odour/blank commands and measure both states with the same sensor and time window. Check the carrier setting and fittings. |
| Unexpected timing or jitter | Record trigger, valve command and PID trace on one time base. Check the configured output path and downstream geometry. Separate command timing from chemical onset and PID response time. |
| Example Trial Bank cannot be loaded | Check its PulseBoy release, dependencies and channel assignments against the installed version. |
| Blank inversion raises an error or the preview is not complementary | Confirm that the installed PulseBoy and PyPulse versions are compatible. The linked public snapshots have an `invert_chan_list` API mismatch; until resolved, define the blank sequence explicitly and verify both command traces. |
| Plume preview is empty or errors | Confirm the MAT file contains a numeric `plume` variable, enter the source sampling rate in `data_fs` (samples/s), and reselect the file if its saved path is no longer valid. |
| Pulse count or total run duration is unexpected | Check whether the count is set on each `Simple` valve or in the global trial repetitions, and whether the valve uses pulse repeats or a total length. Inspect the preview before running. |
| Shatter mode fails or produces unexpected timing | Confirm `shatter_frequency` is not lower than the underlying pulse frequency. Check `shatter_duty` for `Simple` mode and verify the resulting command preview. |
