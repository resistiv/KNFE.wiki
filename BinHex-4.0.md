BinHex originated as a transportation encoding for the TRS-80 and eventually evolved into a popular encoding for Mac users in the late 1980s, thanks to version 4.0 implementing compression and storage of both the resource & data forks of a file.
Version 4.0 is specifically documented and implemented as it is seemingly the most widely-adopted version; if I can find plentiful enough examples of earlier versions, they will be implemented as well.

## Format Overview
A BinHex 4.0 file begins with the header ``(This file must be converted with BinHex 4.0)``, and is followed by a BinHex stream.

A BinHex stream is composed of the character set ``!"#$%&'()*+,-012345689@ABCDEFGHIJKLMNPQRSTUVXYZ[`abcdefhijklmpqr``, and is enclosed by colons (``:``). BinHex streams utilize a 4:3 encoding ratio, meaning every 4 encoded characters produces 3 decoded bytes. In other words, each encoded character stores 6 bits of data, which are then converted to 8-bit bytes. Each encoded character is mapped to a 6-bit output value (a great illustration of a table mapping these values can be found in [wnayes' macutils](#external-information)). From there, the resulting de-BinHex'd output stream is an RLE90-encoded stream, which is then decoded to the final raw format.

The BinHex 4.0 format, after decoding, is as follows:
```
# File Type: BinHex 4.0
# File Name(s): *.hqx
# Endianness: Big
# Software: Various

// Header
uint8 {1}   - File name length
char {X}    - File name (not null-terminated)
uint8 {1}   - Version (seemingly always 0x00)
char {4}    - File type (not null-terminated)
char {4}    - File creator (see above)
uint16 {2}  - Mac Finder flags
uint32 {4}  - Data fork length
uint32 {4}  - Resource fork length
uint16 {2}  - Header CRC (CRC16-CCITT)

// Data fork
byte {X}    - Data fork data
uint16 {2}  - Data fork CRC (CRC16-CCITT)

// Resource fork
byte {X}    - Resource fork data
uint16 {2}  - Resource fork CRC (CRC16-CCITT)
```

Of important note: when calculating the CRC for any section of data, you must also calculate in two ``0x00`` bytes at the end, as the encoder accounts for the empty space where the CRC field itself will reside in the final file.

## External Information
- [GitHub: macutils](https://github.com/wnayes/macutils/blob/master/hexbin/hqx.c)
- [IETF: RFC 1741](https://datatracker.ietf.org/doc/html/rfc1741)
- [JStFFP: BinHex](http://fileformats.archiveteam.org/wiki/Binhex#Version_4.0)
- [JStFFP: RLE90](http://fileformats.archiveteam.org/wiki/RLE90)
- [Peter N. Lewis: BinHex 4.0 Definition](https://files.stairways.com/other/binhex-40-specs-info.txt)
- [Wikipedia: BinHex](https://en.wikipedia.org/wiki/BinHex#BinHex_4_file_format)