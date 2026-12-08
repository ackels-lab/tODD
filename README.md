# tODD manual source

This draft draws on the Assembly Manual_TA.docx, BOM.xlsx and the 8 December 2026 tODD manuscript. The supplied assembly diagrams and working BOM are included. See RELEASE_CHECKS.md for discrepancies and release inputs.

## Preview

From this directory:

```sh
python -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m mkdocs serve
```

On Windows use `.venv\Scripts\python.exe` in the last two commands. To validate the site, run `python -m mkdocs build --strict` with the environment active.

## Publish from GitHub

Put the contents of this directory in the root of the documentation repository, including the hidden `.readthedocs.yaml` file. Import that repository in Read the Docs and check the first build. Keep PulseBoy and the example Trial Banks in the software repository and link the appropriate tagged release from the manual. If the team prefers a single repository, merge these files into it and resolve any existing `docs/` or configuration paths before importing.

For the paper, cite the matching documentation version once the hardware and software revisions have been confirmed. Replace the marked release references before promoting the public version.
