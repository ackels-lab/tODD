# Connect PulseBoy

> **PulseBoy source code:** [Open the PulseBoy GitHub repository](https://github.com/ackels-lab/PulseBoy).

## Install PulseBoy

The public repository currently has no packaged release, installation guide or pinned dependency list. The steps below identify what to prepare, but a fresh install must use the exact environment validated by the lab.

1. **Confirm the lab setup.** The reference configuration described in this manual uses Python 3.11, an NI-9403 module and a cDAQ-9174 chassis. The PulseBoy repository does not state supported Python or NI-DAQmx versions, so use versions confirmed to work with the lab's hardware.
2. **Install NI software.** Install a compatible NI-DAQmx driver for the cDAQ chassis and NI-9403 module. Confirm that the chassis and module are recognised in NI Measurement & Automation Explorer (NI MAX).
3. **Get the source code.** Clone the repository or download its source from GitHub:

   ```text
   git clone https://github.com/ackels-lab/PulseBoy.git
   cd PulseBoy
   ```

4. **Prepare the Python environment.** The current GUI entry point imports `PyQt5`, `numpy`, `PyPulse` and `daqface.DAQ`. The repository does not pin or install these dependencies, and its source contains developer-specific Windows paths for external code. Use the lab-validated package versions and ensure those external modules resolve before launch; a clean clone is not yet a reproducible installation.
5. **Launch the GUI.** From the repository folder, run `python Controllers/main.py`. Record the repository commit, Python version, dependency versions, NI-DAQmx version, output device and hardware revision used.

The software repository is separate from the Python environment used to build or preview this documentation.

## Configure hardware

In **Hardware**, select the digital-output device and configure its sample frequency, clock and trigger using the installed release's settings. Configure **Global Parameters** for trial timing, randomization and blank-valve selection; **Experiment** for stimulus design; and **Data** for recording and storage. Interface labels can vary between releases. Complete the physical channel test below before saving or running an experimental Trial Bank.

## Map and test channels

1. Record each odour bottle, valve, PCB output and digital output in a channel map.
2. In PulseBoy's valve configuration, select the outputs used by the setup. Assign blank channels to their odour partners and record any auxiliary TTL outputs. The supplied board BOM labels 16 valve connectors `VALVE0`–`VALVE15`; map them to the actual valves by testing each output rather than assuming matching numbering.
3. Preview a single-channel command. Check which outputs are active at baseline, during delivery and after the trial. Briefly actuate one valve at a time and verify the physical channel.
4. Save the verified mapping with the setup record. For externally triggered protocols, record the trigger and valve command using the acquisition system before measuring odour timing.

## Stimulus design

PulseBoy represents valve and auxiliary outputs as digital sequences. Define stimulus pulses by their delay and duration, or define trains by pulse width and interval or by frequency and duty cycle. Save each trial configuration in a **Trial Bank** with its repeats, ordering and randomization settings. Verify actual output edges on the configured hardware when timing matters. The programmed command grid describes the digital sequence, while a PID recording characterises the chemical stimulus.

Pair each odour channel with a blank channel for flow compensation. If the installed release provides **Invert blank off state**, assign the same sequence to the blank and enable this option so the blank command complements the odour command. Inspect both output sequences and measure outlet flow before using this setting. Liquid dilution controls the source concentration; air-phase dilution using an odour/blank pair can make finer adjustments, while larger changes are made by preparing a different liquid dilution. Measure the delivered signal with the PID rather than treating liquid dilution as the outlet concentration.

## Plume replay

Import the plume's temporal activation sequence from a MATLAB `.mat` file. Check the file format required by the installed release, then preview the imported sequence before assigning it to the odour and paired blank outputs. Set and record the time base, replay duration, repeats and `target_max` threshold; activations below that threshold are omitted. Keep the original file and the sequence used for replay.

If pulse shattering is enabled, record its frequency and duty cycle separately from the plume sequence. Values of 100–500 Hz and 50% duty cycle are examples, not validated defaults. Check the executed valve edges, repeat the replay to compare command timing, and record the PID response on the same time base.

Record the installed PulseBoy commit and verify the actual device mapping, trigger settings and blank behavior on the connected hardware.
