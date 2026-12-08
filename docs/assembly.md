# Assemble the device

Assemble the air path first, then fit the reservoirs and valve manifold, and finish with the controller wiring. Keep the inlet air off while connecting the tubing and valves.

## 1. Air supply and carrier flow

![tODD assembly overview](assets/assembled-todd.png)

*System overview showing the air supply, reservoir lines, carrier line, valves and controller.*

![Pneumatic flow concept](assets/flow-diagram.png)

*Simplified flow path from the air source to the odour-delivery outlet.*

1. Mount the two air-preparation units, pressure regulator and gauge in sequence.
2. Connect the compressed-air input to the first air-preparation unit. Route its outlet through the second unit and then through the regulator and gauge.
3. Split the regulated air into reservoir-supply and continuous carrier paths. Feed the eight channel lines from the reservoir-supply path, with one Key Instruments flowmeter per channel and one on the carrier line. Fit a manual flow regulator in each reservoir line; keep the carrier path continuous.
4. Route the carrier line to the valve manifold. Label the input, reservoir-supply and carrier lines at both ends.
5. Check that the fittings are secure and the tubing is clear, then check for leaks before setting the operating pressure and flow in [Calibrate and verify](calibration.md).

Use the [bill of materials](parts.md#bill-of-materials) to identify the air-preparation components and nine channel/carrier flowmeters. The [flowmeter holder](parts.md#3d-print-files) is provided as an STL.

## 2. Reservoirs and odour lines

1. Fit each reservoir with its matching lid and connect a manual flow regulator to the reservoir inlet.
2. Connect the reservoir-supply line to the regulator. Route the reservoir headspace outlet through the screen and PTFE tubing to its assigned valve inlet.
3. Prepare each liquid dilution using the validated procedure for that odorant. Label the reservoir with the odorant, solvent, nominal liquid dilution, fill amount and preparation date; record the same details in the channel map.
4. Keep each channel separate and label both ends of every line with the same channel name. Pair each odour channel with a blank, for example `O1` and `B1`, and use the same labels on the reservoir, tubing and channel record.
5. Use a clean-air or solvent-control reservoir as appropriate for the preparation. Where possible, dedicate a reservoir and valve path to each odorant or concentration range, especially when conditions differ greatly. Do not infer the delivered vapour concentration from the liquid dilution; measure the outlet signal with the PID.

Use VWR 17929288 bottles from the [bill of materials](parts.md#bill-of-materials). The lid/adapter fit and working fill volume have been confirmed.

## 3. Valve manifold and outlet

1. Mount the manifold and valves in the holder. The [3D print files](parts.md#3d-print-files) include the manifold holder, output holder and valve cover.
2. Connect each labelled reservoir line to its assigned valve. Connect the carrier line to the manifold and route the common outlet to the detector or experimental position.
3. Keep the outlet tubing short and use the same material, inner diameter and length used during calibration. The reference setup used about 15 cm of tubing downstream of the manifold; record the actual length for this build.
4. Trace each odour and blank line from its reservoir to the corresponding valve, then trace the common outlet to its destination.

The [BOM](parts.md#bill-of-materials) lists the valves and manifold. Check the [manifold holder](parts.md#3d-print-files) and [output holder](parts.md#3d-print-files) against the fitted parts before assembly.

## 4. Controller and wiring

The 16xValve board has 16 driver channels and valve connectors labelled `VALVE0` through `VALVE15`. Its board BOM identifies a DC power jack (`DC1`) and a 37-pin D-sub connector (`DSUB1`) for the DAQ connection.

1. Mount the board using the [valve-driver board mount](assets/hardware/Valve_driver_board_mount.stl). Keep the 24 V DC supply switched off while making connections.
2. Connect each valve to its assigned `VALVE` connector. Record which physical valve is connected to each board label; the board number does not by itself establish the PulseBoy channel mapping.
3. Connect the 24 V DC supply to `DC1` and the NI-9403 cable to `DSUB1`.
4. With the outlet directed to the test position, switch on the controller and pulse one output at a time. Confirm that each board label actuates the valve recorded for that channel.

Download the matching [board BOM](assets/hardware/BOM_16xValve.csv), [pick-and-place file](assets/hardware/PickAndPlace_16xValve.csv) and [Gerber and drill files](assets/hardware/Gerber_16xValve.zip) from [Parts and downloads](parts.md#board-files). These files identify the board components and fabrication outputs; they do not replace a revision-specific wiring diagram.

When assembly is complete, proceed to [Calibrate and verify](calibration.md) to set the inlet and carrier flow, match odour and blank channels, and record a reference pulse.
