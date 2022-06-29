**KNFE.CLI** is a command-line interface for the KNFE.Core file-handling library.

KNFE.CLI is a .NET Framework command-line interface made for basic CLI access to KNFE. It provides a very lightweight frontend for any user who wants performance over interfacing.

---

KNFE.CLI implements a basic ArgHandler class which parses and stores argument information passed to the main program. Passing ``-h`` or ``--help`` will give a complete list of passable argument flags and Format identifiers. (Specifics are currently omitted as I'm still finding a good balance with functionality and user-friendliness; once solidified, arguments will be described here.)

Outside of this, the CLI operates in very few lines of code and is the most basic form of access to KNFE.Core functionality.