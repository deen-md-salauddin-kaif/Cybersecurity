# Day-17 Digital Forensics: File Recovery, Metadata Analysis & Hidden Data Extraction

## Overview

This lab introduces fundamental digital forensics techniques used to investigate suspicious and manipulated files.

It focuses on identifying corrupted files through magic bytes, repairing damaged file signatures, extracting image metadata, and discovering hidden information embedded inside seemingly ordinary files.

Using Linux forensic tools such as `file`, `xxd`, `hexedit`, `exiftool`, `strings`, `binwalk`, and `unzip`, the investigation demonstrates how analysts can recover damaged evidence and uncover information that attackers attempt to conceal.

The practical investigation focuses on McSkidy's recovered `grid_dump` file and the hidden evidence left behind by the GET Bandits.

## Learning Objectives

- Understand file corruption and file signatures.
- Learn how magic bytes identify file types.
- Identify suspicious files using the `file` command.
- Inspect hexadecimal data using `xxd`.
- Repair damaged file signatures using `hexedit`.
- Understand metadata and EXIF information.
- Extract original timestamps and GPS coordinates.
- Identify hidden readable text using `strings`.
- Detect embedded files using `binwalk`.
- Extract hidden ZIP archives using `unzip`.
- Understand the role of digital forensics in cybersecurity investigations.

## 1. File Corruption and Magic Bytes

File extensions such as `.jpg`, `.png`, and `.pdf` are labels and do not always represent the actual contents of a file.

Forensic investigators examine the file's internal structure and magic bytes to identify its real format.

### Common File Signatures

| File Type | Magic Bytes (Hex) | Readable Marker |
|---|---|---|
| JPEG | `FF D8 FF` | JFIF / Exif |
| PNG | `89 50 4E 47` | PNG |
| PDF | `25 50 44 46` | %PDF |
| ZIP | `50 4B 03 04` | PK |

Damaging a file's magic bytes can prevent applications from recognizing or opening it, even when much of its original content remains intact.

## 2. Identifying Files with the file Command

The `file` command examines a file's contents and attempts to identify its actual format.

```bash
file suspect_file
```

Example output:

```text
suspect_file: data
```

The `data` result indicates that the command could not identify the file as a recognized format.

## 3. Inspecting File Bytes with xxd

The `xxd` command displays the contents of a file in hexadecimal format.

```bash
xxd suspect_file | head -2
```

This helps investigators inspect the file header and identify damaged or modified bytes.

Example:

```text
00000000: 0050 4446 2d31 2e37
```

The first byte is `00`, while the remaining bytes contain `50 44 46`, which represent part of the PDF signature.

The correct PDF signature is:

```text
25 50 44 46
```

## 4. Repairing Files with hexedit

The `hexedit` tool allows investigators to view and modify individual bytes.

```bash
hexedit suspect_file
```

For the example PDF:

1. Open the file using `hexedit`.
2. Locate the first byte.
3. Replace `00` with `25`.
4. Press `Ctrl + X`.
5. Press `Y` to save the changes.

Verify the repair:

```bash
file suspect_file
```

Expected output:

```text
suspect_file: PDF document, version 1.7
```

This demonstrates how restoring a damaged file signature can make a file recognizable again.

## 5. Metadata and EXIF Analysis

Metadata is information that describes other data.

For images, EXIF (Exchangeable Image File Format) can contain useful information, including:

- Original capture date and time.
- Camera manufacturer and model.
- Image dimensions.
- GPS coordinates.

### Reading Image Metadata

```bash
exiftool seized_photo.jpg
```

### Extracting Original Date and Time

```bash
exiftool -DateTimeOriginal seized_photo.jpg
```

### Extracting GPS Position

```bash
exiftool -GPSPosition seized_photo.jpg
```

### Converting GPS Coordinates to Decimal Format

```bash
exiftool -c "%.6f" -GPSPosition seized_photo.jpg
```

Coordinates should be arranged as:

```text
Latitude, Longitude
```

West and South coordinates require a negative sign.

For example:

```text
40.689200 N, 74.044500 W
```

Becomes:

```text
40.689200, -74.044500
```

These coordinates can be used in an online mapping service to identify the approximate location associated with the photograph.

## 6. Finding Hidden Information with strings

The `strings` command searches a file for readable text sequences.

```bash
strings captured_image.jpg
```

Example output:

```text
JFIF
Exif
secret_note.txt
REDACTED SECRET NOTE
```

Finding unexpected filenames or readable messages inside an image may indicate that additional information or files have been embedded.

However, `strings` only displays readable text; it does not extract hidden files.

## 7. Detecting Embedded Files with binwalk

The `binwalk` tool scans files for recognizable embedded file signatures.

```bash
binwalk captured_image.jpg
```

Example output:

```text
DECIMAL       HEXADECIMAL     DESCRIPTION
------------------------------------------------
0             0x0             JPEG image data
12            0xC             TIFF image data
54321         0xD431          Zip archive data
```

The ZIP archive entry indicates that an additional archive may be embedded inside the image.

The reported offset helps identify where the embedded data begins.

## 8. Extracting Hidden Archives with unzip

An embedded ZIP archive can sometimes be extracted using:

```bash
unzip captured_image.jpg
```

A warning about extra bytes may appear because the image data exists before the embedded ZIP archive.

If the archive is password-protected, a password is required for extraction.

Example syntax:

```bash
unzip -P password file.jpg
```

The password may be discovered through other evidence gathered during the investigation.

## 9. Practical Investigation: grid_dump

The final investigation focuses on the recovered file:

```text
grid_dump
```

The investigation workflow includes:

### Step 1: Navigate to the Evidence

```bash
cd Desktop
ls
```

### Step 2: Identify the File Type

```bash
file grid_dump
```

### Step 3: Inspect the File Header

```bash
xxd grid_dump | head -5
```

### Step 4: Repair the Magic Bytes

Identify the actual file type using the readable marker and restore its complete signature with `hexedit`.

### Step 5: Verify the Repaired File

```bash
file grid_dump
```

### Step 6: Examine Metadata

```bash
exiftool grid_dump
```

### Step 7: Extract Relevant Date and GPS Information

```bash
exiftool -DateTimeOriginal -GPSPosition grid_dump
```

### Step 8: Obtain Decimal Coordinates

```bash
exiftool -c "%.6f" -GPSPosition grid_dump
```

### Step 9: Search for Hidden Text

```bash
strings grid_dump
```

### Step 10: Detect Embedded Files

```bash
binwalk grid_dump
```

### Step 11: Extract the Hidden Archive

Use `unzip` to extract the embedded archive and investigate any password protection.

**Investigation Results:** To be documented after analyzing the actual `grid_dump` evidence.

## Important Commands

| Command | Purpose |
|---|---|
| `file` | Identify the actual file type |
| `xxd` | Inspect hexadecimal file contents |
| `head -2` | Display the first two lines |
| `hexedit` | View and modify individual bytes |
| `exiftool` | Read and analyze file metadata |
| `strings` | Extract readable text sequences |
| `binwalk` | Detect embedded file signatures |
| `unzip` | Extract ZIP archives |
| `cd Desktop` | Navigate to the Desktop directory |
| `ls` | List directory contents |

## Cybersecurity Relevance

Digital forensics is an important part of cybersecurity incident response.

These techniques help security professionals:

- Recover damaged digital evidence.
- Identify files with misleading extensions.
- Investigate suspicious images and documents.
- Extract timestamps and location information.
- Discover hidden files and embedded archives.
- Identify potentially concealed information.
- Reconstruct evidence during security investigations.

## Key Takeaways

- File extensions do not always identify the actual file type.
- Magic bytes help identify file formats.
- The `file` command identifies file types using content inspection.
- `xxd` displays hexadecimal file contents.
- `hexedit` can repair damaged file signatures.
- EXIF metadata may reveal image timestamps and GPS information.
- `strings` helps identify readable text inside files.
- `binwalk` detects embedded file signatures.
- `unzip` can extract hidden ZIP archives.

## Conclusion

This lab provided practical experience with fundamental digital forensics techniques, including file signature analysis, file recovery, metadata investigation, and hidden data extraction.

By using Linux forensic tools, investigators can identify corrupted files, recover useful metadata, and uncover concealed information embedded inside ordinary-looking images.

These techniques are valuable for digital forensic investigations, incident response, and cybersecurity analysis.

