**KNFE.Core** is the core file-handling library of KNFE.

KNFE.Core runs on the .NET Framework and is a library meant for processing file formats, encoding, compression, and more. It stems from and retains the functionality of an earlier, unreleased version of KNFE, while making improvements to memory usage, modularity, and overall design philosophy.

---

As a basic rule, each Format class must have an accompanying FormatEntry class, alongside a virtual file structure for easy extracting.

Extracting is handled at a bare minimum within this library, as it is left to the developer and/or user as to how files should be handled and/or written once decoded. The hope is that this will allow more flexibility for the end-user instead of including possibly unnecessary functionality. In the case that this functionality is desired, the KNFE.Helper library implements an ExtractHandler class to provide basic extraction functionality.

Besides Formats & FormatEntries, KNFE.Core implements several EncodingStreams to be used in decoding parts of files. I try my best to document the code of these classes in the source itself, as taking it step-by-step helped me to understand the process of decoding thoroughly while writing the implementations.

Several checksum routines not implemented by .NET are also included in order to validate data integrity when decoding certain EncodingStreams.

Various other tools can be found within the library, including specialized BinaryReaders for CRCs & individual bits, time format conversions, and Stream manipulation.