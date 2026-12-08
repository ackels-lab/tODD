# Connect PulseBoy

## Install and configure

1. Select the PulseBoy release paired with the hardware revision. Install it using the release's instructions and its supported Python and NI-DAQ driver versions. The reported setup uses Python 3.11, an NI-9403 module and a cDAQ-9174 chassis; the documentation site's Python environment is separate from the instrument software.
2. In **Hardware**, select the digital-output device and configure its sample frequency, clock and trigger using the installed release's settings.
3. Record the software release, Python and DAQ driver versions, output device and hardware revision with the setup.
4. Complete the physical channel test below before saving or running an experimental Trial Bank.

Configure **Hardware** for the digital-output device, sample frequency, trigger and clock; **Global Parameters** for trial timing, randomization and blank-valve selection; **Experiment** for stimulus design; and **Data** for recording and storage. Interface labels can vary between releases.

## Map and test channels

1. Record each reservoir, valve, PCB output and digital output in a channel map.
2. In PulseBoy's valve configuration, select the outputs used by the setup. Assign blank channels to their odour partners and record any auxiliary TTL outputs. The supplied board BOM labels 16 valve connectors `VALVE0`–`VALVE15`; map them to the actual valves by testing each output rather than assuming matching numbering.
3. Preview a single-channel command. Check which outputs are active at baseline, during delivery and after the trial. Briefly actuate one valve at a time and verify the physical channel.
4. Save the verified mapping with the setup record. For externally triggered protocols, record the trigger and valve command using the acquisition system before measuring odour timing.

## Stimulus design

PulseBoy represents valve and auxiliary outputs as digital sequences. Define stimulus pulses by their delay and duration, or define trains by pulse width and interval or by frequency and duty cycle. Save each trial configuration in a **Trial Bank** with its repeats, ordering and randomization settings. Verify actual output edges on the configured hardware when timing matters. The programmed command grid describes the digital sequence, while a PID recording characterises the chemical stimulus.

Pair each odour channel with a blank channel for flow compensation. If the installed release provides **Invert blank off state**, assign the same sequence to the blank and enable this option so the blank command complements the odour command. Inspect both output sequences and measure outlet flow before using this setting. Liquid dilution controls the source concentration; air-phase dilution using an odour/blank pair can make finer adjustments, while larger changes are made by preparing a different liquid dilution. Measure the delivered signal with the PID rather than treating liquid dilution as the outlet concentration.

## Plume replay

Import the plume's temporal activation sequence from a MATLAB `.mat` file. Check the file format required by the installed release, then preview the imported sequence before assigning it to the odour and paired blank outputs. Set and record the time base, replay duration, repeats and `target_max` threshold; activations below that threshold are omitted. Keep the original file and the sequence used for replay.

If pulse shattering is enabled, record its frequency and duty cycle separately from the plume sequence. Values of 100–500 Hz and 50% duty cycle are examples, not validated defaults. Check the executed valve edges, repeat the replay to compare command timing, and record the PID response on the same time base.

The [PulseBoy repository](https://github.com/ackels-lab/PulseBoy2) contains the software. Record the installed release and verify the actual device mapping, trigger settings and blank behavior on the connected hardware.
