# Command reference

This is a short reference of what was run and where. The exact command lines, with their arguments and timestamps, are in `docs/commands_history_raw.txt` (exported from the shell history on the server and reviewed before publishing).

## Machines

* **SERVER** (`aics204-server`, Ubuntu Server, prompt `janet@aics204-server:~$`)
* **PARROT** (Parrot Security workstation)

## Steps by lab

| Lab | Machine | What was run |
|---|---|---|
| 1 | PARROT | SSH key creation (`ssh-keygen`), key copy to the server (`ssh-copy-id`), saved login entry in `~/.ssh/config`, `sha256sum -c` on the case package, `scp` to the server |
| 1 | SERVER | `sha256sum` on the package, extraction of the zip, baseline copy and hash list, `labtools/hash_inventory.py`, `labtools/provenance_check.py`, unit tests (in a separate copy), status service `labtools/status_server.py` |
| 1 | PARROT | SSH tunnel to the status service on port 8765 and a `curl` request to the health path through the tunnel |
| 2 | SERVER | `labtools/image_triage.py` (output to a folder under `student_outputs/`), `exiftool` metadata view |
| 3 | SERVER | `labtools/audio_triage.py`, `labtools/video_triage.py` (frame hash lists with `ffmpeg`), `labtools/validation_metrics.py` at thresholds 0.30, 0.50 and 0.75 |
| 4 | SERVER | Provenance check on the originals, a one byte change on a copy in a separate folder, restore, edit of a copy of the manifest, final baseline comparison |

No lab script was edited.
