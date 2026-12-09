# tODD: Temporal Odour Delivery Device

The temporal Odour Delivery Device (tODD) is a modular, multi-channel olfactometer for delivering odour stimuli with controlled timing. Fast-switching valves, short delivery paths and paired odour/blank channels support brief pulses, pulse trains and more complex temporal patterns. The system can also be synchronised with external equipment.

## Build and use tODD

The [tODD Construction and Operating Manual](https://todd-construction-and-operating-manual.readthedocs.io/en/latest/) gives the assembly, channel-mapping, calibration, stimulus and maintenance procedures. Its source and supporting release files are in [`docs/`](docs/).

Start with the manual to identify the hardware revision, assemble the air and odour paths, map the valves to PulseBoy outputs, and calibrate delivery at the outlet. The public [PulseBoy repository](https://github.com/ackels-lab/PulseBoy) contains the control software and example Trial Banks.

## What's in this repository

- [`docs/`](docs/): manual source, bill of materials, hardware files and assembly/calibration resources.
- [`Assembly Manual.pdf`](Assembly%20Manual.pdf): source assembly document.
- [`readthedocs.yaml`](readthedocs.yaml) and [`mkdocs.yml`](mkdocs.yml): configuration for building the manual.

The manual is published separately on Read the Docs; the GitHub repository remains the source for its documentation and associated release files.

## Paper

The methods paper describes the design, calibration and performance of tODD:

> Amirreza Gholivand, Andrew Erskine, Tom Warner, Anantu Sunil, Shambhavi Phadnis, Athil Altaf Aliyam, Martin Strube-Bloss, Markus Rothermel, Andreas Schaefer and Tobias Ackels. *tODD: An odour delivery platform with precise temporal control and external synchronisation.*

**Preprint:** bioRxiv link to be added when the preprint is public.

## Institutions and project context

The original valve-driver design was developed by the Electronics Workshop at the Francis Crick Institute. Subsequent tODD development and standardisation took place in Project Z1 of the German Research Foundation (DFG) Research Unit MODOLFOR (FOR 5424), involving collaborating rodent and insect laboratories. The authors' individual institutional affiliations and the complete citation should follow the final paper.

## Citing the project

For a description of the device in a manuscript, cite the tODD methods paper and link to both the [source repository](https://github.com/ackels-lab/tODD) and the [construction and operating manual](https://todd-construction-and-operating-manual.readthedocs.io/en/latest/). Add the final preprint or publication DOI when available.
