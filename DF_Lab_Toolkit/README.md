# DF Lab Toolkit

**عُدّة مختبر الأدلة الرقمية** — a portable forensic toolkit for teaching. One file, no installation, English and Arabic interface.

Designed and developed by **Dr. Mohammed Tawfik**, Assistant Professor, Head of the Department of Cyber Security and Cloud Computing, Faculty of Information Technology, Ajloun National University, Jordan.
E-mail: kmkhol01@gmail.com · ORCID: [0000-0002-1227-387X](https://orcid.org/0000-0002-1227-387X)

Course: Digital Forensics Investigations (314440).

![Main window](screenshots/hash_and_signature.png)

## What it does

| Tab | Task |
|---|---|
| **1. Hash and signature** | Hash values of files and of whole folders (buttons or drag and drop) with the algorithms you tick: MD5, SHA-1, SHA-256, SHA-384, SHA-512, CRC32, all in one pass; the first 16 bytes and the real file type by signature; a warning when the extension does not agree with the content; comparison with the value recorded in the evidence log (the algorithm is recognised from the length of the value); CSV export. |
| **2. Memory image analysis** | Reads a whole memory image (ASCII and UTF-16) and lists what a browser and the user left in it: web sites, full URLs, search-engine queries, download links, e-mail addresses, IP addresses, user file paths and your own keywords, each with the number of hits and the offset of the first occurrence. A search box looks inside the results, in one group or in all groups at once. Writes an HTML report with CSV files. |
| **3. Processes and network (Volatility)** | Twelve ready commands for one click, a list of 24 plugins, and an open box for any other plugin or a whole Volatility command. System information, process list and tree, command lines, network connections, loaded libraries, handles, services, registry hives and more from a Windows memory image. The result is a table that can be searched and saved. |

Evidence files are opened read-only.

![Processes](screenshots/processes.png)

![Memory image analysis](screenshots/memory_search_in_all_groups.png)

## How to use it

1. Download `DF_Lab_Toolkit.exe`.
2. Start it with a double click. Nothing has to be installed and no command is typed.
3. The button at the top right switches between English and Arabic.

The third tab is driven by Volatility 3. Volatility and the Python runtime it needs are packed inside the exe; they are unpacked once, at the first run of that tab (about half a minute), to the local application-data folder of the user. The toolkit never goes on-line. For a memory image of a Windows build whose symbol table is not included, put the symbol file in a folder named `symbols` beside the exe.

**Requirements:** Windows 10 or 11, 64-bit (.NET Framework 4, which is part of Windows).

**File check:** SHA-256 of `DF_Lab_Toolkit.exe`

```
bfd3a0ea548d1d749c892d15def03fa3b83d008b00a14dbf3caa570d9a5bc808
```

## Limits

Strings found in memory show that the machine handled an address or a file name. They do not give the time of a visit and they do not say who was at the keyboard. Times come from the browser history on the disk and from the process list.

## Licence and third-party components

The toolkit is free to use for teaching and research. © 2026 Dr. Mohammed Tawfik.

It contains unmodified copies of the following software, each under its own licence (the licence texts are inside the engine and are unpacked with it):

- Volatility 3 Framework 2.27.0, Volatility Foundation — Volatility Software License 1.0 — https://github.com/volatilityfoundation/volatility3
- Python 3.13 runtime, Python Software Foundation — PSF License — https://www.python.org
- pefile 2024.8.26, Ero Carrera — MIT License — https://github.com/erocarrera/pefile

Use the toolkit only on evidence you are authorised to examine or on training material.
