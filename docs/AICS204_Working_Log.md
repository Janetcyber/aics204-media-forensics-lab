# AICS 204 Working Log (Labs 1 to 4)

This is my running record. I will turn it into the report and the GitHub README later. I run every command myself. Claude guides me step by step, and that help must be declared in my submission.

## Environment
* Host: Windows laptop with VirtualBox
* Server VM: aics204-server, Ubuntu Server 24.04.5 LTS, kernel 6.8.0-155-generic, 30 GB disk, about 2 GB RAM (the manual recommends 4 GB)
* Workstation VM: Parrot Security 6.4 (lorikeet)
* Server account: janet (ordinary non root account in the sudo group). The manual example uses trainee, so this is a small deviation.
* Server network: Adapter 1 NAT (10.0.2.15), Adapter 2 host only (192.168.56.105). Parrot: NAT (10.0.2.15), host only (192.168.56.104). No port forwarding on either VM.
* Server clock is UTC. Parrot runs on Nigerian time (WAT, UTC plus 1). The two clocks show the same moment one hour apart.
* Saved login on Parrot: ~/.ssh/config entry named aics204 (host 192.168.56.105, user janet, key id_ed25519_aics204, agent off). Added by me on 10 Dec 2026 as a small change.
* Python 3.12.3, pip 24.0, Pillow 12.3.0 in ~/AICS204/.venv, ffmpeg 7:6.1.1, exiftool 12.76, openssh-server 9.6p1.

## Lab 1: server, SSH, custody (summary)
* New key id_ed25519_aics204 made for this assessment. The old AICS 203 key was removed from the server's authorized_keys (backup kept). Key login worked with no password.
* Server security facts checked on 13 Dec 2026: root login is the Ubuntu default (key only, no password), root has an empty authorized_keys file, password login is still on, SSH listens on all interfaces, no firewall (ufw inactive), janet is in the sudo group (and lxd).
* casefiles.zip: 325893 bytes, SHA256 73caa4f1c5e301cdb1a327ef2c0e2d2bf5028fcc200666fce9345d13a9800561. Same hash on Windows, Parrot and server. The phone copy was not hashed before the USB transfer, so that one hop is not verified.
* Baseline taken before any script: ~/aics204_baseline (casefiles, results, ten hashes). All ten originals still matched the baseline after every later step.
* generate_casefiles.py was run only in a scratch folder. 6 of 9 files matched byte for byte, the two videos and the manifest did not (likely encoder version, not confirmed).
* Unit tests ran in a separate copy (~/aics204_testrun): Ran 5 tests, OK. Output saved in unittest_output.txt there.
* Status service and SSH tunnel worked (GET /health 200 through the tunnel). A direct request to 192.168.56.105:8765 failed.
* Worksheets completed: worksheets/Chain_of_Custody_completed.csv (checked: 10 rows, 9 columns) and worksheets/Media_Analysis_Matrix_completed.csv (I still need to confirm the row and hash count checks).

## Lab 2: images (13 Dec 2026)
* All four images are 800x480. Reference and benign adjustment are 17 kB PNG, edited is 22 kB PNG, recompressed is a 36 kB JPEG. The compact exiftool view showed no Software or Comment tags. Missing tags prove nothing.
* Mean absolute pixel difference against the reference: edited 3.607, contrast adjustment 4.9614, recompressed JPEG 1.3119.
* My image_metrics.json for the edited image is identical to the one shipped in the package, and the two difference pictures have the same SHA256.
* What I saw in the pictures (phone photos, to confirm on a sharp screenshot): edited image has an extra box labelled altered region over the right hand bars; its difference map is dark except one rectangle there. The contrast map is lit across the whole picture. The recompressed map shows only faint lines on edges. The compression residual shows edges and text everywhere.
* Meaning: the average difference alone did not separate the edit from a harmless change. The place and shape of the difference did.

## Lab 3: audio and video (13 Dec 2026)
* Audio: both WAV files are pcm_s16le, 16000 Hz, mono, 3.0 s. Quarter second windows are 0.0 except 1.5 s (0.262043), 1.75 s (0.292973, largest) and 2.0 s (0.154208). This matches the splice interval of 1.55 to 2.07 s in the generator. My audio_metrics.json is identical to the package file.
* Video: both are H.264, 800x480, 6 fps, 36 frames, 6.0 s, encoder tag Lavf61.7.103. 35 of 36 frame hashes differ. In the edited video only frame 15 is identical to the previous frame, the reference has none. A picture comparison of frames 13 to 18 showed frames 14 to 17 almost the same image (differences 0.0 to 0.0016) and frames either side about 0.038. My video_metrics.json matches the package file except for an extra empty stream_groups field (probably a different ffprobe version, not confirmed).
* The 35 differing frames come mostly from re encoding, so I will not report them as 35 edited frames.

## Lab 4: provenance (13 Dec 2026)
* Originals against the manifest: provenance_check PASSED 9 records. The manifest hash for image_reference.png matches sha256sum (746d8a60...f4189).
* In a working copy in ~/aics204_tamper, one byte added to image_reference.png: the hash changed, the picture comparison found no pixel difference (looks identical), and provenance_check FAILED. The failing record was image_reference.png.
* Restored the copy: PASSED again. All ten originals still OK.
* Edited a copy of the manifest to match the changed file: provenance_check PASSED. This shows an unsigned hash list proves nothing about origin, because whoever can change the file can change the list. This was done on a copy only.
* C2PA reading done on specification version 2.4 (Version History 5.3.1 says 2.4 April 2026). Read on 13 and 14 Dec 2026, pages photographed from my laptop screen on 14 Dec (sections 1.3, 5.3.1, 9.2, 13.2.5, 13.2.6, 14.1, 14.3.1, 14.3.2). I ran no C2PA tool. An early set of C2PA notes was produced by another AI tool on my phone and was not used.

## Lab 3 validation metrics (14 Dec 2026 report build)
* 12 items. Threshold 0.30: TP5 FP4 TN2 FN1, precision 0.5556, recall 0.8333, FPR 0.6667, accuracy 0.5833.
* Threshold 0.50: TP4 FP2 TN4 FN2, precision 0.6667, recall 0.6667, FPR 0.3333, accuracy 0.6667 (identical to the package file).
* Threshold 0.75: TP2 FP0 TN6 FN4, precision 1.0, recall 0.3333, FPR 0.0, accuracy 0.6667.

## Deviations from the manual (to state in the report)
* Account janet instead of trainee.
* Lab scripts that write files were run into student_outputs or a scratch folder, not over the originals.
* generate_casefiles.py and the unit tests (which run it) were run in separate copies to protect the evidence.
* Added a baseline copy and hash list before running scripts.
* Saved SSH login name in ~/.ssh/config on Parrot.
* No changes were made to the lab scripts themselves.

## Problems and fixes (troubleshooting record)
* No internet on the server at first, then it worked after I checked my connection.
* apt install failed with Failed to fetch errors. The retry worked. I did not change the mirror.
* ssh-copy-id first failed with "No route to host". It worked later.
* An SSH agent refused to sign with the old 203 key. I used IdentityAgent=none and IdentitiesOnly=yes with the 204 key.
* I almost reused the 203 key. I corrected this and made a separate key for 204.
* PowerShell could not find my Desktop because it is inside OneDrive.
* The first PowerShell hash output was cut off by the window width.
* I typed the tunnel command on the server instead of Parrot (the saved name only exists on Parrot).
* 12 Dec 2026: ssh aics204 failed with "No route to host" and Parrot could not ping the server. On 13 Dec the server console showed a soft lockup message and a clock jump from 10 Dec to 13 Dec, and pings worked again both ways. Likely cause: the VM was suspended while the laptop slept. Not confirmed.

## Still to do
* Fill in the official Case_Findings_Template.md from docs or worksheets/Case_Findings_Summary.md if the marker needs the exact template.
* Check the Media Analysis Matrix file, copy unittest_output.txt into student_outputs, save the command history (review it before publishing).
* Retake blurry screenshots sharply.
* Write the PDF report (2,500 to 3,500 words) and build the GitHub repository.

## AI assistance declaration notes
* Claude (Anthropic) guided me step by step: it explained errors, told me which commands to run and which screenshots to take, read the lab scripts and my screen photos, and drafted wording that I check and change.
* I typed and ran every command myself.
* Claude made mistakes I had to correct, for example it first assumed I would reuse my 203 key.
* Final report text will be drafted with Claude in my own words and checked by me before submission.
