# Calibrate and verify

Calibrate the assembled device in the same outlet geometry used for experiments. Complete [Connect PulseBoy](pulseboy.md) first so the physical valves, board connectors and software outputs have a verified mapping. Save the build revision, channel map, Trial Bank, software settings and measurement files together.

The settings below describe a reproducible procedure, not validated acceptance limits. Use the same outlet tubing, sensor position and acquisition settings for each comparison. The paper's Figure 3 shows how pulse kinetics change across experimental conditions; the manual procedure here checks one reference condition on the rig.

## Set inlet and carrier flow

1. Record the device revision; odour-bottle, valve, board and PulseBoy channel map; outlet tubing material, inner diameter and length; flow sensor and PID models; and date.
2. Position the outlet and flow sensor at the designated measurement point. Check the air path and fittings for leaks using the laboratory's approved method.
3. Set inlet pressure to approximately **0.05 MPa**. The reported reference range is **0.04–0.06 MPa**; confirm that range is appropriate for the fitted hardware. Set carrier flow to approximately **0.2 L/min** and measure the actual flow. Record which gauge and flowmeter were used.
4. Record the measurement geometry, sensor range and response time. Keep the pressure, carrier flow, outlet and sensor position unchanged during channel matching and reference-pulse measurement.

## Match odour and blank flows

At baseline, the paired blank stream is open; during a stimulus, the odour stream replaces it. Matching the two channel flows is intended to keep total outlet flow similar between these states. Keep carrier flow fixed during matching. For a finer air-phase dilution adjustment, change the odour and blank flow settings together while keeping them matched, then remeasure both states. This adjustment changes the odour stream relative to the carrier; do not infer delivered concentration from regulator settings alone.

1. Connect the calibrated flow sensor at the documented outlet point. Keep outlet tubing and sensor placement unchanged, and record the sensor and averaging window.
2. Use the verified valve map from PulseBoy. For the `Simple` pulse, select values and repeats, set `pulse_width = 0.1` s, `pulse_delay = 0.5` s, and `repeats = 10`; select a clean pulse with no shattering and use zero onset and offset. In this mode, `pulse_delay` is the off-gap, so command onsets are **600 ms** apart. This defines the procedure; it is not a claim that an existing public calibration Trial Bank implements it. Confirm the installed version's preview shows ten **100 ms** openings before running.
3. Measure each odour path and its paired blank using the same flow-sensor placement and averaging method. Keep the carrier flow fixed. Record channel labels, settings and measured flows.
4. Adjust the manual regulator for one path at a time, then repeat both odour and blank measurements. Continue until the pair meets the laboratory's documented flow-match criterion.
5. Record the absolute difference and percentage difference for each pair. Calculate percentage difference as `100 × |odour flow − blank flow| / mean(odour flow, blank flow)`. If no acceptance criterion has been approved, report the measured values without calling the pair qualified.
6. Check the baseline and stimulus states by measuring outlet flow with the blank and odour commands active, respectively. Recheck after any regulator or carrier adjustment.

## Record a reference pulse

Use one prepared odour/blank pair and the detector position used for the reference measurement. The reference setup reported an Aurora miniPID200 approximately **1 cm** from the outlet and a **10 kHz** acquisition rate. Record the exact detector distance, orientation, gain and aspiration setting; do not assume the reference geometry can be recreated if the detector or outlet has been moved.

1. Create a versioned Trial Bank for one odour/blank pair with ten 100 ms pulses, a 500 ms off-gap (600 ms onset-to-onset), fixed channel order and no randomisation. Use blank inversion only if the installed PulseBoy/PyPulse versions support it; verify complementary commands in the preview. If inversion is unavailable, define the blank timing explicitly and verify the same complementary pattern. Save the bank after checking the generated command. The public [`calibration1.trialbank`](https://github.com/ackels-lab/PulseBoy/blob/5ea5a43d41943883894bf0c784206028120fe6a4/TrialBanks/calibration1.trialbank) is a historical frequency-series example, not this calibration sequence.
2. Record the valve command and PID voltage simultaneously on a common time base at 10 kHz (PulseBoy's `samp_rate` setting is in samples per second). Confirm the configured NI-DAQ device supports the selected rate. Save the unprocessed data, command and PID channel names, acquisition settings and any filtering. The current public PulseBoy export saves generated command data and time but does not include acquired analog PID data; use a separately verified synchronized acquisition or update PulseBoy's export before treating the output as a paired trace.
3. Plot command and PID voltage against the same time axis. Check for ten command openings, one PID response per opening, stable baseline, consistent pulse shape and baseline recovery before the next pulse. Keep the raw file; do not smooth or baseline-correct it as the only saved copy.
4. For each pulse, calculate baseline as the mean PID voltage in a documented pre-pulse window. Calculate peak amplitude relative to that baseline. Define chemical onset as the first crossing of 10% of that pulse's baseline-corrected peak amplitude. Report onset latency relative to the corresponding valve-command edge.
5. Report pulse-to-pulse variability as the coefficient of variation of the ten baseline-corrected peak amplitudes (`100 × standard deviation / mean`). Quantify baseline recovery as `100 × |mean pre-next-pulse voltage − pre-pulse baseline| / |peak voltage − pre-pulse baseline|`, using a defined pre-next-pulse window. State the windows and any filtering used; do not compare metrics calculated with different windows.
6. Save the Trial Bank, raw synchronized data, annotated plot, channel map and acquisition settings together. Use the laboratory's approved limits for flow matching, latency, amplitude variability and baseline recovery. If no limits exist, report measurements as characterization rather than a pass/fail result.

**Reference data still to add:** the public repository does not contain this ten-pulse calibration Trial Bank, the reference odour preparation details, or a synchronized measured command/PID trace. Add the actual bank, raw data and annotated trace after they have been recorded on the reference rig. Do not substitute a simulated trace or the historical `calibration1` bank.

## Routine check and recalibration

For a routine session check, use a fixed reference geometry. If the PID is normally removed from the outlet, either leave it in a reproducible fixture for the check or run the check before moving the detector or outlet; otherwise the saved geometry and trace are not directly comparable. Run the reference pulse and confirm that all command edges are present, the PID responds, and the baseline recovers. Save the trace with the session record.

Repeat full channel-by-channel flow calibration after changing pressure or fluidic configuration, replacing a valve, odour bottle, screen or tubing, changing outlet geometry, or when flow or PID output changes. Use the reference pulse for requalification after hardware changes. No calendar-based recalibration interval or pass/fail limits are established in the public materials; the lab should set these from repeated measurements on its rig.
