# Steganography: Hidden Data and Detection Challenges

Day 25 of my cybersecurity learning series.

## What is steganography?

Steganography is the practice of hiding data inside another file or medium — commonly images, audio, video, or documents — so that the hidden data's existence is not obvious.

## Steganography vs encryption

- Encryption: data is scrambled and unreadable, but its presence is obvious.
- Steganography: data is hidden inside a carrier file, aiming to avoid detection entirely.
- The two are often combined: encrypt first, then hide.

## Where hidden data can live

- Least significant bits (LSB) of image pixels
- Metadata fields (EXIF, comments, custom tags)
- Appended data after the logical end of a file
- Whitespace and formatting in text files
- Audio samples in sound files

## Detection challenges

- A modified file can look and sound identical to the original.
- Detection (steganalysis) is statistical: it looks for patterns that differ from natural files, so false positives and false negatives are possible.
- Without the original file for comparison, certainty is hard.

## Defensive checklist

- [ ] Treat unexpected attachments as untrusted, whatever the file type.
- [ ] Scan inbound files at the gateway and restrict unknown file transfers.
- [ ] Check metadata before sharing photos and documents publicly.
- [ ] Compare hashes against known-good originals when available.
- [ ] Flag files whose size is unusual for their type or dimensions.
- [ ] Log file entry/exit points so investigations have a trail.
- [ ] Train users: "looks harmless" is not the same as "is harmless."

## Key takeaway

Steganography hides existence, not just content. Defence depends on file controls, monitoring, and healthy suspicion of unexpected files — not on visual inspection alone.
