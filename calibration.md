# Calibrate and verify

Calibrate in the geometry used for the experiment. Keep a record of the hardware and software versions, outlet tubing and detector position, pressure, flows, reservoir contents, channel map and date.

## Set pressure and carrier flow

Check fittings and verify the regulated input and carrier flow for the installed configuration. The manuscript reports an inlet pressure setting of approximately 0.05 MPa and a carrier flow of 0.2 L/min for its reference configuration. Record the pressure reference shown by the installed gauge and the actual measured carrier flow.

## Balance odour and blank channels

1. Connect the calibrated flow sensor in the documented measurement geometry.
2. Actuate each channel separately. The manuscript uses ten 100 ms pulses separated by 500 ms intervals. Record the meaning of the interval when creating the calibration Trial Bank.
3. Use the reservoir flow regulator to match the measured flow for each odour channel and its complementary blank. Repeat the measurement after each adjustment. Record the blank fill and the flow metric.
4. Measure outlet flow again with complementary switching enabled. At baseline the blank valve supplies the matched stream. During the stimulus the odour valve replaces that stream. Use the measured residual flow variation to assess the match.

**Release check.** Confirm the pressure reference, interval definition, averaging window and channel-matching acceptance criterion. State the flow sensor range and response time alongside the results.

## Verify a first odour pulse

Position the PID in the intended measurement geometry. The paper's benchmark used an inlet approximately 1 cm from the outlet and recorded PID voltage and the digital command together at 10 kHz. Record PID gain and aspiration, the odorant and nominal liquid dilution, and the distance from manifold to outlet.

Load a single-pulse Trial Bank, inspect the command and deliver repeated pulses. Compare baseline, arrival time, width, peak and clearance across repeats. If using the manuscript convention, define onset as the first crossing of 10% of baseline-corrected peak amplitude and measure latency relative to the recorded valve-command edge. Treat PID voltage as a relative signal unless an odorant-specific calibration is available.

**Release check.** Add the reference-pulse Trial Bank, an example paired command/PID trace and the measurement settings used to produce it.
