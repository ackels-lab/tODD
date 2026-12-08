# Assemble the device

Follow the sequence below: pneumatic layout, odour bottles and lines, valve manifold and outlet, then controller wiring. Use the [parts list](parts.md) for the eight-valve build and the linked files for the matching hardware revision.

The public hardware release does not yet include a revision-labelled, port-by-port pneumatic schematic or a board D-sub-to-DAQ line map. In particular, the BOM lists two pressure regulators and two gauges, but the available assembly illustration does not show where the second pair connects. These drawings are required to complete the pneumatic and electrical routing; do not infer connections from the conceptual figures.

## 1. Air supply and carrier flow

![tODD assembly overview](assets/assembled-todd.png)

*Illustrated layout overview. The drawing shows four bottle lines and is not a port map or a complete depiction of the eight-valve paired build.*

![Pneumatic flow concept](assets/flow-diagram.png)

*Conceptual flow path only; use a revision-labelled pneumatic schematic for port connections.*

1. Mount the water separator and mist separator in the compressed-air line. Mount both pressure regulators and both gauges; their exact branch order and port assignments must come from the matching pneumatic schematic.
2. Connect the compressed-air source to the inlet identified in that schematic. Follow its labelled route through the air-preparation components and regulators; do not use the conceptual figure to infer an unlabelled port.
3. Route the specified supply branches to the eight channel lines and the carrier line. Install one Key Instruments flowmeter and one manual flow regulator on each channel line, plus one flowmeter on the carrier. Keep the carrier path continuously available.
4. Label each inlet, regulator outlet, channel branch and carrier line at both ends. Check the fittings and tubing, then follow the lab's leak-check procedure before setting the operating pressure and flow in [Calibrate and verify](calibration.md).

The eight-channel version uses nine installed Key Instruments flowmeters: one per valve channel and one for the carrier. The [parts list](parts.md#3d-print-files) specifies two five-slot flowmeter holders.

## 2. Odour bottles and lines

1. Fit each VWR 17929288 odour bottle with its matching cap and connect its assigned manual flow regulator to the bottle inlet.
2. Connect the odour-bottle supply line to the regulator. Route the bottle headspace outlet through the screen and PTFE tubing to its assigned valve inlet.
3. Prepare the liquid dilution using the validated procedure for that odorant. Label the bottle with the odorant, solvent, nominal liquid dilution, fill amount and preparation date.
4. Keep every line separate and label both ends consistently. In the eight-valve build, pair the eight valve lines as four odour/blank pairs (for example `O1` with `B1`). When all four pairs are reserved for complementary blank operation, the build provides four independently selectable odour channels.
5. Use a clean-air or solvent-control odour bottle as appropriate for the preparation. Where possible, dedicate an odour bottle and valve path to each odorant or concentration range, especially when conditions differ greatly. Do not infer the delivered vapour concentration from the liquid dilution; measure the outlet signal with the PID.

## 3. Valve manifold and outlet

1. Mount the two four-channel manifold holders and fit one valve in each position. The 16xValve board has capacity for 16 outputs; the eight-valve configuration uses eight of them. Label the valve positions to match the odour/blank channel plan.
2. Connect each labelled odour-bottle line to its assigned valve. Connect the carrier line and common outlet according to the revision-specific pneumatic drawing, then label the outlet and its destination.
3. Keep the outlet tubing short and use the same material, inner diameter and length used during calibration. The reference setup used about 15 cm of tubing downstream of the manifold; record the actual length for this build.
4. Trace each odour and blank line from its odour bottle to the corresponding valve, then trace the common outlet to its destination.

## 4. Controller and wiring

The 16xValve board has 16 driver channels and valve connectors labelled `VALVE0` through `VALVE15`. Its board BOM identifies a DC power jack (`DC1`) and a 37-pin D-sub connector (`DSUB1`). These labels identify the board connectors, not the NI-DAQ digital lines or PulseBoy channel numbers.

1. Mount the board using the [valve-driver board mount](parts.md#3d-print-files). Keep the 24 V DC supply off while making connections.
2. Connect each valve to its documented `VALVE` connector. The public release does not include the connector-to-DAQ pinout; obtain the wiring map for this board revision before connecting the D-sub cable.
3. Connect the 24 V DC supply to `DC1` and the NI-9403 cable to `DSUB1` only after confirming the board's supply polarity, current requirement and cable pinout.
4. Label the installed valves and board connectors. Do not actuate outputs during assembly; perform the powered, one-output-at-a-time test in [Connect PulseBoy](pulseboy.md) after the NI device and line map are configured.

Download the matching [board BOM](assets/hardware/BOM_16xValve.csv), [pick-and-place file](assets/hardware/PickAndPlace_16xValve.csv) and [Gerber and drill files](assets/hardware/Gerber_16xValve.zip) from [Parts and downloads](parts.md#board-files).

When assembly is complete, check that the physical lines and connectors are labelled and that the outlet geometry is recorded. Then go to [Connect PulseBoy](pulseboy.md) to test and document each output. Use that verified channel map as the starting point for [Calibrate and verify](calibration.md).
