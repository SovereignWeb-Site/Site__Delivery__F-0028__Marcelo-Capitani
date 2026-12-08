# Production (cl-2.services.padel-production@dinis): notes, runs and code

Text only. Media, renders, sheets and experiments are in the public drafts vault (see drafts-vault.md) and the source vault (marcelo-media); nothing here is a final cut and nothing is published.

- cuts/<version>-notes.md: what each draft cut contains, its digests and open points (v0.1 to v2.1; the current cut is the latest).
- runs/: every run (tools, parameters, prompts verbatim, model and job ids, costs, outputs and sha256).
- music.md: the track, its provenance and measured map. media.md: every source file, its source and authorisation. replicate.md: how to make it again.
- production/cuts/<version>/index.html: the page that draws each cut frame by frame; production/tools/: render.cjs (page to mp4), assemble.sh (fetches everything from the vaults), trace-logo.py, blur-faces.py, track-figure.py.
- Rebuild: `bash production/tools/assemble.sh` expects the folder layout of the Site__Factory working copy (requests/F-0028/delivery/production); adapting it to this repository's layout is the next step.
