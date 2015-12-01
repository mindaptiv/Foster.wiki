##Cylon.h
![centurion](https://cloud.githubusercontent.com/assets/2531841/6560109/354b9996-c64d-11e4-9b17-1e6865cd2378.png)  
_"By your command," - Cylon Centurion_  

The Cylon header contains [structure definitions](https://github.com/mindaptiv/Foster/wiki/Structures) for several container types, and is meant to be platform agnostic and duplicated across all platforms for the [Centurion Project](https://github.com/mindaptiv/foster/wiki/About).  For that reason, this header avoids utilizing any Windows specific class definitions or includes.  

##Foster.h
![tory_cylon](https://cloud.githubusercontent.com/assets/2531841/6560139/787a71ce-c64d-11e4-9799-3e7c4508982c.jpg)  
_"Bad becomes good," - Tory Foster_  

The Foster header plugs into several of the Windows headers and namespaces used by the [architecture](https://github.com/mindaptiv/foster/wiki/whiteboard) and provides the function prototypes for all of the [methods](https://github.com/mindaptiv/foster/wiki/methods) the Foster library boasts.

##Foster.cpp
![tory02](https://cloud.githubusercontent.com/assets/2531841/11514902/312a73d8-9838-11e5-90bc-38bd72561828.jpg)  
The Foster source file plugs into additional Windows libraries, and houses the actual implementations of all the functions prototyped in the Foster header.

##README.md
![steve-jobs-in-south-park-3](https://cloud.githubusercontent.com/assets/2531841/6560175/a7fec7ba-c64d-11e4-8af9-389691739973.jpg)  
_"Why won't it read!?" - Steve Jobs, South Park_  

Standard Github generated readme file with a basic mission statement and links to [documentation](https://github.com/mindaptiv/foster/wiki/home) and contact information.