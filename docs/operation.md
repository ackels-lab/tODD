# Run stimuli

Before running a protocol, use the channel map verified in [Connect PulseBoy](pulseboy.md) and check the outlet delivery with the PID using the procedure in [Calibrate and verify](calibration.md). A PulseBoy command preview confirms the requested digital sequence; it does not verify the odour pulse at the outlet. Save each Trial Bank with the PulseBoy version, hardware settings, channel map and measured trace.

## Odour concentration and channel assignment

Where possible, dedicate odour bottles and valve paths to individual odorants or concentration ranges, especially when switching between conditions with large concentration differences. Pair each odour path with a blank path. Liquid-phase dilution changes the preparation concentration. Air-phase dilution can be adjusted by changing the odour and paired blank flow settings together while keeping them matched and the carrier flow fixed. Measure both baseline and stimulus outlet flow after an adjustment. Record the liquid dilution as the preparation concentration; use the PID to characterize delivered output.

## Single pulses and trains

**What it does:** Delivers one odour pulse or a repeated sequence of pulses.

**Set:** Odour and paired blank channels, onset, pulse duration, pulse count, interval or frequency, repeats and randomisation (if used).

**Expected output:** The digital command has the requested number and timing of openings. The PID shows a corresponding response for each pulse and returns toward baseline between pulses.

**Trial Bank:** The [PulseBoy Trial Banks folder](https://github.com/ackels-lab/PulseBoy/tree/5ea5a43d41943883894bf0c784206028120fe6a4/TrialBanks) contains examples. Confirm their channel assignments and settings against the installed device; no validated tODD single-pulse or train bank is currently provided.

## PWM and pulse shattering

**What it does:** PWM sets the valve duty fraction within a repeating cycle. Pulse shattering divides a longer requested command into shorter valve openings.

**Set:** Underlying pulse duration and frequency, PWM duty cycle, shattering frequency and duty cycle, epoch length, odour/blank pair and repeats. Confirm the meanings of these fields in the installed PulseBoy version and inspect the generated command preview.

**Expected output:** The digital command contains the requested edges and duty pattern. The PID may resolve individual openings or show a smoothed envelope, depending on the stimulus and detector response; inspect the measured trace rather than assuming it reproduces the electrical waveform. A 100% underlying duty is a sustained command before any shattering is applied.

**Trial Bank:** [`PWMTest.trialbank`](https://github.com/ackels-lab/PulseBoy/blob/5ea5a43d41943883894bf0c784206028120fe6a4/TrialBanks/PWMTest.trialbank) is a software example, not a validated tODD protocol. Check its channels and settings before use.

## Plume replay

**What it does:** Converts a time-varying plume record into a valve PWM duty envelope, then applies the configured shattering frequency.

**Set:** Select a MATLAB `.mat` file containing a numeric variable named `plume`; enter the source sampling frequency as `data_fs` in samples per second; set `target_max` from 0 to 1 as the maximum duty fraction; set `shatter_frequency` in Hz, the odour/blank outputs, and replay duration/repeats. For a command-preview example, `target_max = 0.5` caps the largest duty value at 50%; this is not a 50% odour concentration or a validated delivery setting. Confirm the generated command preview and reselect the file if the Trial Bank references a path from another computer.

**Expected output:** The normalized, resampled input drives the pulse duty envelope; `target_max` scales its maximum and is not an activation threshold. The PID trace should be measured on the same time base as the executed command to verify delivery. Keep the original MAT file, Trial Bank, command and PID data together.

**Trial Bank:** PulseBoy provides [example plume MAT files](https://github.com/ackels-lab/PulseBoy/tree/5ea5a43d41943883894bf0c784206028120fe6a4/TestData/example_plumes), including [`AT50_plume 050.mat`](https://github.com/ackels-lab/PulseBoy/blob/5ea5a43d41943883894bf0c784206028120fe6a4/TestData/example_plumes/busy/AT50_plume%20050.mat). No matching plume-replay Trial Bank is in the public examples. A checked-in bank with a portable file reference and tested output is still needed for end-to-end reproduction. See [PulseBoy plume setup](pulseboy.md#plume-replay) for file and implementation details.

## Simultaneous delivery

**What it does:** Opens multiple odour channels with defined temporal overlap.

**Set:** Participating channels, onsets, durations, overlap, carrier flow and paired blank configuration. Specify which channels are open in the baseline and stimulus states.

**Expected output:** The command trace shows the intended overlap. A single PID at the common outlet measures the aggregate signal and can verify aggregate timing; it cannot identify each component's contribution. Measure total outlet flow in the intended states and recheck flow matching for each channel combination.

**Trial Bank:** Use the [PulseBoy Trial Banks folder](https://github.com/ackels-lab/PulseBoy/tree/5ea5a43d41943883894bf0c784206028120fe6a4/TrialBanks) to inspect the installed release's examples. No validated simultaneous-delivery tODD bank is currently linked.

## External triggering and TTL

**What it does:** Starts a trial from an external event and/or emits a synchronization pulse for another acquisition system.

**Set:** Trigger device and input line, active edge, trial to execute, output device and line, TTL duration, and acquisition channels. Confirm the physical wiring and NI device names against the local NI MAX setup.

**Expected output:** Record the trigger, valve command, TTL output and PID voltage on one time base. Check trigger-to-command and command-to-chemical-onset delays using the acquisition, not the software preview alone.

**Trial Bank:** Trial Banks define stimulus trials, but do not by themselves establish external-trigger wiring or a TTL line map. No validated tODD external-trigger/TTL bank and wiring example is currently published.

## Complementary blank operation

During baseline, open the blank stream; during a stimulus, switch to its paired odour stream. In PulseBoy, assign the pair the same sequence and enable **Invert blank off state** if that option exists in the installed release. Preview both commands to verify complementary switching. Measure baseline and stimulus flow and apply the lab's flow-match criterion. After changing channels, regulator settings or stimulus patterns, recheck both flow states.
