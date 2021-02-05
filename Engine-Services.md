## Overview

The **ZServices** class is the nervous system of the Zenith engine, servicing any and all points of interest. It contains static subsystem instances and is instantiated once upon initialization of at least one game instance. the **ZServices** static class provides the following subsystems:

* Platform Graphics Calls
* Input Processor
* Process Runner
* Event Agent
* Resource Cache
* Script Manager [_WIP_]
* Loggers

There is not much to be said about **ZServices** itself, but there is much to be said about the individual subsystems.
Make sure to `#include "ZServices.hpp"` whenever in need of any of these subsystems.
