Fallout 1's DAT format is the primary data storage structure used in Fallout: A Post Nuclear Role Playing Game. It uses a combination of LZSS-compressed data and uncompressed data in order to store files.

## Format Overview
The Fallout 1 DAT format is as follows:
```
# File Type: Fallout 1 DAT
# File Name(s): *.DAT
# Endianness: Big
# Software: Fallout: A Post Nuclear Role Playing Game

// Header
uint32 {4}  - Directory count
uint32 {4}  - Unknown #1 (either 0x0A or 0x5E)
uint32 {4}  - Unknown #2 (always 0x00?)
uint32 {4}  - Unknown #3 (varies, perhaps checksum?)

// Directory name block
// For each directory
    uint8 {1}   - Directory name length in bytes
    char {X}    - Directory name (not null-terminated)

// Directory content block
// For each directory
    uint32 {4}  - File count
    uint32 {4}  - Unknown #4 (varies)
    uint32 {4}  - Unknown #5 (always 0x10?)
    uint32 {4}  - Unknown #6 (varies, perhaps checksum?)

    // File list block
    // For each file
        uint8 {1}   - File name length in bytes
        char {X}    - File name (not null-terminated)
        uint32 {4}  - Compression flags (0x20 is uncompressed, 0x40 is LZSS-compressed)
        uint32 {4}  - Offset
        uint32 {4}  - Original length
        uint32 {4}  - Compressed length

// Data block
// For each file
    byte {X}    - File data (found by seeking to a file's offset)
```

## External Information
* [GitHub: DatExplorer-II](https://web.archive.org/web/20201217084817/https://github.com/FakelsHub/DatExplorer-II/releases/tag/v1.0.0.beta)
* [No Mutants Allowed: Fallout DAT files](https://www.nma-fallout.com/threads/fallout-dat-files.160366/#post-3242249)
* [Vault-Tec Labs: DAT file format](https://falloutmods.fandom.com/wiki/DAT_file_format)
* [XeNTaX Wiki: Fallout](https://wiki.xentax.com/index.php/Fallout)