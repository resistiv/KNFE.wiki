BinHex originated as a transportation encoding for the TRS-80 and eventually evolved into a popular encoding for Mac users in the late '80s, thanks to version 4.0 implementing compression and storage of both the resource & data forks of a file.
Version 4.0 is specifically documented and implemented as it is seemingly the most widely-adopted version; if I can find plentiful enough examples of earlier versions, they will be implemented as well.

## Format Overview
A BinHex 4.0 file begins with the header ``(This file must be converted with BinHex 4.0)``, and is followed by a BinHex stream.

A BinHex stream is composed of the character set ``!"#$%&'()*+,-012345689@ABCDEFGHIJKLMNPQRSTUVXYZ[`abcdefhijklmpqr``, and is enclosed by colons (``:``). BinHex streams utilize a 4:3 encoding ratio, meaning every 4 encoded characters produces 3 decoded bytes. Each encoded character is mapped to a 6-bit output value (a great illustration of a table mapping these values can be found in [wnayes' macutils](#external-information)). From there, the resulting de-BinHex'd output stream is an RLE90-encoded stream, which is then decoded to the final raw format.

The BinHex 4.0 format is as follows:
```
typedef struct _BinHex4
{
    // Header
    u_char Version;         /* Version (Set to 0x00) */
    char FileType[4];       /* Mac FileType */
    char Creator[4];        /* Mac FileCreator */
    u_short FinderFlags;    /* Mac FinderFlags */
    int DataForkLength;     /* Length of the data fork (big endian) */
    int ResourceForkLength; /* Length of the resource fork (big endian) */
    u_short HeaderCrc;      /* Header CRC (CRC16-CCITT) (big endian) */

    // Data Fork
    u_char DataFork[DataForkLength];    /* Data fork data */
    u_short DataForkCrc;                /* Data fork CRC (CRC16-CCITT) (big endian) */

    // Resource Fork
    u_char ResourceFork[ResourceForkLength];    /* Resource fork data */
    u_short ResourceForkCrc;                    /* Resource fork CRC (CRC16-CCITT) (big endian) */
} BinHex4
```

Of important note: when calculating the CRC for any section of data, you must also calculate in two ``0x00`` bytes at the end, as the encoder accounts for the empty space where the CRC field itself will reside in the final file.

## External Information
- [GitHub: macutils](https://github.com/wnayes/macutils/blob/master/hexbin/hqx.c)
- [IETF: RFC 1741](https://datatracker.ietf.org/doc/html/rfc1741)
- [JStFFP: BinHex](http://fileformats.archiveteam.org/wiki/Binhex#Version_4.0)
- [JStFFP: RLE90](http://fileformats.archiveteam.org/wiki/RLE90)
- [Peter N. Lewis: BinHex 4.0 Definition](https://files.stairways.com/other/binhex-40-specs-info.txt)
- [Wikipedia: BinHex](https://en.wikipedia.org/wiki/BinHex#BinHex_4_file_format)