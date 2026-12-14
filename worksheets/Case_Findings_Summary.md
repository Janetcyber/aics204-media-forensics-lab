# Case findings summary

**Student:** Janet Anya Okewu-Ihezie
**Student ID:** 2026/AICDF/16771
**Case reference:** AICS204-CASE01
**Date:** 14 December 2026

This is a completed summary of my findings. The full reasoning is in the report. If the exact Academy template is required, copy these answers into it.

| Field | My answer |
|---|---|
| Evidence package | casefiles.zip, 325893 bytes, SHA256 73caa4f1c5e301cdb1a327ef2c0e2d2bf5028fcc200666fce9345d13a9800561 |
| Chain of custody | Phone to laptop by USB cable (not hashed), then hashed on Windows, Parrot and server (all matched) |
| Integrity check | Ten originals matched the baseline after every step. Provenance check passed 9 records |
| Image finding | Edited image differs from the reference in one rectangle. Mean difference 3.607 (contrast control 4.9614, recompressed 1.3119), so the average alone did not separate them |
| Audio finding | Difference in the 1.5 to 2.25 second windows, largest at 1.75 seconds (0.292973) |
| Video finding | 35 of 36 frame hashes differ because of re encoding. Frame 15 repeats frame 14 in the edited video. A lead, not proof |
| Validation | 12 items. At 0.30 recall 0.8333 and false positive rate 0.6667. At 0.75 recall 0.3333 and false positive rate 0. At 0.50 both 0.6667 and 0.3333 |
| Provenance | An unsigned hash list shows a file changed but can be rewritten. A signed C2PA manifest binds the hash into a signed claim (read in specification 2.4) |
| Tamper test | One byte added to a copy: hash changed, picture looked identical, check failed. Edited manifest copy then passed |
| Main limitations | Teaching scripts, synthetic data, unhashed phone hop, small validation sample, no C2PA tool run |
| Conclusion | The files differ in the ways described. Nothing here proves AI generation |
| AI assistance | Claude (Anthropic) guided and drafted. I ran every command and reviewed the text |
