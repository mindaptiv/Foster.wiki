###Foster v1.0: Barebones  
[Download Source (.zip)](https://github.com/mindaptiv/Foster/archive/v1.0.zip)  
[Download Source (tar.gz)](https://github.com/mindaptiv/Foster/archive/v1.0.tar.gz)  
[Release Notes](https://github.com/mindaptiv/Foster/releases/tag/v1.0)  
[Browse the Code](https://github.com/mindaptiv/Foster/commit/beacf3593a993e1d2d3de459d51941c25a94e519)  

Barebones is the first, most basic version of the Foster library in support of the Final Five effort of projects. Barebones seeks out data from various WinRT accessible function calls and translates and stores the returned metadata about the machine and user in a cylonStruct for later use. Barebones only does minimal translation to ensure that all stored data is platform agnostic (i.e. no Windows specific classes, a cylonStruct should be able to exist on many different platforms). For a few cases where Foster does not have permission to access certain system information, it will return the minimum (i.e. 1GHz for processor speed) required value to run Windows 8.1.  

For an in-depth list of the features new to this version, please read the [release notes.](https://github.com/mindaptiv/Foster/releases/tag/v1.0)

###Foster v2.0: Marrow

[Download Source (.zip)](https://github.com/mindaptiv/Foster/archive/v2.0.zip)  
[Download Source (tar.gz)](https://github.com/mindaptiv/Foster/archive/v2.0.tar.gz)  
[Release Notes](https://github.com/mindaptiv/Foster/releases/tag/v2.0)  
[Browse the Code](https://github.com/mindaptiv/Foster/tree/v2.0)  

Marrow is a rapidly refined version of the Foster library in support of the Final Five project set. Marrow seeks out data from various Windows API's that are accessible to Metro/WinRT applications. Upon retrieval, Marrow converts all of the data from Microsoft specific classes and typings to platform agnostic typings with documented mappings. The translated data is then stored in portable struct for later use, with the added bonus of portability. For a few cases where Foster does not have permission to access certain system information due to the constraints of WinRT, it will return the minimum possible value to run Windows 8.1 (i.e. 1GHz for processor speed).

###Foster v3.0: Sinew
Coming soon!

Sinew is currently in development.  Be sure to star [Foster](github.com/mindaptiv/foster), and follow [mindaptiv](github.com/mindaptiv) to stay up to date!