# Connect PulseBoy

> **PulseBoy software:** [Open the public PulseBoy repository](https://github.com/ackels-lab/PulseBoy).

PulseBoy's GUI defines valve stimuli, arranges them into trials, previews the requested digital commands and passes them to the DAQ layer. It does not simulate the valve driver, pneumatic transit or PID response: a command preview is not evidence that an odour pulse reached the outlet.

## Install and qualify PulseBoy

The public source is useful for inspecting and adapting the software, but it is not yet a reproducible installation. At the repository revision inspected for this manual, PulseBoy has no dependency lock or installation guide. Its entry point also appends developer-specific Windows paths. The current public source commit is [`5ea5a43`](https://github.com/ackels-lab/PulseBoy/tree/5ea5a43d41943883894bf0c784206028120fe6a4); this is a source snapshot, not a lab-validated release.

`Controllers/main.py` directly imports `PyQt5`, `numpy`, `PyPulse` and `daqface`. This is not a complete list of transitive dependencies, and compatible package versions have not been verified or pinned. The public upstream source repositories for the two external modules are [PyPulse](https://github.com/RoboDoig/pypulse/tree/c554f9dd8d0ee12b1852de030a3f417dee183f12) and [daqface](https://github.com/RoboDoig/daqface/tree/052b479fe35bc8e0d06eab0900f63b5df7545439).

1. Install the NI-DAQmx software required by the cDAQ chassis and NI-9403. Record the NI-DAQmx version and verify that the chassis and module appear in NI Measurement & Automation Explorer (NI MAX).
2. In PowerShell, clone the repositories and check out the documented commits:

   ```powershell
   git clone https://github.com/ackels-lab/PulseBoy.git
   git clone https://github.com/RoboDoig/pypulse.git
   git clone https://github.com/RoboDoig/daqface.git
   git -C PulseBoy checkout 5ea5a43d41943883894bf0c784206028120fe6a4
   git -C pypulse checkout c554f9dd8d0ee12b1852de030a3f417dee183f12
   git -C daqface checkout 052b479fe35bc8e0d06eab0900f63b5df7545439
   ```

   Keep the three folders in a common parent directory when making the import paths available.
3. Before launch, replace the hard-coded `sys.path` entries in `Controllers/main.py` with the actual local paths to PulseBoy and PyPulse, and make the parent directory containing `daqface` importable. The current source's paths point to a developer's Windows account and will not work on a clean checkout.
4. Install Python package dependencies only from a lab-tested environment specification. The public repositories do not pin Python, NI-DAQmx or the Python package versions; do not assume a particular Python version is compatible until it has been tested with the DAQ hardware.
5. Once the lab has tested a clean installation on a second computer, record the Python version, package versions, NI-DAQmx version, and exact Git commits here. Do not describe the installation as reproducible until that test succeeds.

**Check the blank-inversion dependency before use:** PulseBoy's public `main.py` calls `PyPulse.PulseInterface.make_pulse` with an `invert_chan_list` argument, but the linked PyPulse commit's `make_pulse` function does not accept that argument. This source pair may fail when blank inversion is enabled. Confirm the preview and run a test with the installed, compatible software before relying on the feature.

## Configure the hardware and interface

The GUI groups setup and experiment work into **Hardware**, **Global Parameters**, **Experiment** and **Data** controls, with a plot preview for the selected trial.

1. In NI MAX, identify the actual chassis name and module slot. Record them exactly; names vary by installation.
2. In **Hardware**, configure the DAQ device and lines using the actual NI MAX names and the wiring plan for this build. The source fields include `digital_dev`, `digital_channels`, `analog_dev`, `analog_channels`, `samp_rate`, `sync_clock`, `trigger_source` and `control_carrier`. No tested tODD hardware configuration is included with the public source.
3. Set `samp_rate` to the required rate in samples per second. The manuscript reference acquisition used 10 kHz, but confirm that the selected NI hardware and acquisition configuration support the rate.
4. In **Global Parameters**, set global onset and offset, overall repetitions and trial-order options as required. These global timings apply in addition to the onset and offset set on an individual valve.
5. Save the settings using PulseBoy's configuration command. The source stores hardware, global and export settings separately in a local `params.config`; it is not included in the public Trial Banks. Keep a copy with the experiment record, and do not treat it as a substitute for the physical channel map.
6. In **Data**, set the export folder and suffix. Confirm the destination is writable and use a unique suffix for each run.

## Map and test the valve outputs

Do the first powered test only after [assembly](assembly.md) is complete and the correct board-revision D-sub-to-DAQ wiring map is available. The released board files identify `VALVE0` through `VALVE15`, but do not identify their NI-9403 digital lines. The board label, NI-DAQ line number and PulseBoy row number are separate identifiers; do not assume they match.

1. Set the outlet to the test position and use clean air. Add one `Simple` valve to a test trial and configure one clean 100 ms pulse with shattering off.
2. Run only the selected test trial. Observe which physical valve actuates.
3. Record the odour-bottle or blank label, physical valve, PCB connector (`VALVE#`), NI-DAQ line, PulseBoy row, device name and relevant settings. Repeat one output at a time until every installed valve is mapped.
4. If testing complementary switching, identify the blank output row(s) in the blank-inversion control and inspect the preview for opposite odour and blank states. Because the public source commits have the API mismatch noted above, do not rely on inversion until it works in the installed environment.
5. Save the verified mapping with the local configuration. A Trial Bank alone does not contain this hardware map.

The public board release lacks the D-sub-to-DAQ line list needed to fill in a truthful numeric channel example. Add that wiring map to the hardware release, then record one tested bottle-to-software example here.

## Program valve stimuli

Each valve added to a trial has its own stimulus type and timing values. Multiple valves can be placed in the same trial to create paired blank/odour commands or overlapping odour channels. Use the preview to check the digital sequence and channel order before execution.

### Simple pulses and trains

In the `Simple` valve settings, choose one of two timing modes:

- **From Values:** enter `pulse_width` and `pulse_delay`. The width is the open time; the delay is the off-gap before the next opening, not a delay from trial onset. For example, `pulse_width = 0.1` s and `pulse_delay = 0.5` s gives 100 ms openings with 500 ms off-gaps, or 600 ms between command onsets. Choose either a repetition count or a total length.
- **From Duty:** enter the pulse frequency and duty fraction. Duty is the fraction of each cycle for which the valve command is open: 1 is continuously open and 0 is closed. Choose either a repetition count or a total length.

Set each valve's `onset` and `offset` for its timing relative to the trial. Use zero onset/offset when testing the basic pulse timing. Set the valve to a clean pulse when no shattering is wanted. The plotted preview lets you check pulse count, timing, per-valve offsets and any overlaps before running.

### PWM and pulse shattering

PWM specifies a duty fraction within each repeating cycle. In `Simple` shatter mode, PulseBoy combines the underlying frequency/duty pattern with a second square-wave pattern specified by `shatter_frequency` and `shatter_duty`. The PyPulse implementation requires the shatter frequency to be at least as high as the underlying pulse frequency.

The supplied PulseBoy notes describe 100–500 Hz and 0.5 duty as example shatter settings. Treat these as settings to evaluate, not as a validated operating range or valve thermal rating for every tODD build. Check the command preview and measure the PID response; interrupt prolonged or high-frequency runs if the valves warm, and record the actual duty and run duration.

For `Plume` mode, the current widget exposes `shatter_frequency` but not a separate `shatter_duty` field; the imported plume envelope sets the PWM duty. Do not assume the `Simple` shatter controls apply identically to plume playback.

## Blank-channel flow compensation

During baseline, the blank stream is open; during odour delivery, the paired odour stream replaces it. Flow matching is intended to keep total outlet flow similar in these two states.

PulseBoy provides an **Invert blank off state** control. The intended workflow is to assign the blank valve the same temporal sequence as its odour partner, designate the blank output in the inversion control, and verify in the preview that the two command traces are complementary. Alternatively, define the blank valve's timing independently and check that it closes whenever the odour valve opens and opens during baseline. The same complementary approach can be used with a plume sequence. Confirm the installed PulseBoy/PyPulse versions support inversion before using it; otherwise program and verify the blank waveform explicitly. After the command check, measure baseline and stimulus outlet flow as described in [Calibrate and verify](calibration.md).

## Build, order and save Trial Banks

A Trial Bank is the queue of named trials that PulseBoy executes. Each trial contains its valve definitions and timing parameters; it does not, by itself, identify the physical valve wiring or include the separate `params.config`.

1. Add the required valve definitions to a trial, set its name and inspect the preview.
2. Add the trial to the bank. Select a trial to edit or preview it; use the trial controls to update, remove or move it in the queue.
3. Choose the intended fixed order or randomization/repetition options. If using group-based randomization, define and check the groups before running.
4. Save the bank as a `.trialbank` file, then reload it once and verify the trial names, order, channel assignments and preview. Preserve the exact bank with the local `params.config`, channel map and software commit.
5. For plume banks, the saved MAT-file path may be specific to the computer that created the bank. Re-select the file after moving the bank and confirm that the plume preview is regenerated.

The public [Trial Banks folder](https://github.com/ackels-lab/PulseBoy/tree/5ea5a43d41943883894bf0c784206028120fe6a4/TrialBanks) contains examples, including [`8ValveTest.trialbank`](https://github.com/ackels-lab/PulseBoy/blob/5ea5a43d41943883894bf0c784206028120fe6a4/TrialBanks/8ValveTest.trialbank) and [`PWMTest.trialbank`](https://github.com/ackels-lab/PulseBoy/blob/5ea5a43d41943883894bf0c784206028120fe6a4/TrialBanks/PWMTest.trialbank). Inspect their channel assignments and settings before use; they are not validated against this eight-valve tODD wiring.

## Plume replay

PulseBoy's `Plume` valve type imports a MATLAB `.mat` file containing a numeric variable named `plume`. Enter the sampling rate of the source data in `data_fs` (samples per second); the example file name is not enough to determine this value. The repository includes [`AT50_plume 050.mat`](https://github.com/ackels-lab/PulseBoy/blob/5ea5a43d41943883894bf0c784206028120fe6a4/TestData/example_plumes/busy/AT50_plume%20050.mat), but its source sampling rate must be established from the file's metadata before replay.

At the linked [PyPulse source revision](https://github.com/RoboDoig/pypulse/blob/c554f9dd8d0ee12b1852de0300f63b5df7545439/PulseGeneration.py), plume processing resamples the data to the PulseBoy output rate, clips negative values, normalizes the envelope and scales it by `target_max` before using it as a PWM duty fraction. Thus `target_max = 0.5` caps the largest duty value at 50%; it does **not** threshold or discard lower-amplitude plume events. This is a command-generation example, not a 50% odour concentration or a validated delivery setting. Set `shatter_frequency`, the odour/blank channels and per-valve onset/offset, then inspect the preview.

The public repository has plume MAT files but no clearly matched plume-replay Trial Bank. A portable bank, known source sampling rate and measured command/PID trace are still needed for a fully repeatable replay example.

## Run and record an experiment

1. Load and inspect the Trial Bank. Verify hardware names, channel map, trial order, repeats, global onset/offset and output folder before starting the queue.
2. For externally triggered trials, configure `trigger_source` and `sync_clock` from the hardware plan. Verify the trigger input, valve command and any synchronization output on the acquisition system; PulseBoy settings alone do not establish the physical TTL wiring.
3. Save the Trial Bank and `params.config` before acquisition. Record the PulseBoy/PyPulse/daqface commits, NI-DAQmx version, device names, channel map, randomization settings and run identifier.
4. After the run, preserve the command export and the synchronized analog/PID acquisition. At the linked PulseBoy source, the export saves generated `pulses` and their time vector `t`; the acquired analog data is not included in that export. Do not treat the command MAT file as a PID trace.

The available source does not establish that all trial order, randomization state, timestamps, hardware settings and analog recordings are automatically saved together. Record and retain these items explicitly so another operator can reconstruct the session.
