# tODD construction and operating manual

The temporal Odour Delivery Device (tODD) generates programmable odour pulses, trains and plume-derived patterns. Separate reservoirs supply independent odour channels to a valve manifold. A continuous carrier stream transports odour to the outlet. Optional flow-matched blank channels exchange blank air for odorised air during stimulation. PulseBoy configures the valve commands, Trial Banks and auxiliary synchronisation signals.

This manual takes you from the parts list to the first measured odour pulse. The companion paper reports the measured performance and analysis behind the benchmark figures. This manual gives the assembly, configuration and verification steps needed at the bench.

**Status.** This is a working manual. Items marked **Release check** require confirmation against the hardware, software or supporting files before use as assembly specifications.

![Pneumatic overview of the tODD](assets/flow-diagram.png)

*Air supply, odour delivery and valve control. Use the released pneumatic drawing to identify ports on the specific hardware revision.*

## First build

1. Identify the [parts, drawings and compatible versions](parts.md).
2. [Assemble the pneumatic and control modules](assembly.md).
3. [Connect PulseBoy and verify the channel map](pulseboy.md).
4. [Match channel flows and record a reference pulse](calibration.md).
5. [Load and review a stimulus protocol](operation.md) before connecting the outlet to the experimental setup.
