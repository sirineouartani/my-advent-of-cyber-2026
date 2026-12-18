# Day 17: Digital Forensics, Header Repair & Embedded Data Extraction

![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-blue)
![Event](https://img.shields.io/badge/TryHackMe-Advent_of_Cyber_2026-red)
![Topic](https://img.shields.io/badge/Focus-File_Signatures_%7C_EXIF_%7C_Carving-purple)

> In Day 17, we recovered a corrupted `grid_dump` artifact left by the **GET Bandits**—restoring its wiped JPEG header, checking EXIF metadata and GPS coordinates, and carving out a password-protected archive hidden inside the image.

---

### 📝 Quick Summary

| Section | Notes |
| :--- | :--- |
| **In one sentence** | This room walked through end-to-end file forensics—identifying true file types via magic bytes and markers, repairing corrupted headers in `hexedit`, extracting EXIF/GPS metadata with `exiftool`, and carving out an embedded ZIP archive using `strings`, `binwalk`, and `unzip`. |
| **What was new for me** | Restoring a completely zeroed header (`FF D8 FF`) using the surviving `JFIF`/`Exif` marker, formatting decimal GPS coordinates (`-c "%.6f"` with negative signs for West/South), and correlating an embedded `strings` key (`bl4ck0ut`) with an encrypted `binwalk` ZIP hit (`orders.txt`). |
| **Where I got stuck** | Nothing tricky—checking `file` and `xxd` first clarified why the image refused to open, and reading the `binwalk` offset table made the appended archive unmistakable. |
| **Real-life example** | In incident response and biometric/media pipelines alike, attackers and careless workflows can corrupt headers, leak camera EXIF/location metadata, or append payloads past EOF—so verification has to inspect byte structure and strip sensitive metadata before trust. |

---

### 🔍 Core Concepts: Byte-Level Forensics

- **Magic Bytes vs. Extensions:** Extensions are just labels; parsers and `file` inspect leading header bytes (`FF D8 FF` for JPEG, `89 50 4E 47` for PNG, `25 50 44 46` for PDF, `50 4B 03 04` for ZIP) and internal markers (`JFIF`/`Exif`, `%PDF`, `PK`).
- **EXIF Metadata & Coordinates:** Cameras embed capture timestamps and GPS data inside image headers. Converting DMS output with `exiftool -c "%.6f" -GPSPosition` and applying minus signs for `W`/`S` produces map-ready `lat, lon` coordinates.
- **Appended Payloads & Carving:** Files are byte streams, so archives can sit appended after image data. `strings` surfaces readable clues/filenames, `binwalk` locates embedded signatures and offsets, and `unzip` extracts the hidden payload (using the recovered key when encrypted).

---

### 🛠️ Investigation Trail (`grid_dump`)

1. **Header Repair:** `file grid_dump` reported `data`; `xxd grid_dump | head -2` showed zeroed leading bytes with `JFIF`/`Exif` intact. Restored `FF D8 FF` in `hexedit`, confirmed JPEG recognition, and opened the image to read `OPERATION-BLACKOUT`.
2. **Metadata & Geolocation:** Ran `exiftool` to recover `Date/Time Original` (`2026:12:15 03:47:22`) and converted the GPS position to `51.507400, -0.127800` (London).
3. **Strings, Carving & Extraction:** `strings grid_dump` revealed `orders.txt` and vault key `bl4ck0ut`; `binwalk grid_dump` confirmed an encrypted ZIP archive at offset `600587` (`0x92A0B`). Extracted `orders.txt` with `unzip grid_dump`, identifying C2 IP `10.10.13.37` and the need to disable the **grid lockout**.

---

### 🛡️ Defensive Takeaways

- **Validate Signatures & Integrity:** Check magic bytes and hashes rather than trusting filenames or extensions in upload/intake pipelines.
- **Strip Metadata & Isolate Media:** Remove EXIF/GPS/device tags on public releases and parse untrusted media inside sandboxed workflows.
