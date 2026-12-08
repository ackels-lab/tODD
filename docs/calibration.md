# Calibrate and verify

Calibrate the assembled device in the same outlet geometry that will be used in the experiment. Keep the hardware revision, software/Trial Bank version and measurement settings with every result. The reference values below are comparison points, not acceptance limits for every build.

## 1. Inlet and carrier settings

1. Record the device revision, odour-bottle and valve map, outlet tubing material/inner diameter/length, odour-bottle contents, flow sensor and PID models, and the date.
2. Position the outlet and flow sensor as they will be used during the experiment. Check the air path and fittings for leaks using the approved lab procedure.
3. Set the inlet pressure to approximately **0.05 MPa**. The reported operating range for the reference configuration is **0.04–0.06 MPa**; confirm that this applies to the fitted hardware revision. The reference carrier flow is approximately **0.2 L/min**. Record the gauge reference and reading, then measure the actual carrier flow.
4. Record the measurement geometry and sensor range/response time. Keep this configuration unchanged during channel matching and the reference-pulse recording.

## 2. Match odour and blank flows

1. Connect the calibrated flow sensor at the documented outlet measurement point. Keep the outlet tubing and sensor position unchanged throughout calibration; record the sensor and averaging window.
2. Load the calibration Trial Bank for the installed PulseBoy version. Use ten **100 ms** pulses with **500 ms inter-pulse intervals**, as in the reference procedure. Record how the installed Trial Bank implements the interval.
3. Keep carrier flow and measurement geometry fixed. Run the sequence on each valve individually and record its measured flow.
4. Adjust the manual regulator for each odour bottle, repeating the measurement after each adjustment. Measure its paired blank with the same sequence and metric, then adjust the blank flow until it is comparable to the odour flow.
5. Repeat for every odour/blank pair. Record the individual flows, blank fill, regulator settings and flow difference; do not change the carrier setting while matching channels.
6. Test complementary switching with the blank supplying the baseline stream and the odour channel replacing it during each pulse. Record outlet flow in both states and repeat measurements after any adjustment.
7. Apply the lab's documented flow-match criterion, taking sensor accuracy and response time into account. If no criterion has been approved, record the measured difference and leave the pair unqualified rather than calling it matched.

## 3. Record a reference pulse

1. Place the PID inlet approximately **1 cm** from the outlet, as in the reference setup. Record the exact distance, orientation, PID gain and aspiration/flow setting. Keep the final manifold-to-outlet tubing unchanged.
2. Create or load a versioned calibration Trial Bank with the reference sequence from section 2: one odour/blank pair, ten 100 ms pulses with 500 ms inter-pulse intervals, fixed order and no randomisation. Record the Trial Bank name/version and selected channels.
3. Record the valve command and PID voltage simultaneously on a common time base. The reference acquisition sampled both at **10 kHz**. Save the unprocessed data and note the acquisition channel names, sampling rate and any filtering.
4. Inspect the command and PID trace together. Each commanded opening should have a corresponding PID response; check for missing or extra command edges, unstable baseline, irregular pulse shape and recovery toward baseline before the next pulse. Repeat the run if the record is ambiguous, and document the reason.
5. For latency comparisons, define chemical onset as the first crossing of **10% of the baseline-corrected peak amplitude**, measured relative to the recorded valve-command edge. Treat PID voltage as a relative signal unless an odorant-specific calibration is available.
6. Save the trace with the recorded settings and measurement notes. Before using the setup, confirm the team's acceptance limits for flow matching, pulse repeatability and baseline recovery. The paper's Figure 3 discusses how pulse kinetics change across conditions; it does not replace the reference trace for this build.

The repository does not yet include a completed calibration Trial Bank or a measured command/PID reference trace. Add the versioned Trial Bank and a representative measured trace with its settings when releasing a validated build.

## 4. Pre-experiment check and recalibration

Before each experiment session, run the reference Trial Bank with the same outlet geometry, channel pair, detector position and acquisition settings as the saved reference. Confirm that each valve command produces a PID response and that the baseline returns between pulses. Save the new command and PID trace with the session record; investigate a missing response, changed pulse shape or unstable baseline before collecting experimental data.

Repeat the channel-by-channel flow calibration after changing the pressure or fluidic configuration, replacing a valve, odour bottle, screen or tubing, changing the outlet geometry, or when flow or PID output changes. No calendar-based interval is specified; agree and record one for the laboratory's use.
