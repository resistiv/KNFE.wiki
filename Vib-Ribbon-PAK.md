Vib-Ribbon's PAK format is the primary data storage structure in Vib-Ribbon / ビブリボン. The contents are stored uncompressed and are indexed with a basic table of contents.

## Format Overview
The Vib-Ribbon PAK format is as follows:
```
# File Type: Vib-Ribbon PAK
# File Name(s): *.PAK
# Endianness: Little
# Software: Vib-Ribbon, ビブリボン

// Header
uint32 {4}  - File count

// Table of contents
// For each file
    uint32 {4}  - File offset

// For each file offset
    char {X}    - File name (null-terminated and -padded to the nearest 4-byte border)
    uint32 {4}  - File length
    byte {X}    - File data
```

## External Information
* [GitHub: VibRipper](https://github.com/resistiv/VibRipper)
* [GitHub: VRPE++](https://github.com/resistiv/VRPEPlusPlus)
* [GitHub: vrpt](https://github.com/yeetmydog/vrpt)
* [ZenHax: Vib Ribbon FILES.PAK](https://zenhax.com/viewtopic.php?t=5065)