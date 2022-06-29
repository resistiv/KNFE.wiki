**KNFE.Helper** is a helper assembly for the KNFE.UI & KNFE.CLI interfaces for KNFE.Core.

KNFE.Helper is an intermediate helper library meant to meld functionality between the frontends and backend of KNFE. It includes miscellaneous functionality utilized by both frontends, which makes adding Formats to either interface a breeze.

---

The FormatHandler class is the meat of KNFE.Helper, being the most used utility. It provides Format resolution methods to identify Formats from information provided by the frontends, while also allowing either to instantiate a Format.

The FormatHandler uses an intermediary FormatDescription class which holds various information for Format resolution and instantiation, including the Format name, file name patterns, CLI identifier code, and assembly Type.

New Formats are added into FormatHandler's Formats array in order to make them accessible to KNFE.UI & KNFE.CLI.

KNFE.Helper also offers basic extraction functionality through the ExtractHandler, which can recursively extract virtual directories or individual files with ease.

The library also implements a basic logging system (Log class) and particular globals that are referenced across frontends for various purposes (Globals class).