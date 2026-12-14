# AICS 204 Practical Laboratory Assessment

Integrated Ubuntu Server Media Forensics Investigation (Generative AI Threats and Deepfake Forensics)

* Student: Janet Anya Okewu-Ihezie
* Student ID: 2026/AICDF/16771
* Programme: ICDFA AI Driven Cybersecurity and Digital Forensics Fellowship
* Case reference: AICS204-CASE01

## What this repository contains

| Folder | What is in it |
|---|---|
| `report/` | The forensic report as a PDF (and its Markdown source) |
| `worksheets/` | My completed chain of custody sheet, media analysis matrix and case findings summary (completed copies; the blank templates were not changed) |
| `student_outputs/` | My own analysis outputs: image comparison results, audio and video metrics, frame hash lists, three validation runs, provenance check results, unit test output |
| `labtools/` | The Academy lab scripts, exactly as supplied. I did not change them. |
| `screenshots/` | My screenshots, named by lab (L1 to L4). The C2PA specification pages are in `screenshots/c2pa/` |
| `docs/` | Working log, command reference and the AI assistance declaration |

## How the work was done

* Ubuntu Server 24.04 virtual machine (`aics204-server`) and a separate Parrot Security 6.4 workstation, connected over a host only network and SSH key login.
* The case package was hashed (SHA256) on Windows, Parrot and the server. A baseline copy was taken before any script ran. All ten originals still matched the baseline at the end.
* Scripts that write files were run into `student_outputs/` or a scratch folder, never over the originals.
* The Academy ZIP and manual are not included. The case files come from the ICDFA Academy synthetic dataset.

## Important limits

* These lab scripts are teaching tools, not deepfake detectors. No result here proves that a file was made by AI.
* The step from my phone to my laptop (USB cable) was not hashed, so the chain is verified only from my laptop onward.
* The C2PA section is based on reading specification version 2.4 (April 2026). I did not run a C2PA validator.

## AI assistance declaration

I used Claude (Anthropic) to guide me step by step, read my scripts and screen photos, and draft wording that I reviewed. I ran every command myself. Full declaration: `docs/AI_assistance_declaration.md` and section 12 of the report.

## Demonstration

A live or recorded demonstration of the checks is available on request.
