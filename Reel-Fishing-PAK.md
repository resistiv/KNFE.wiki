Reel Fishing's PAK format is the primary data storage structure in Reel Fishing / Fish Eyes. The contents are stored uncompressed and are indexed with a basic table of contents.

The same format is used with many different extensions, some notable ones being:
* The PAK extension contains general game data, having a variable number of entries.
* The MB & BP extensions seemingly always have 3 entries and contain audio data in the form of standard PS1 audio formats (SEQ, VAB, etc.).
* The SP extension seemingly always has 2 entries and contains only standard PS1 audio formats, barring SEQ.

## Format Overview
The Reel Fishing PAK format is as follows:
```
# File Type: Reel Fishing PAK
# File Name(s): *.PAK, *.MB, *.BP, *.SP, *.T0P, *.T1P, *.U0P, *.FSP, *.TAP, *.AQP, *.TPK
# Endianness: Little
# Software: Reel Fishing, Fish Eyes

// Header
uint16 {2}  - PAK version (seemingly always 0x0001)
uint16 {2}  - File count

// Table of contents
// For each file
    uint32 {4}  - File offset

// For each file offset
    byte {X}    - File data (X being the difference between the current offset and the next offset or EOF)
```