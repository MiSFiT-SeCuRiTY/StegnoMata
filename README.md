<div align="center">

<img width="2048" height="768" alt="Stegnomata Cyber Forensics Banner" src="https://github.com/user-attachments/assets/8b41c688-2c47-4b7d-b7e8-dd259c8434cf" />


# 🕵️ StegnoMata

### Hide Beyond Visibility.

![Version](https://img.shields.io/badge/Version-1.0.0-39FF14?style=for-the-badge&labelColor=0D130D)
![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Install](https://img.shields.io/badge/Install-None%20Needed-orange?style=for-the-badge)
![Self-Test](https://img.shields.io/badge/Self--Test-9%2F9%20Passed-success?style=for-the-badge)

[![GitHub](https://img.shields.io/badge/GitHub-MiSFiT--SeCuRiTy-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/MiSFiT-SeCuRiTy)
[![YouTube](https://img.shields.io/badge/YouTube-@MiSFiT__SeCuRiTY-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@MiSFiT_SeCuRiTY)

</div>


---

**StegnoMata** is a complete steganography and information-hiding workstation for Windows. It lets you conceal text or whole files inside images, audio, video, and documents — then extract them, verify their integrity, inspect carriers, and export reports.

> 🔐 **Your data travels in plain sight.** The carrier still opens like a normal file, while your secret rides along inside it.

**Jump to:** [What is StegnoMata?](#-what-is-stegnomata) · [Download & Launch](#-download--launch) · [Workspace Tour](#-workspace-tour) · [Feature Guide](#-feature-guide) · [Step-by-Step Usage](#-step-by-step-usage) · [Capacity Cheat Sheet](#-capacity-cheat-sheet) · [Limitations](#-limitations--honest-notes) · [Troubleshooting](#-troubleshooting) · [Verification](#-release-integrity--verification) · [Credits](#-credits)

## 🌟 What is StegnoMata?

- 🕵️ **Hide** — Embed a secret message or any file inside a supported carrier.
- 🔐 **Protect** — Optionally lock the payload with AES-256-GCM encryption and compress it with zlib.
- 🔓 **Recover** — Extract the payload with a password, preview text instantly, and save files with their original names.
- 🔬 **Investigate** — Scan files for StegnoMata envelopes, inspect carrier properties, and export JSON, TXT, or PDF reports.
- ⚡ **Automate** — Encode, decode, or analyze many files in one batch.

Everything runs **locally and offline**. No account, installer, or internet connection is needed.

## 📦 Download & Launch

**Release file:** [StegnoMata-1.0.0-windows-x64.zip](https://github.com/MiSFiT-SeCuRiTY/StegnoMata/releases) — about **107 MB**

1. Download the ZIP from the **Releases** section.
2. Right-click the ZIP → **Extract All…** → extract it to any folder.
3. Open the extracted `StegnoMata` folder and double-click **`StegnoMata.exe`**.
4. Keep the `_internal` folder next to `StegnoMata.exe` — the app needs it to run.

> 🛡️ **SmartScreen tip:** The EXE is not code-signed, so Windows may show *"Windows protected your PC."* Click **More info → Run anyway**. You can verify the download with the hashes and self-test at the end of this README.

| Item | Details |
|---|---|
| 🪟 **Operating system** | Windows 10 / 11 (64-bit) |
| 📥 **Installation** | None — unzip and run |
| 🌐 **Internet** | Not required; fully offline |
| 🖥️ **Window size** | 1280 × 800 by default; resizable down to 1024 × 680 |
| 📦 **What's inside** | Compiled application and runtime libraries only — no source code |

## 🧭 Workspace Tour

The left sidebar gives you eight sections:

| Section | What it does |
|---|---|
| 🏠 **Dashboard** | Mission control: quick actions, supported formats, recent operations, and live processing status. |
| 🔐 **Encode** | Hide text or a file inside a carrier, with optional encryption and compression. |
| 🔓 **Decode** | Extract, authenticate, preview, and save hidden payloads. |
| 🔍 **Analysis** | Scan for StegnoMata envelopes and inspect carrier properties. |
| 🧪 **Forensics** | Deeper inspection with file signatures, entropy, and methodology notes. |
| ⚡ **Batch Processing** | Queue many files and encode, decode, or analyze them in one run. |
| ⚙️ **Settings** | Appearance, output defaults, compression, logging, and maintenance. |
| 👤 **Credits** | Developer information and official Misfit Security channels. |

Every page shares a **top header** (live status pill + version) and a **bottom status bar** (status message + progress). Toasts confirm key successes and failures in the corner.

## 🧰 Feature Guide

### 🧬 Supported Carriers

| Carrier | Encode input | Encoded output | Decode input | How the secret is hidden |
|---|---|---|---|---|
| 🖼️ **Image** | PNG, BMP, TIFF, WebP (lossless) | PNG, BMP, TIFF, WebP (lossless) | Same lossless formats | LSB bits in the R, G, B channels (up to 3 bits per pixel) |
| 🎵 **Audio** | WAV, FLAC, AIFF/AIF | WAV, FLAC, AIFF/AIF | Same formats | LSB bits of the audio samples; output is 16-bit PCM |
| 🎬 **Video** | MP4, MKV, AVI, MOV | **AVI only** (lossless FFV1) | **AVI created by StegnoMata only** | LSB bits across the frame pixels |
| 📄 **Documents** | TXT, PDF, DOCX, ZIP | Same format as input | Same formats | TXT: invisible zero-width characters appended to the text · PDF/DOCX/ZIP: a StegnoMata marker and envelope appended after the file data |

- 🚫 **JPEG** is accepted for inspection and analysis only. It cannot hide or extract payloads because lossy compression destroys LSB data.
- 📝 **Text payloads** are UTF-8 and can be multi-line.
- 📎 **File payloads** can be any type; the original filename is stored and restored on extraction.
- 📦 Maximum payload size is **512 MB** (before compression).

### 🏠 Dashboard

- **Hero card** — branding, tagline, description, version badge, and developer credit.
- **Quick Actions** — one-click jumps to **Encode Media**, **Decode & Extract**, **Analyze File**, and **Batch Processing**.
- **Supported Media** — a quick reference for accepted formats.
- **Recent Operations** — your last 20 actions in the current session (time, operation, status, input). This list clears when you close the app.
- **Processing Status** — shows whether the app is idle or busy, with live detail and a progress bar.

### 🔐 Encode

1. **Carrier file** — choose a supported carrier. StegnoMata instantly shows its type, format, and usable capacity.
2. **Output file** — a suggested path is filled automatically as `<name>_encoded.<ext>` (videos always suggest `.avi`). You can change it. If the target already exists, you are asked to confirm overwriting.
3. **Payload type** — choose **Text payload** (type your message) or **File payload** (pick any file).
4. **Encryption** *(enabled by default)* — check **Encrypt payload with AES-256-GCM**, choose a key derivation function:
   - **scrypt** — memory-hard classic
   - **Argon2id** — memory-hard, modern

   Enter and confirm a password. Use **Show passwords** to check what you typed.
5. **Compression** *(enabled by default)* — zlib compression with levels **1–9** (default 6). Compression is applied only when it actually makes the payload smaller.
6. **Encode Payload** — runs in the background so the interface stays responsive. **Reset** clears the form.
7. **Result** — shows the output path, payload kind and size, compressed/encrypted status, package size, and SHA-256 hash.

> ✅ **Automatic verification:** Before reporting success, StegnoMata re-reads the encoded output and confirms the embedded package matches what was written.

**Output rules**

- Image outputs must be PNG, BMP, TIFF, or WebP and are written lossless.
- Audio outputs are WAV, FLAC, or AIFF/AIF, written as 16-bit PCM.
- Video outputs must be `.avi` (FFV1 lossless).
- Document outputs keep the same format as the input.

### 🔓 Decode

1. **Carrier file** — select the encoded file (for video, use the `.avi` created by StegnoMata).
2. **Password** — enter it for encrypted payloads; leave blank for unencrypted ones. There is no KDF selector: StegnoMata reads the method from the payload and derives the key automatically.
3. **Output file (optional)** — behavior depends on the payload type:

| Payload | Output path left blank | Output path set |
|---|---|---|
| 📝 **Text** | Shown in the preview; click **Save Payload** to save it | Saved to that path immediately |
| 📎 **File** | Auto-saved to your default output folder with its original filename | Saved to that path |

If a file with the same name already exists, StegnoMata asks before overwriting (or adds a number suffix when auto-saving).

4. **Extract Payload** — runs in the background.
5. **Result** — shows an integrity line such as `Integrity verified • Text • 42 bytes • compressed • AES-256-GCM / scrypt`, plus:
   - Text preview up to **200,000 characters** (a notice appears if truncated).
   - For files: original filename, content size, package size, and SHA-256, with the saved location.
6. **Save Payload** — saves the last extracted payload again to the chosen path or the default output folder.

> 🚫 **Failure is safe:** A wrong password, tampered data, missing payload, or unsupported carrier produces a clear error and saves nothing.

### 🔍 Analysis

Select a file (optional password for encrypted payloads) and click **Run Analysis**.

**What it reports**

- File identity: format, category, size, and SHA-256.
- Carrier capacity estimate for that file type.
- 🖼️ Image dimensions, color mode, decoded format, and the percentage of RGB least-significant bits set to 1.
- 🎵 Audio sample rate, channels, frame count, duration, and mean sample LSB.
- 🎬 Video resolution, frame count, and frame rate.
- 📝 TXT zero-width character count (U+200B / U+200C).
- 📄 A structural note for PDF, DOCX, and ZIP carriers.
- An envelope scan that reports whether the file contains a StegnoMata payload.

**Finding categories**

| Category | Meaning |
|---|---|
| 🟢 **Confirmed Payload** | A valid StegnoMata payload was extracted and passed integrity checks. |
| 🔵 **Recognized Payload** | A valid StegnoMata envelope was found, but it was not authenticated — usually because it is encrypted and no/wrong password was supplied. |
| 🟠 **Suspicious** | A StegnoMata-like header was found but failed validation. |
| ⚪ **Inconclusive** | No StegnoMata envelope was recognized, or the scan is not applicable (for example, JPEG or a non-AVI video container). |
| ℹ️ **Info** | Neutral facts about the file and its carrier properties. |

> 🧠 **Honest scope:** Analysis recognizes the StegnoMata envelope format and reports descriptive statistics. It is **not** a universal steganography detector, and "no envelope recognized" does not prove a file is free of hidden data.

### 🧪 Forensics

Forensics follows the same workflow as Analysis, with a deeper inspection layer:

- First 16 bytes shown as a hex signature.
- **Shannon entropy** in bits per byte, calculated over the whole file or the first 4 MiB if the file is larger (the finding states which).
- A forensic methodology note reminding you that statistical indicators are heuristics.

### 📄 Reports

After any Analysis or Forensics run, export the findings as:

| Format | Contents | Best for |
|---|---|---|
| 🧩 **JSON** | Structured data: app version, file metadata, SHA-256, capacity, payload info, and findings with evidence | Automation and scripting |
| 📝 **TXT** | Readable summary with payload summary, carrier capacity, and numbered findings | Notes and tickets |
| 📕 **PDF** | Formatted A4 report with summary table, capacity, and findings | Sharing and archiving |

Suggested filenames are `<name>_analysis.<ext>` or `<name>_forensics.<ext>`. Each report includes the limitation disclaimer.

### ⚡ Batch Processing

1. **Queue files** — click **Add Files** and select one or many carriers. Duplicates are skipped. Use **Remove Selected** or **Clear List** to edit the queue.
2. **Choose an operation:**

| Operation | What it does | Output naming |
|---|---|---|
| **Encode text payload** | Embeds the same text into every queued carrier, using your chosen encryption/compression settings | `<name>_steg.<ext>` — videos become `<name>_steg.avi` |
| **Decode payloads** | Extracts payloads using the shared password | `<carrier>_<original name>` — text becomes `<carrier>_extracted_text.txt` |
| **Analyze files (JSON reports)** | Runs an analysis on each file and saves a JSON report | `<name>_analysis.json` |

3. **Output directory** — defaults to your default output folder.
4. **Options** — encode options (text, encryption, compression, KDF) and a shared password apply across the batch. For analysis, the password is optional and used only to verify encrypted payloads.
5. **Run Batch** — monitor the progress bar and the **Batch Jobs** table (file, operation, status, message).

- Files run **one at a time**.
- A failed file does not stop the batch; it is marked **Failed** and processing continues.
- **Cancel** stops before the next file; remaining files are marked **Cancelled**.
- Existing files are **never overwritten** — collisions get `_1`, `_2`, and so on.

### ⚙️ Settings

**Appearance & behavior**
- Show the background image at 55% opacity.
- Enable/disable interface animations and set their duration (0–1000 ms).
- Choose the **default output folder** (initially `Documents\StegnoMata Output`).
- Overwrite confirmation preference.

**Defaults & processing**
- Encrypt payloads by default.
- Compress payloads by default and set the default compression level (1–9).
- Maximum worker threads (1–64).
- Write the application log, and choose the log level: `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`.
- Clean stale temporary files on startup and set the stale age (1–720 hours).

**Saving**
- **Save Settings** validates, saves, and applies your changes.
- **Reset Defaults** restores every setting after confirmation.
- Logging changes take effect on the next launch.
- Settings are stored at `%LOCALAPPDATA%\StegnoMata\settings.json`; logs are written to `%LOCALAPPDATA%\StegnoMata\logs\stegnomata.log`.

> 🟡 **Preference note for v1.0.0:** *"Confirm before overwriting existing output files"* and *"Maximum worker threads"* are saved with your settings, but they are not yet wired into the workflow. Interactive operations still ask before overwriting, and batch processing always runs sequentially and never overwrites files.

**Default values:** background on · animations on at 180 ms · encryption on · compression on at level 6 · logging on at INFO · stale cleanup on at 24 hours · default output folder `Documents\StegnoMata Output`.

### 🎨 Interface & Credits

- Dark cybersecurity theme with neon-green accents and background art at 55% opacity.
- Animated page transitions and button states (configurable).
- Live status pill in the header, progress bar in the status bar, and toast notifications.
- The **Credits** page shows the developer, product details, and direct buttons for the official GitHub and YouTube channels.

## 🚀 Step-by-Step Usage

### 1️⃣ Hide a secret message in an image

1. Pick a lossless carrier — a PNG photo or a larger BMP/TIFF/WebP works well.
2. Open **Encode** → **Carrier file** → choose your image. Check the green capacity line.
3. Keep the suggested **Output file** path, or choose your own (PNG, BMP, TIFF, or `.webp`).
4. Set **Payload type** to **Text payload** and type your message.
5. Keep **Encrypt payload with AES-256-GCM** checked, choose **scrypt** or **Argon2id**, and enter + confirm a strong password.
6. Click **Encode Payload**. Wait for the green *"Encoding complete and verified."*
7. Share the **encoded output file** — and send the password separately.

### 2️⃣ Hide a file

Use the same steps as above, but set **Payload type** to **File payload** and choose any file. The filename is embedded, so the recipient gets it back with the original name.

### 3️⃣ Extract a hidden payload

1. Open **Decode** → select the exact encoded file you received.
2. Enter the password if the payload was encrypted.
3. Optionally choose an output path. Leave it blank to preview text or auto-save files to the default output folder.
4. Click **Extract Payload**.
5. Read the text preview, or find the auto-saved file. For text, click **Save Payload** to write it to disk.

### 4️⃣ Inspect a file and export a report

1. Open **Analysis** → choose the file → optionally enter a password.
2. Click **Run Analysis** and review the summary and colored findings table.
3. Click **Export JSON**, **Export TXT**, or **Export PDF**.
4. For signature and entropy data, repeat in **Forensics** and export from there.

### 5️⃣ Process many files at once

1. Open **Batch Processing** → **Add Files**.
2. Choose **Encode text payload**, **Decode payloads**, or **Analyze files (JSON reports)**.
3. Pick the output folder, fill in the text/password/options, and click **Run Batch**.
4. Watch the jobs table. Cancel at any time if needed.

> 💡 **Golden rule:** Keep encoded outputs **byte-for-byte intact**. Editing, resizing, re-saving, converting, or sending a carrier through a service that recompresses images can destroy the hidden payload.

## 📊 Capacity Cheat Sheet

| Carrier | Theoretical capacity for the embedded package | Example |
|---|---|---|
| 🖼️ **Image (RGB)** | `width × height × 3 bits` | 1920 × 1080 → about **777 KB** |
| 🎵 **Audio (16-bit PCM)** | `frames × channels bits` | 60 s stereo at 44.1 kHz → about **661 KB** |
| 🎬 **Video (RGB frames)** | `width × height × 3 × frames bits` | 1080p, 30 fps, 1 s → about **23.3 MB** |
| 📝 **TXT / PDF / DOCX / ZIP** | No fixed carrier limit — appended/zero-width style | Hidden data adds its own size to the file |

These are maximums: StegnoMata's headers and optional encryption use a small overhead, while compression can shrink the payload before embedding. The **Encode** page always shows the live estimate for your chosen carrier.

## 🚧 Limitations & Honest Notes

- 🚫 **JPEG cannot hide data.** It is lossy and rejected for encoding and extraction. It can still be inspected in Analysis for basic image properties.
- 🧨 **LSB hiding is fragile.** Re-saving, editing, resizing, converting formats, or sending carriers through recompressing apps can erase the payload. Video must stay in the lossless `.avi` output format.
- 🎬 **Video output is always lossless FFV1 `.avi`.** MP4, MKV, AVI, and MOV can be used as encode inputs, but they are re-encoded to AVI. Source audio is not preserved, metadata is not carried over, and output files can be very large.
- 🎵 **Audio output is always 16-bit PCM** (WAV, FLAC, or AIFF). Higher-bit-depth sources are converted, and tags/cover art are not preserved.
- 📄 **Document hiding is structural.** TXT uses appended zero-width characters; PDF, DOCX, and ZIP get a marker and envelope appended after the original bytes. Some editors or converters may strip zero-width characters or rewrite the file, and some validators may notice trailing data.
- 🧠 **Analysis is envelope-focused.** StegnoMata recognizes its own payload format and reports descriptive statistics. It does not detect every kind of steganography, and a negative result does not prove a file is clean.
- 🔐 **Passwords cannot be recovered.** Encryption protects content and filename, but an observer who recognizes the envelope can still see that a StegnoMata package exists, along with its payload kind, sizes, KDF, and the payload's SHA-256 hash. Use a strong password and share it through a separate channel.
- 📦 **Session and size limits.** Payloads are capped at **512 MB**. The Dashboard's Recent Operations list is session-only and clears on restart.
- 🪪 **Unsigned executable.** Windows may show a SmartScreen warning; see the tip above.
- ⚖️ **Use responsibly.** StegnoMata is intended for lawful privacy, education, research, and authorized security testing. Only handle files you own or have permission to use.

## 🩺 Troubleshooting

| Problem | What it means / what to do |
|---|---|
| Windows says *"Windows protected your PC"* | Normal for an unsigned app. Click **More info → Run anyway**, or verify the hashes first. |
| *"JPEG is a lossy format…"* | Use PNG, BMP, TIFF, or WebP for hiding or extracting. |
| Encode fails with a capacity error | The payload is too large for the carrier. Use a larger carrier, enable compression, or shorten the payload/file. |
| *"Authentication failed"* on Decode | The password is wrong, or the carrier/payload was modified or recompressed. Re-enter the password carefully and use the original encoded file. |
| *"This payload is encrypted"* | Enter the password. Encryption is enabled by default in Encode. |
| Analysis finds no StegnoMata payload | The file may not be encoded by StegnoMata, may have been altered, or may hide data using another tool. For video, only StegnoMata's `.avi` output can be extracted. |
| The app closes immediately or reports missing files | `_internal` is missing or the EXE was moved out of its folder. Extract the ZIP again and keep the folder structure intact. |
| An overwrite prompt appears | An output file with that name already exists. Confirm to replace it, or choose a different name. Batch mode never overwrites — it adds numeric suffixes instead. |
| Large video takes a long time or produces a huge file | Expected: lossless FFV1 video is much larger and slower than lossy video. |



**Optional self-test** — run from inside the extracted `StegnoMata` folder:

```powershell
Start-Process .\StegnoMata.exe -ArgumentList '--self-test' -Wait -PassThru | Select-Object ExitCode
```

`ExitCode` should be `0`. A detailed report is written to `%TEMP%\stegnomata_selftest_report.json`. A test window may appear briefly and close.

</details>

## 👤 Credits

**Built with 💚 by Misfit Security**

- 🌐 **GitHub:** https://github.com/MiSFiT-SeCuRiTy
- ▶️ **YouTube:** https://www.youtube.com/@MiSFiT_SeCuRiTY

Also available in the app under **Credits → Official Channels**.

> 🕵️ **StegnoMata v1.0.0** — *Hide Beyond Visibility.*
