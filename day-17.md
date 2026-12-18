# Day 17: Digital Forensics, Header Repair & Embedded Data Extraction

![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-blue)
![Event](https://img.shields.io/badge/TryHackMe-Advent_of_Cyber_2026-red)
![Topic](https://img.shields.io/badge/Focus-File_Signatures_%7C_EXIF_%7C_Carving-purple)

> Investigated a corrupted evidence artifact recovered from a power-grid host—restoring its damaged header signature, checking metadata and coordinates, and extracting a concealed archive tucked inside the file.

---

### 📝 Quick Summary

| Section | Notes |
| :--- | :--- |
| **In one sentence** | End-to-end file forensics workflow: identifying true file types via magic bytes and markers, repairing corrupted headers in `hexedit`, reading EXIF/GPS metadata with `exiftool`, and carving out an embedded archive with `strings`, `binwalk`, and `unzip`. |
| **What was new for me** | Restoring a wiped header using the surviving format marker, formatting decimal GPS coordinates (`-c "%.6f"` with negative signs for West/South), and linking a clue in `strings` to an encrypted `binwalk` archive hit. |
| **Where I got stuck** | Nothing tricky—running `file` and `xxd` first clarified why the artifact refused to open, and reading the `binwalk` offset table made the appended archive obvious. |
| **Real-life example** | In incident response and biometric/media pipelines alike, damaged headers, leaked EXIF/location metadata, and appended payloads show why byte-level verification and metadata scrubbing matter before trusting a file. |

---

### 🔍 Core Concepts: Byte-Level Forensics

- **Magic Bytes vs. Extensions:** Extensions are just labels; parsers and `file` inspect leading header bytes (`FF D8 FF` JPEG, `89 50 4E 47` PNG, `25 50 44 46` PDF, `50 4B 03 04` ZIP) and internal markers (`JFIF`/`Exif`, `%PDF`, `PK`).
- **EXIF Metadata & Coordinates:** Cameras record timestamps and GPS tags in headers. Converting DMS output with `exiftool -c "%.6f" -GPSPosition` and applying minus signs for West/South produces map-ready coordinates.
- **Appended Payloads & Carving:** Files are byte streams, so archives can sit appended after media bytes. `strings` surfaces readable hints/filenames, `binwalk` flags embedded signatures and offsets, and `unzip` extracts the hidden payload (using any recovered key when locked).

---

### 🛠️ Investigation Trail

1. **Header Repair:** `file` reported `data`, and `xxd` showed wiped leading bytes with a readable marker still intact. Restored the matching header in `hexedit`, confirmed the real type, and opened the image to read the operation name.
2. **Metadata & Geolocation:** Used `exiftool` to pull `Date/Time Original` and converted the GPS tags into decimal coordinates pointing to London.
3. **Strings, Carving & Extraction:** Scanned with `strings` for hints and filenames, confirmed an encrypted ZIP offset with `binwalk`, and extracted the hidden note with `unzip` to recover the control-server lead and shutdown/lockout instruction.

---

### 🛡️ Defensive Takeaways

- **Validate Signatures & Integrity:** Verify magic bytes and hashes rather than trusting filenames or extensions in intake pipelines.
- **Strip Metadata & Isolate Media:** Remove EXIF/GPS/device tags on shared files and parse untrusted media inside isolated environments.
