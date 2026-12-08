# tODD Assembly and Operating Manual

This manual draws on the assembly document, working bill of materials and tODD methods manuscript. The [tODD GitHub repository](https://github.com/ackels-lab/tODD) contains the manual and release files.

## Preview

From this directory:

```sh
py -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m mkdocs serve
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000) in a browser while the server is running. Stop it with Ctrl+C. To validate the site, run `.venv\Scripts\python.exe -m mkdocs build --strict`.

## Publish from GitHub

Put the contents of this directory in the root of the documentation repository, including the hidden `.readthedocs.yaml` file. Import that repository in Read the Docs and check the first build. Keep PulseBoy and the example Trial Banks in the software repository and link the appropriate tagged release from the manual. If the team prefers a single repository, merge these files into it and resolve any existing `docs/` or configuration paths before importing.

For the paper, cite the matching documentation version once the hardware and software revisions have been confirmed. Replace the marked release references before promoting the public version.
