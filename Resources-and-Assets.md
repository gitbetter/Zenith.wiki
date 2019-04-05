## Overview

No game, and verily no graphical application in general, is complete without assets such as images, sounds and any other kind of data that the application can serialize or read from the disk. Assets are represented by Zenith as resources, and it would be wasteful and time consuming to read the same resource form disk every time we need it, as disk access times can be cumbersome for real time applications. For this reason, Zenith relies heavily on the resource cache, and we should use it whenever possible.

## Resource Cache

