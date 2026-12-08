# Connect PulseBoy

Use the PulseBoy release paired with the hardware revision. Install it following that release's instructions and use its supported Python and DAQ driver versions. The manuscript describes a Python 3.11 implementation and an NI-9403 module in a cDAQ-9174 chassis. The documentation site's Python environment is independent of the instrument software.

## Map and test channels

1. Record each reservoir, valve, PCB output and digital output in a channel map.
2. In PulseBoy's **Valve Bank**, configure the outputs used by the setup. Assign blank channels to their odour partners and record any auxiliary TTL outputs.
3. Preview a single-channel command. Check which outputs are active at baseline, during delivery and after the trial. Briefly actuate one valve at a time and verify the physical channel.
4. Save the verified mapping with the setup record. For externally triggered protocols, record the trigger and valve command using the acquisition system before measuring odour timing.

PulseBoy represents valve and auxiliary outputs as digital sequences. Preview and save each trial configuration in a **Trial Bank** along with its repeat and randomisation settings. Verify actual output edges on the configured hardware when timing matters. The programmed command grid describes the digital sequence, while a PID recording characterises the chemical stimulus.

**Release check.** Add the versioned installation link, driver and operating-system requirements, and verified instructions for selecting the I/O device, restoring a saved mapping and testing trigger edge and polarity.
