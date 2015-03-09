##Cylon.h
_"By your command," - Cylon Centurion_  

The Cylon header contains [structure definitions](https://github.com/mindaptiv/Foster/wiki/Structures) for several container types, and is meant to be platform agnostic and duplicated across all platforms for the [Final Five Project](https://github.com/mindaptiv/foster/wiki/About).  For that reason, this header avoids utilizing any Windows specific class definitions or includes.  

##Foster.h
_"Bad becomes good," - Tory Foster_  

The Foster header plugs into several of the Windows headers and namespaces used by the [architecture](https://github.com/mindaptiv/foster/wiki/whiteboard) and provides the function prototypes for all of the [methods](https://github.com/mindaptiv/foster/wiki/methods) the Foster library boasts.

##Foster.cpp
The Foster source file plugs into additional Windows libraries, and houses the actual implementations of all the functions prototyped in the Foster header.

##README.md
_"Why won't it read!?" - Steve Jobs, South Park_  

Standard Github generated readme file with a basic mission statement and links to [documentation](https://github.com/mindaptiv/foster/wiki/home) and contact information.