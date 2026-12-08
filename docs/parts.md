# Parts and release files

[Download the working bill of materials](assets/BOM.xlsx). Its quantities describe the supplied workbook configuration, which includes eight VHS valves and spare reservoirs. Match quantities to the planned build and count accessories separately from installed channels.

| Assembly | Reference parts |
| --- | --- |
| Air input | SMC AM250C-02B and AME250C-F03B-H separators, regulator and gauge, Key Instruments 25102A13BVBN flowmeter |
| Reservoir channel | Reservoir and custom PTFE lid, SMC AS1211F-M5-04 flow regulator, Lee INMX0350000A screen, Lee TUTA3216930D PTFE tubing (1.57 mm outer diameter) |
| Final switching | Lee INKX0508200A VHS valves, TMMA3203950Z MINSTAC manifold and mounting hardware |
| Valve control | Custom spike-and-hold PCB, 24 V DC supply, NI cDAQ-9174 with NI-9403 in the configuration described in the manuscript |
| Bench verification | Calibrated flow sensor and PID, with an acquisition input for the corresponding valve command |

Use the BOM alongside the pneumatic drawings and PCB documentation. Before ordering the first build, verify the reservoir/cap fit, tubing lengths, power-supply connector and DAQ module allocation for the selected revision.

## Release files

- **Hardware** is released with the mechanical drawings, lid and mount CAD, PCB fabrication and assembly files, connector pinouts and pneumatic drawing. **Release check.** Add the hardware release URL and revision.
- **PulseBoy and example Trial Banks** belong in the software GitHub repository. **Release check.** Add links to the compatible software tag, installation instructions and example directory.
- **Companion paper and archival release.** **Release check.** Add the article link and any archival DOI when available. Record the hardware, software and manual revisions used for the publication.
