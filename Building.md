## Overview

### macOS
* Run the `build.sh` scripts from within the project directory to generate the necessary Makefile and build configuration. You can optionally specify the `--xcode` command line flag when building with either command to generate an Xcode project if you prefer to work with Xcode.
* Once the build succeeds, run the `run.sh` script any time to run the engine. On Xcode you can simply click on the build and run button to achieve the same result.

### Windows
* Open a powershell window, then go the project directory using `cd your\project\path`. Run the `build.ps1` powershell script to generate a Visual Studio project. You can then open the `Zenith.sln` solution to run and build the project as normal.

  **OR**
  
* Use the CMake GUI to generate the Visual Studio project files, making sure to select *Visual Studio 15 2017 Win64* as the generator.

### Command Line Flags

####Windows: `-development` Unix: `--development`|`-d`
---
Generates a development build. This has some additional implications on how resources are expected to be bundled. For more information check out the [Resources and Assets](https://github.com/gitbetter/Zenith/wiki/Resources-and-Assets) wiki page.