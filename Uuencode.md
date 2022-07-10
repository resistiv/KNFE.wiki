Uuencoding, short for "Unix-to-Unix encoding", originated in the early 1980s as a transportation encoding for sending data through systems that were not 8-bit safe, such as email & Usenet.

## Format Overview
A uuencoded file begins with a line with the format ``begin <permissions> <filename>``, and is then followed by a uuencoded stream. The permissions are Unix perms stored in an octal string, such as ``644`` or ``0600``. The stream is terminated with ``end``.

A uuencoded stream is made of up many lines of data. Each line begins with an encoded character representing the number of bytes that will be output from said line, and then the encoded characters that make up said bytes follow. Generally, each line should begin with ``M`` (decimal ``45`` once decoded) except the last line, which will have a varying length. 

Some encoders produce special cases before the ``end`` terminator:
* A zero-length line
* A one-character line, usually `` ` ``
* A line with an encoded length of ``0`` and garbage data in said line

Uuencoding utilizes a 4:3 encoding ratio, meaning every 4 encoded characters produces 3 decoded bytes. In other words, each encoded character stores 6 bits of data, which are then converted to 8-bit bytes.
A character can be decoded by doing ``(c - 0x20) & 0x3F``, which will produce a 6-bit value. These 6-bit values are then OR'd together to form complete bytes.

```
             char1               char2
  „¡„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„¢   „¡„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„¢
„¡„Ÿ„Ÿ„Ÿ„Ÿ„¦„Ÿ„Ÿ„Ÿ„Ÿ„¦„Ÿ„Ÿ„Ÿ„Ÿ„¦„Ÿ„Ÿ„Ÿ„Ÿ„¦„Ÿ„Ÿ„Ÿ„Ÿ„¦„Ÿ„Ÿ„Ÿ„Ÿ„¦„Ÿ„Ÿ„Ÿ„Ÿ„¦„Ÿ„Ÿ„Ÿ„Ÿ„¢
„  b6 „  b5 „  b4 „  b3 „  b2 „  b1 „  b6 „  b5 „  byte1
„¤„Ÿ„Ÿ„Ÿ„Ÿ„¨„Ÿ„Ÿ„Ÿ„Ÿ„¨„Ÿ„Ÿ„Ÿ„Ÿ„¨„Ÿ„Ÿ„Ÿ„Ÿ„¨„Ÿ„Ÿ„Ÿ„Ÿ„¨„Ÿ„Ÿ„Ÿ„Ÿ„¨„Ÿ„Ÿ„Ÿ„Ÿ„¨„Ÿ„Ÿ„Ÿ„Ÿ„£
        char2               char3
  „¡„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„¢   „¡„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„¢
„¡„Ÿ„Ÿ„Ÿ„Ÿ„¦„Ÿ„Ÿ„Ÿ„Ÿ„¦„Ÿ„Ÿ„Ÿ„Ÿ„¦„Ÿ„Ÿ„Ÿ„Ÿ„¦„Ÿ„Ÿ„Ÿ„Ÿ„¦„Ÿ„Ÿ„Ÿ„Ÿ„¦„Ÿ„Ÿ„Ÿ„Ÿ„¦„Ÿ„Ÿ„Ÿ„Ÿ„¢
„  b4 „  b3 „  b2 „  b1 „  b6 „  b5 „  b4 „  b3 „  byte2
„¤„Ÿ„Ÿ„Ÿ„Ÿ„¨„Ÿ„Ÿ„Ÿ„Ÿ„¨„Ÿ„Ÿ„Ÿ„Ÿ„¨„Ÿ„Ÿ„Ÿ„Ÿ„¨„Ÿ„Ÿ„Ÿ„Ÿ„¨„Ÿ„Ÿ„Ÿ„Ÿ„¨„Ÿ„Ÿ„Ÿ„Ÿ„¨„Ÿ„Ÿ„Ÿ„Ÿ„£
   char3               char4
  „¡„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„¢   „¡„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„Ÿ„¢ 
„¡„Ÿ„Ÿ„Ÿ„Ÿ„¦„Ÿ„Ÿ„Ÿ„Ÿ„¦„Ÿ„Ÿ„Ÿ„Ÿ„¦„Ÿ„Ÿ„Ÿ„Ÿ„¦„Ÿ„Ÿ„Ÿ„Ÿ„¦„Ÿ„Ÿ„Ÿ„Ÿ„¦„Ÿ„Ÿ„Ÿ„Ÿ„¦„Ÿ„Ÿ„Ÿ„Ÿ„¢
„  b2 „  b1 „  b6 „  b5 „  b4 „  b3 „  b2 „  b1 „  byte3
„¤„Ÿ„Ÿ„Ÿ„Ÿ„¨„Ÿ„Ÿ„Ÿ„Ÿ„¨„Ÿ„Ÿ„Ÿ„Ÿ„¨„Ÿ„Ÿ„Ÿ„Ÿ„¨„Ÿ„Ÿ„Ÿ„Ÿ„¨„Ÿ„Ÿ„Ÿ„Ÿ„¨„Ÿ„Ÿ„Ÿ„Ÿ„¨„Ÿ„Ÿ„Ÿ„Ÿ„£
```

The uuencode format is as follows:
```
# File Type: uuencode
# File Name(s): *.uu, *.uue
# Endianness: N/A
# Software: uuencode, uudecode

// Header
char {6}    - Header signature ("begin ")
char {X}    - Unix permissions in octal string form (usually 3, can be 4, characters long)
char {X}    - File name (whitespace-terminated)

// Per line
char {1}    - Number of bytes to output (uuencoded)
char {X}    - Uuencoded bytes

// Footer
char {3}    - Footer signature ("end")
```

## External Information
[JSTFFP: Uuencoding](http://fileformats.archiveteam.org/wiki/Uuencoding)
[Wikipedia: Uuencoding](https://en.wikipedia.org/wiki/Uuencoding)