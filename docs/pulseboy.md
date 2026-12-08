# Connect PulseBoy

> **PulseBoy software:** [Open the public PulseBoy repository](https://github.com/ackels-lab/PulseBoy).

## Install and qualify PulseBoy

The public source is useful for inspecting and adapting the software, but it is not yet a reproducible installation. At the repository revision inspected for this manual, PulseBoy has no dependency lock or installation guide. Its entry point also appends developer-specific Windows paths. The current public source commit is [`5ea5a43`](https://github.com/ackels-lab/PulseBoy/tree/5ea5a43d41943883894bf0c784206028120fe6a4); this is a source snapshot, not a lab-validated release.

`Controllers/main.py` directly imports `PyQt5`, `numpy`, `PyPulse` and `daqface`. This is not a complete list of transitive dependencies, and compatible package versions have not been verified or pinned. The public upstream source repositories for the two external modules are [PyPulse](https://github.com/RoboDoig/pypulse/tree/c554f9dd8d0ee12b1852de030a3f417dee183f12) and [daqface](https://github.com/RoboDoig/daqface/tree/052b479fe35bc8e0d06eab0900f63b5df7545439). PulseBoy imports `PyPulse.PulseInterface` and `daqface.DAQ`; it does not install these modules itself.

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

## Configure and test the valve outputs

Do the first powered test only after [assembly](assembly.md) is complete and the correct board-revision D-sub-to-DAQ wiring map is available. The released board files identify `VALVE0` through `VALVE15`, but do not identify their NI-9403 digital lines. The board label, NI-DAQ line number and PulseBoy row number are separate identifiers; do not assume they match.

1. In NI MAX, identify the actual chassis name and module slot. Record those names exactly; they vary between installations.
2. In PulseBoy's **Hardware** settings, enter the device fields used by the source: `digital_dev`, `digital_channels`, `analog_dev`, `analog_channels`, `samp_rate`, `sync_clock` and `trigger_source`. Use the actual NI MAX names and the wiring/acquisition plan for this build; the public source does not supply a tested tODD configuration.
3. Set up one `Simple` valve with one clean, 100 ms pulse and no shattering. Direct the outlet to the test position, use clean air, and run only one selected output.
4. Observe which physical valve actuates. Record the odour-bottle or blank label, valve, PCB connector (`VALVE#`), NI-DAQ line, PulseBoy output row, device name and PulseBoy settings. Repeat one output at a time until every installed valve is mapped.
5. For a complementary pair, identify the blank output row(s) in PulseBoy's blank-inversion control and verify in the preview that odour and blank commands switch in opposite states. Save the verified mapping and the local PulseBoy hardware configuration with the build record. A Trial Bank alone does not contain this hardware map.

The public board release lacks the D-sub pin-to-DAQ line list needed to fill in a truthful numeric channel example. Add that wiring map to the hardware release, then record one tested bottle-to-software example here before publishing the manual as a complete build guide.

## Trial Banks and recorded settings

PulseBoy's `.trialbank` files store trial pulse definitions. The main program stores hardware, global timing and export settings separately in a local `params.config` file, which is not included with the Trial Bank examples. Keep the Trial Bank, hardware configuration, channel map and source commits together when sharing a procedure.

The public [Trial Banks folder](https://github.com/ackels-lab/PulseBoy/tree/5ea5a43d41943883894bf0c784206028120fe6a4/TrialBanks) contains usable examples, including [`8ValveTest.trialbank`](https://github.com/ackels-lab/PulseBoy/blob/5ea5a43d41943883894bf0c784206028120fe6a4/TrialBanks/8ValveTest.trialbank) and [`PWMTest.trialbank`](https://github.com/ackels-lab/PulseBoy/blob/5ea5a43d41943883894bf0c784206028120fe6a4/TrialBanks/PWMTest.trialbank). Inspect their channel assignments and settings in the installed software before use; they are not validated against this eight-valve tODD wiring.

## Plume replay

The PulseBoy repository includes [MATLAB plume examples](https://github.com/ackels-lab/PulseBoy/tree/5ea5a43d41943883894bf0c784206028120fe6a4/TestData/example_plumes), including [`AT50_plume 050.mat`](https://github.com/ackels-lab/PulseBoy/blob/5ea5a43d41943883894bf0c784206028120fe6a4/TestData/example_plumes/busy/AT50_plume%20050.mat). The PyPulse plume code expects the file to contain a numeric variable named `plume`; enter the source sampling frequency in PulseBoy's `data_fs` field. The `data_fs` value is in samples per second and must come from the plume's source metadata.

The current PyPulse plume implementation loads `plume`, resamples it to the PulseBoy output sample rate, clips negative values, normalizes the values, and uses them as pulse duty values. `target_max` scales the maximum duty fraction; it is not a threshold that removes low-amplitude portions of the input. For a command-preview example, set `target_max` to `0.5`; the largest generated duty value will be 50%. This is a software example only, not a validated odour concentration or delivery setting. Set `target_max` as a fraction from 0 to 1, set `shatter_frequency` in Hz, and preview the resulting digital command. The source implementation is visible in [PyPulse's `PulseGeneration.py`](https://github.com/RoboDoig/pypulse/blob/c554f9dd8d0ee12b1852de030a3f417dee183f12/PulseGeneration.py).

The `.trialbank` stores the selected MAT file path, which may be specific to the computer that created it. Re-select the MAT file after moving the bank to another computer. The public repository has MAT plume examples but no clearly matched plume-replay Trial Bank. A versioned bank that references a public example file still needs to be added before the replay can be repeated from the repository alone.

## Command and PID data

The current PulseBoy source saves generated valve commands (`pulses`) and their time vector (`t`) to a MAT file. Although the program acquires analog input data during a run, the current export does not include that analog data. Therefore, a saved command file is not a measured PID trace. Capture the PID voltage and valve command with a synchronized acquisition method, or update and validate the PulseBoy export, then save the raw data and acquisition settings alongside the Trial Bank.
