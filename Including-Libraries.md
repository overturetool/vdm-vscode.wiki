You can import libraries into your project by right-clicking on the project folder and selecting **VDM > Add VDM Library**.
This displays a window with the libraries that are available.
Some standard libraries are available per default, but you can also include your own custom libraries.

If you inspect the library files, you will notice that the body of many of these functions/operations is declared as **"is not yet specified"** but the actual functionality for all of these are located in jar files so the user can get access to this when the respective standard libraries are included.

# Standard Libraries
- **IO**: This library provides functionality for input and output from/to files and the standard console.
- **Math**: This library provides functionality for standard mathematical functions such as sine and
cosine.
- **VDM Util**: This library provides functionality for converting different kinds of VDM values mainly to
and from files and strings.
- **CSV**: This library is an extension of the IO library which provides additional functionality for
saving and reading VDM values to/from comma separate format used by excel spreadsheets.
- **VDM Unit**: This library provides functionality for unit testing of VDM models similar to the
well-known JUnit library

All these libraries except VDM Unit are available for all VDM dialects also when a flat VDM-SL specification is used. VDM Unit is object orientation thus it cannot be used with VDM-SL.

# Including Custom Libraries


