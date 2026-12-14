---
title: "AICS 204 Practical Laboratory Assessment: Integrated Ubuntu Server Media Forensics Investigation"
---

**Name:** Janet Anya Okewu-Ihezie\
**Student ID:** 2026/AICDF/16771\
**Programme:** ICDFA AI Driven Cybersecurity and Digital Forensics Fellowship\
**Case reference:** AICS204-CASE01\
**Date:** 14 December 2026\
**Repository:** the link is on the submission page. The folder layout is described in section 13.

## 1. Summary of findings

I examined the Academy's synthetic case files on an Ubuntu Server laboratory that I built and reached from a separate Parrot workstation over SSH. I kept the evidence unchanged, and all ten original files matched their baseline SHA256 hashes after every step. My main findings are these.

* **Images.** The edited image differs from the reference in one clear rectangle. A harmless contrast change and a recompressed copy also differ from the reference. The average difference alone did not separate the edit from the harmless changes. The place and shape of the difference did.
* **Audio.** The difference sits in one short stretch between 1.5 and 2.25 seconds. The largest window is at 1.75 seconds.
* **Video.** Nearly every frame hash differs because the video was encoded again. I do not treat that as 35 edited frames. One repeated frame (frame 15) and a short run of almost identical frames are a lead worth a closer look, not proof of anything.
* **Validation.** Moving the decision threshold from 0.30 to 0.75 trades missed items for false alarms. No threshold was good on both counts in this small sample.
* **Provenance.** A plain hash list shows whether a file changed. It does not show who made it, and I could rewrite the list myself. A signed C2PA manifest binds the hash into a signed claim, so the same edit would need the signer's credential. I read this in the specification. I did not run a C2PA validator.

Nothing here proves that any file was made by artificial intelligence. My results describe how the files differ, not how they were produced.

## 2. Scope and rules I followed

I used only the Academy synthetic dataset, kept the reference media unchanged and wrote every result to a separate output folder. I did not present error level analysis, missing metadata, frame differences or a hash match as proof of AI generation. External tools are credited in section 11 and my AI assistance is declared in section 12.

## 3. Lab 1: laboratory and evidence handling

**Environment.** The server is a VirtualBox machine called aics204-server running Ubuntu Server 24.04.5 LTS (kernel 6.8.0 155 generic) with a 30 GB disk and about 2 GB of memory. The manual recommends 4 GB, and the scripts still ran. The workstation is Parrot Security 6.4. Each machine has a NAT adapter and a host only adapter. The server is at 192.168.56.105 and Parrot is at 192.168.56.104 on the host only network. Neither machine has port forwarding rules.

**SSH access.** I made a new key pair for this assessment on Parrot (id_ed25519_aics204). I did not reuse my key from AICS 203, and I removed that older key from the server's authorized keys file after keeping a backup. I logged in with the new key and no password.

**Evidence handling.** The case package (casefiles.zip, 325893 bytes) reached my laptop from my phone by USB cable. I did not hash it on the phone, so that first hop is not verified. After that, the SHA256 was the same on Windows, on Parrot and on the server: 73caa4f1c5e301cdb1a327ef2c0e2d2bf5028fcc200666fce9345d13a9800561. On Parrot, `sha256sum -c` reported OK at 16:40:15 WAT, and on the server it reported OK at 15:49:56 UTC. I made the Parrot copy read only, copied it to the server with scp and extracted it there. The zip hash did not change after extraction.

Before running any lab script I copied the extracted files and their hashes into a baseline folder. I compared all ten originals with that baseline after the scripts, after the tests, after the tamper demonstration and at the end. Every comparison passed.

**Scripts and checks.** The hash inventory script listed nine files and the provenance check against the Academy manifest passed for nine records. The unit tests ran in a separate copy of the project because they regenerate the case files, and the result was five tests, all passing. I ran the generator itself only in a scratch folder. In that run, six of nine files matched the originals byte for byte (both audio files and four images). The two videos and the manifest did not. I think the cause is a different encoder version, but I did not confirm that. I started the status service on the server and reached it through an SSH tunnel from Parrot (health check returned 200). A direct request to the server address failed, which fits a service listening only on the loopback address.

**Worksheets.** I completed the chain of custody sheet as a copy (10 rows, 9 columns) and the media analysis matrix as a copy. The blank templates were left untouched.

## 4. Lab 2: image examination

All four images are 800 by 480 pixels. The reference and the contrast adjusted image are PNG files of about 17 kB. The edited image is a 22 kB PNG. The recompressed image is a 36 kB JPEG. The compact exiftool view of each file showed no Software or Comment tags. Missing tags prove nothing, because any tool can remove them and many tools never write them.

I compared each image with the reference by mean absolute pixel difference and by a difference map.

| Image compared with the reference | Mean absolute difference |
|---|---|
| Edited composite | 3.607 |
| Contrast adjustment (harmless control) | 4.9614 |
| Recompressed JPEG (harmless control) | 1.3119 |

The harmless contrast change scored higher than the edit, so the average cannot tell an edit from a routine adjustment. The maps told them apart. The edited image's difference map is dark except for one rectangle over the right hand bars, where a box labelled as an altered region has been added. The contrast map is lit across the whole picture because every pixel moved a little. The recompressed map shows only faint lines along edges, which is what repeated compression leaves behind. I also produced a compression residual picture (an error level analysis style view). It showed edges and text everywhere, so it did not point to the edit. I treat it as exploratory only.

One caution about this result. In this training file the edit labels itself, so finding it is easy. A real forgery would carry no label, and the same method would then give a much weaker lead. My image metrics file and difference picture are identical to the versions shipped in the lab package, which shows my run reproduced the expected output.

## 5. Lab 3: audio, video and validation

**Audio.** Both WAV files are pcm_s16le, 16000 Hz, mono and 3.0 seconds long. I compared them in quarter second windows. Every window was 0.0 except three: 1.5 seconds (0.262043), 1.75 seconds (0.292973, the largest) and 2.0 seconds (0.154208). The generator's documented splice interval is 1.55 to 2.07 seconds, and my windows fit it. This shows that the two files differ in one place. It does not show how the second file was made. My audio metrics file is identical to the package file.

**Video.** Both videos are H.264, 800 by 480, 6 frames per second, 36 frames and 6.0 seconds, with the encoder tag Lavf61.7.103. I listed a hash of every decoded frame for each video. 35 of 36 frame hashes differ and only frame 0 matches. That is not 35 edited frames. Encoding the video again changes nearly every frame even if little has been edited. Two details were more useful. In the edited video, frame 15 is identical to frame 14, and the reference has no repeated frame. A picture comparison of frames 13 to 18 gave differences of 0.0379, 0.0, 0.0016, 0.0002 and 0.0381 between neighbouring frames, so frames 14 to 17 are almost the same image with larger steps either side. That pattern looks like a held or repeated section, and I read it only as something to examine further. My video metrics file matches the package file apart from one extra empty field, probably from a different ffprobe version (not confirmed).

**Validation metrics.** The exercise scores 12 labelled items, six that should be flagged and six that should not. I ran it at three thresholds.

| Threshold | TP | FP | TN | FN | Precision | Recall | False positive rate | Accuracy |
|---|---|---|---|---|---|---|---|---|
| 0.30 | 5 | 4 | 2 | 1 | 0.5556 | 0.8333 | 0.6667 | 0.5833 |
| 0.50 | 4 | 2 | 4 | 2 | 0.6667 | 0.6667 | 0.3333 | 0.6667 |
| 0.75 | 2 | 0 | 6 | 4 | 1.0000 | 0.3333 | 0.0000 | 0.6667 |

A low threshold catches most true items (recall 0.83) and raises many false alarms (four of six clean items flagged). A high threshold raises no false alarms and misses four of six true items. Accuracy is the same at 0.50 and 0.75, yet the two errors are very different, so accuracy hides what matters. In a legal setting a false accusation is costly, which favours a higher threshold. A missed manipulation is costly too, so the choice depends on how the result will be used. With only 12 items, one change moves a rate by 0.17, so I would not trust these numbers beyond the lesson they teach. The 0.50 row matches the package file.

## 6. Lab 4: provenance and C2PA

**Unsigned hash list.** I checked the originals against the Academy manifest and nine records passed. The manifest hash for image_reference.png equals the one I calculated with sha256sum (746d8a60 to f4189).

**Tamper demonstration (on copies only).**

1. I added one byte to a copy of image_reference.png. The hash changed to 178e5411 to cb1eb, and the provenance check failed for that one record. A picture comparison found no pixel difference, so the file looked identical to the eye.
2. I restored the copy. The check passed again.
3. I then edited a copy of the manifest so that it listed the new hash. The check passed.

Step 3 is the important point. The hash list is not signed, so whoever can change the file can change the list. A pass tells me the file matches the list. It does not tell me who wrote the list or whether the file is genuine.

**What I read in the C2PA specification.** I used version 2.4. Its Version History (section 5.3.1) is headed "2.4 April 2026". I read the pages on 13 and 14 December 2026 and photographed them from my laptop screen on 14 December. I did not run any C2PA tool, so this section is a reading of the specification and not a test.

* **Section 1.3, Technical Overview.** Statements about things such as creation, edit actions, capture device details and bindings to content are called assertions. Assertions are wrapped with extra information into a digitally signed entity called a claim. The claim generator signs the claim on behalf of the signer, using the signer's signing credential, which produces the claim signature. Assertions, claim and claim signature are bound together into a C2PA Manifest.
* **Section 9.2, Hard Bindings.** The simplest hard binding is a cryptographic hash over some or all of the bytes of the asset (9.2.1). For box based formats such as JPEG, PNG and GIF, a general box hash assertion should be used (9.2.2). For ISO BMFF assets such as MP4, BMFF based hash assertions may be used (9.2.3). My PNG images and MP4 videos therefore fall under 9.2.2 and 9.2.3. My WAV audio files were not covered in the pages I captured.
* **Sections 13.2.5 and 13.2.6.** A claim generator should check that its signing credential is acceptable under the trust model and warn if it is not, though it may still sign. When a signature is verified, the validator builds a signature structure from the protected header and the payload of the signed object.
* **Chapter 14, Trust Model.** The overview (14.1) shows four roles: signer, credential issuer, validator and consumer. Its labels describe trust that signers secure their credentials, that issuers identify signers, that assertions were made by the signer, and that the validator checks validity and identifies signers correctly.
* **Section 14.3, Validation states.** A validator makes statements about the asset and its active manifest. The person using the asset then interprets those statements and reaches their own conclusions about provenance, drawn from the statements and from the asset itself. A manifest can be Well-Formed, Valid or Trusted. The page says any Trusted manifest is also Valid, and any Valid manifest is also Well-Formed. I did not capture the definitions of the three states.
* **Missing credentials.** I did not find a statement, in the sections I captured, about what a missing manifest means. So I draw no conclusion from absence, which matches the lab rule that missing metadata is not proof of anything.

**Why a C2PA hard binding would not pass in my Step 3 situation.** In my tamper demonstration the hash list passed because I rewrote it and nothing protected it. In C2PA the hash sits in an assertion that is wrapped into a signed claim (section 1.3). If the file changes, the stored hash no longer matches the bytes. If I also changed the stored hash, the signed content would change, and the claim signature would no longer verify (13.2.6) unless I could sign again with the signer's credential. Even a new signature would be judged by the trust model (chapter 14), which asks whether that signer is one the validator accepts. This is my reasoning from the specification, not a demonstration. A valid signature shows that a signer stands behind the statements and that the content is unchanged since signing. It does not show that the statements are true.

### Comparison of the four kinds of evidence

| | Unsigned hash list (the lab manifest) | Signed C2PA manifest | Missing Content Credentials | Independent corroboration |
|---|---|---|---|---|
| What it is | A list of file names and hashes | Assertions, claim and claim signature bound to the asset | No manifest is present | Evidence from outside the file, such as device records, witnesses or the original source |
| What it can show | The file matches the list | The content is unchanged since signing and the signer is identifiable | Only that no manifest is present | Context and origin that the file cannot give by itself |
| What it cannot show | Who wrote the list, or that the file is genuine | That the statements are true | Anything about origin or editing | That the file itself is unaltered, unless it is also hashed |
| What I did | Checked it, tampered with a copy and rewrote the list | Read the 2.4 specification only | Treated absence as no conclusion | Not available in this lab |

## 7. Three sources of uncertainty

1. **Tool and encoder versions.** My regenerated videos and manifest did not match the shipped ones byte for byte, and my video metrics file had one extra field. Both most likely come from different software versions, which I did not confirm. This matters because frame hashes depend on the encoder, so they cannot be compared with another machine's results without care.
2. **Small sample and a chosen threshold.** The validation exercise uses 12 items and one threshold decides the outcome. The reported rates are unstable, and I cannot say how they would behave on real files.
3. **Interpretation of difference measures.** A difference can come from an edit, a harmless adjustment or recompression. The average value failed to separate them in Lab 2, and a repeated video frame can come from encoding as well as from editing. My reading of the difference pictures is also a human judgement that someone else might read differently.

## 8. Limitations

* The lab scripts are teaching tools. They are not deepfake detectors, and none of my results shows that a file is synthetic.
* The dataset is synthetic and labelled. Real material is messier and carries no label.
* The first hop of the evidence, from my phone to my laptop, was not hashed. The chain is verified only from my laptop onward.
* I did not run a C2PA validator, so my C2PA section is based on reading only. The specification pages were photographed from a laptop screen, so a few of them are not very sharp.
* Matching the shipped package files shows my run reproduced the expected output. It does not show that output is correct.

## 9. Privileges, access and isolation

I worked as the account janet, an ordinary account that belongs to the sudo group. The manual example uses an account called trainee. I did not run the analysis as root, and I used sudo only for administration such as installing packages. Checked on 13 December 2026, the server allows root login only with a key (the Ubuntu default), and root's authorized keys file is empty, so no key can log in as root. SSH key login works, but password login is still switched on. SSH listens on all network interfaces, and the firewall (ufw) is inactive. I accepted that for a private lab. For real use I would turn off password login and enable the firewall.

The lab network is private. The host only network is not reachable from outside my laptop and I added no port forwarding. I do not call it fully isolated, because each machine also has a NAT adapter with internet access, which I used to install packages. I reached the status service through an SSH tunnel instead of opening it to the network.

## 10. Deviations and problems

**Deviations from the manual.** I used the account janet instead of trainee. Scripts that write files wrote into my own output folder or a scratch folder, never over the originals. I ran the generator and the unit tests in separate copies, took a baseline copy and hash list before any script, and saved an SSH login name on Parrot. I did not change any lab script.

**Problems and fixes.** The server had no internet at first and it worked after I checked my laptop connection. Package installs failed once with fetch errors and a plain retry worked. An SSH agent refused my old key, so I used my new key with the agent switched off. On 12 December the server was unreachable. On 13 December its console showed a soft lockup message and a clock jump from 10 December to 13 December. I think the virtual machine was suspended while my laptop slept, but I did not confirm it. The machines then reached each other normally.

## 11. Tools and credits

The lab package, scripts, worksheets and manual were supplied by the ICDFA Academy and I did not modify the scripts. I used VirtualBox, Ubuntu Server 24.04, Parrot Security 6.4, OpenSSH 9.6p1, Python 3.12.3, pip 24.0, Pillow 12.3.0, ffmpeg and ffprobe 6.1.1, exiftool 12.76, and the C2PA Technical Specification version 2.4 (published by the Coalition for Content Provenance and Authenticity).

## 12. AI assistance declaration

I used Claude, an AI assistant made by Anthropic, throughout this assessment. It explained errors, told me which commands to run on which machine and which screenshots to take, read the lab scripts and my photos of my screen, kept a working log with me, and drafted wording for this report, including the C2PA section, from my results and my specification photographs. I ran every command myself, and I checked the results against what appeared on my screen. Claude made mistakes that I corrected. For example, it first assumed I would reuse my AICS 203 key.

I also used another AI assistant on my phone to produce an early set of notes on the C2PA specification. I did not use those notes in this report. The C2PA section here was drafted with Claude from the 2.4 specification pages that I photographed, and I am responsible for checking it against those pages. The report's wording was drafted with AI help and reviewed by me before I submitted it.

## 13. Repository contents

The repository holds this report (report), my completed worksheets (worksheets), my own analysis outputs (student_outputs), the Academy scripts exactly as supplied (labtools), my screenshots named by lab (screenshots, with the C2PA pages in screenshots/c2pa), and my working log, command reference and AI declaration (docs). The README explains how to repeat the checks. I did not include the Academy ZIP or manual, any keys or passwords, or any screenshot showing private files.
